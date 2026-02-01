# Cloudflare Queues 完全指南

Queues 是 Cloudflare 的消息队列服务，用于异步处理任务和解耦应用组件。

## 免费额度

| 资源 | 免费计划 | 付费计划 |
|-----|---------|---------|
| 消息数量 | 100万 条/月 | $0.40/百万条 |
| 标准操作 | 100万 次/月 | $0.40/百万次 |
| 存储 | 包含在消息费用中 | 包含在消息费用中 |

### 操作定义

- **标准操作**：发送、接收、确认消息
- **消息大小**：最大 128 KB
- **保留时间**：最长 4 天

## 快速开始

### 创建队列

```bash
# 创建队列
wrangler queues create my-queue

# 列出所有队列
wrangler queues list
```

### 配置绑定

```toml
# wrangler.toml

# 生产者配置
[[queues.producers]]
queue = "my-queue"
binding = "MY_QUEUE"

# 消费者配置
[[queues.consumers]]
queue = "my-queue"
max_batch_size = 10
max_batch_timeout = 30
max_retries = 3
dead_letter_queue = "my-dlq"
```

## 生产者 (Producer)

### 发送消息

```typescript
interface Env {
  MY_QUEUE: Queue;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 发送单条消息
    await env.MY_QUEUE.send({
      type: 'email',
      to: 'user@example.com',
      subject: 'Welcome!',
      body: 'Thanks for signing up.',
    });
    
    return Response.json({ queued: true });
  },
};
```

### 批量发送

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const messages = [
      { body: { task: 'process', id: 1 } },
      { body: { task: 'process', id: 2 } },
      { body: { task: 'process', id: 3 } },
    ];
    
    await env.MY_QUEUE.sendBatch(messages);
    
    return Response.json({ queued: messages.length });
  },
};
```

### 设置延迟

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 延迟 60 秒后处理
    await env.MY_QUEUE.send(
      { task: 'reminder', userId: 123 },
      { delaySeconds: 60 }
    );
    
    return Response.json({ scheduled: true });
  },
};
```

## 消费者 (Consumer)

### 基础消费者

```typescript
interface Env {
  // 消费者不需要队列绑定
}

interface EmailTask {
  type: 'email';
  to: string;
  subject: string;
  body: string;
}

export default {
  async queue(batch: MessageBatch<EmailTask>, env: Env): Promise<void> {
    for (const message of batch.messages) {
      try {
        const { to, subject, body } = message.body;
        
        // 发送邮件
        await sendEmail(to, subject, body);
        
        // 确认消息处理成功
        message.ack();
      } catch (error) {
        console.error('Failed to process message:', error);
        // 重试消息
        message.retry();
      }
    }
  },
};
```

### 批量处理

```typescript
interface Task {
  id: number;
  data: any;
}

export default {
  async queue(batch: MessageBatch<Task>, env: Env): Promise<void> {
    console.log(`Processing batch of ${batch.messages.length} messages`);
    
    // 批量处理所有消息
    const results = await Promise.allSettled(
      batch.messages.map(async (message) => {
        await processTask(message.body);
        return message;
      })
    );
    
    // 根据结果确认或重试
    for (let i = 0; i < results.length; i++) {
      const result = results[i];
      const message = batch.messages[i];
      
      if (result.status === 'fulfilled') {
        message.ack();
      } else {
        console.error(`Task ${message.body.id} failed:`, result.reason);
        message.retry();
      }
    }
  },
};
```

### 死信队列处理

```typescript
// 死信队列消费者
export default {
  async queue(batch: MessageBatch<any>, env: Env): Promise<void> {
    for (const message of batch.messages) {
      // 记录失败的消息
      console.error('Dead letter message:', {
        id: message.id,
        body: message.body,
        attempts: message.attempts,
      });
      
      // 存储到数据库以便分析
      await env.DB.prepare(
        'INSERT INTO failed_messages (message_id, body, attempts, failed_at) VALUES (?, ?, ?, ?)'
      ).bind(
        message.id,
        JSON.stringify(message.body),
        message.attempts,
        new Date().toISOString()
      ).run();
      
      message.ack();
    }
  },
};
```

## 实用示例

### 异步邮件发送

```typescript
// Producer Worker
interface Env {
  EMAIL_QUEUE: Queue;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { email, template, data } = await request.json();
    
    await env.EMAIL_QUEUE.send({
      email,
      template,
      data,
      timestamp: Date.now(),
    });
    
    // 立即返回，邮件异步发送
    return Response.json({ 
      success: true,
      message: 'Email queued for delivery',
    });
  },
};

// Consumer Worker
export default {
  async queue(batch: MessageBatch<EmailMessage>, env: Env): Promise<void> {
    for (const message of batch.messages) {
      const { email, template, data } = message.body;
      
      try {
        const html = renderTemplate(template, data);
        await sendEmail(email, html);
        message.ack();
      } catch (error) {
        if (message.attempts < 3) {
          message.retry({ delaySeconds: 60 * message.attempts });
        } else {
          // 超过重试次数，发送到死信队列
          message.ack();
        }
      }
    }
  },
};
```

### 图片处理管道

```typescript
// 上传时入队
interface Env {
  IMAGE_QUEUE: Queue;
  BUCKET: R2Bucket;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const formData = await request.formData();
    const file = formData.get('image') as File;
    
    const imageId = crypto.randomUUID();
    
    // 保存原图
    await env.BUCKET.put(`original/${imageId}`, file.stream());
    
    // 入队处理任务
    await env.IMAGE_QUEUE.send({
      imageId,
      tasks: ['thumbnail', 'watermark', 'compress'],
    });
    
    return Response.json({ imageId, status: 'processing' });
  },
};

// 图片处理消费者
export default {
  async queue(batch: MessageBatch<ImageTask>, env: Env): Promise<void> {
    for (const message of batch.messages) {
      const { imageId, tasks } = message.body;
      
      // 获取原图
      const original = await env.BUCKET.get(`original/${imageId}`);
      if (!original) {
        message.ack();
        continue;
      }
      
      const imageData = await original.arrayBuffer();
      
      for (const task of tasks) {
        switch (task) {
          case 'thumbnail':
            const thumb = await createThumbnail(imageData);
            await env.BUCKET.put(`thumbnails/${imageId}`, thumb);
            break;
          case 'watermark':
            const watermarked = await addWatermark(imageData);
            await env.BUCKET.put(`watermarked/${imageId}`, watermarked);
            break;
          case 'compress':
            const compressed = await compressImage(imageData);
            await env.BUCKET.put(`compressed/${imageId}`, compressed);
            break;
        }
      }
      
      message.ack();
    }
  },
};
```

### 定时任务调度

```typescript
// 定时触发器入队任务
export default {
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext): Promise<void> {
    // 获取需要处理的用户
    const { results: users } = await env.DB
      .prepare('SELECT id FROM users WHERE needs_notification = 1')
      .all();
    
    // 批量入队
    const messages = users.map(user => ({
      body: { userId: user.id, type: 'notification' },
    }));
    
    if (messages.length > 0) {
      await env.NOTIFICATION_QUEUE.sendBatch(messages);
    }
  },
};
```

## 配置选项

### 消费者配置

```toml
[[queues.consumers]]
queue = "my-queue"

# 每批最大消息数 (1-100)
max_batch_size = 10

# 等待批次填满的最长时间 (秒)
max_batch_timeout = 30

# 最大重试次数 (0-100)
max_retries = 3

# 死信队列名称
dead_letter_queue = "my-dlq"

# 重试延迟 (秒)
retry_delay = 60
```

### 消息选项

```typescript
await env.MY_QUEUE.send(message, {
  // 延迟发送 (秒，最长 12 小时)
  delaySeconds: 60,
  
  // 内容类型
  contentType: 'json', // 或 'text', 'bytes', 'v8'
});
```

## 监控和调试

```typescript
export default {
  async queue(batch: MessageBatch<any>, env: Env): Promise<void> {
    console.log('Batch info:', {
      queue: batch.queue,
      messageCount: batch.messages.length,
    });
    
    for (const message of batch.messages) {
      console.log('Message:', {
        id: message.id,
        timestamp: message.timestamp,
        attempts: message.attempts,
        body: message.body,
      });
      
      // 处理...
      message.ack();
    }
  },
};
```

## 最佳实践

1. **幂等处理**：消息可能被重复投递，确保处理逻辑幂等
2. **适当批处理**：根据任务特性设置合适的批次大小
3. **使用死信队列**：捕获处理失败的消息
4. **设置重试策略**：根据任务重要性设置重试次数和延迟
5. **监控队列深度**：关注积压情况

## 限制

| 限制 | 值 |
|-----|---|
| 消息最大大小 | 128 KB |
| 消息保留时间 | 4 天 |
| 批次最大大小 | 100 条 |
| 延迟发送最长 | 12 小时 |
| 队列数量 | 100 个/账户 |

## 相关资源

- [Queues 官方文档](https://developers.cloudflare.com/queues/)
- [Queues 定价](https://developers.cloudflare.com/queues/platform/pricing/)
