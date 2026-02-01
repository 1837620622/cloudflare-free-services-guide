# Cloudflare Workers KV 完全指南

Workers KV 是一个全球分布式的键值存储，提供低延迟的读取访问。

## 免费额度

| 资源 | 免费计划 | 付费计划 ($5/月起) |
|-----|---------|-------------------|
| 读取操作 | 100,000 次/天 | 1000万 次/月 (含) |
| 写入操作 | 1,000 次/天 | 100万 次/月 (含) |
| 删除操作 | 1,000 次/天 | 100万 次/月 (含) |
| 列表操作 | 1,000 次/天 | 100万 次/月 (含) |
| 存储空间 | 1 GB | 1 GB (含) |
| 命名空间 | 100 个 | 100 个 |

### 超出费用 (付费计划)

| 操作 | 费用 |
|-----|------|
| 读取 | $0.50/百万次 |
| 写入 | $5.00/百万次 |
| 删除 | $5.00/百万次 |
| 列表 | $5.00/百万次 |
| 存储 | $0.50/GB-月 |

## 快速开始

### 创建命名空间

```bash
# 创建 KV 命名空间
wrangler kv:namespace create MY_KV

# 创建预览命名空间
wrangler kv:namespace create MY_KV --preview

# 列出所有命名空间
wrangler kv:namespace list
```

### 配置绑定

```toml
# wrangler.toml
[[kv_namespaces]]
binding = "MY_KV"
id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
preview_id = "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
```

## 基础操作

### 写入数据

```typescript
interface Env {
  MY_KV: KVNamespace;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 简单写入
    await env.MY_KV.put('key', 'value');
    
    // 带过期时间 (秒)
    await env.MY_KV.put('session', 'data', {
      expirationTtl: 3600, // 1小时后过期
    });
    
    // 指定过期时间戳
    await env.MY_KV.put('token', 'abc123', {
      expiration: Math.floor(Date.now() / 1000) + 86400, // 明天过期
    });
    
    // 带元数据
    await env.MY_KV.put('user:1', JSON.stringify({ name: 'Alice' }), {
      metadata: { 
        created: Date.now(),
        type: 'user',
      },
    });
    
    return new Response('OK');
  },
};
```

### 读取数据

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 简单读取
    const value = await env.MY_KV.get('key');
    
    // 读取为 JSON
    const user = await env.MY_KV.get('user:1', 'json');
    
    // 读取为 ArrayBuffer
    const binary = await env.MY_KV.get('file', 'arrayBuffer');
    
    // 读取为 Stream
    const stream = await env.MY_KV.get('large-file', 'stream');
    
    // 读取并获取元数据
    const { value: data, metadata } = await env.MY_KV.getWithMetadata('user:1');
    
    return Response.json({ value, user, metadata });
  },
};
```

### 删除数据

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    await env.MY_KV.delete('key');
    return new Response('Deleted');
  },
};
```

### 列出键

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 列出所有键
    const list = await env.MY_KV.list();
    
    // 带前缀过滤
    const users = await env.MY_KV.list({ prefix: 'user:' });
    
    // 分页
    const page1 = await env.MY_KV.list({ limit: 100 });
    if (!page1.list_complete) {
      const page2 = await env.MY_KV.list({ 
        limit: 100, 
        cursor: page1.cursor 
      });
    }
    
    return Response.json(list.keys);
  },
};
```

## 实用示例

### 缓存 API 响应

```typescript
interface Env {
  MY_KV: KVNamespace;
}

async function getCachedData(env: Env, key: string, fetcher: () => Promise<any>, ttl: number = 3600) {
  // 尝试从缓存获取
  const cached = await env.MY_KV.get(key, 'json');
  if (cached) {
    return cached;
  }
  
  // 缓存未命中，获取新数据
  const data = await fetcher();
  
  // 存入缓存
  await env.MY_KV.put(key, JSON.stringify(data), {
    expirationTtl: ttl,
  });
  
  return data;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const data = await getCachedData(
      env,
      'api:weather:beijing',
      async () => {
        const res = await fetch('https://api.weather.com/beijing');
        return res.json();
      },
      1800 // 30分钟缓存
    );
    
    return Response.json(data);
  },
};
```

### 会话管理

```typescript
interface Session {
  userId: number;
  email: string;
  createdAt: number;
}

async function createSession(env: Env, userId: number, email: string): Promise<string> {
  const sessionId = crypto.randomUUID();
  const session: Session = {
    userId,
    email,
    createdAt: Date.now(),
  };
  
  await env.MY_KV.put(`session:${sessionId}`, JSON.stringify(session), {
    expirationTtl: 86400, // 24小时
  });
  
  return sessionId;
}

async function getSession(env: Env, sessionId: string): Promise<Session | null> {
  return env.MY_KV.get(`session:${sessionId}`, 'json');
}

async function deleteSession(env: Env, sessionId: string): Promise<void> {
  await env.MY_KV.delete(`session:${sessionId}`);
}
```

### 访问计数器

```typescript
async function incrementCounter(env: Env, key: string): Promise<number> {
  const current = await env.MY_KV.get(key);
  const newValue = (parseInt(current || '0') + 1).toString();
  await env.MY_KV.put(key, newValue);
  return parseInt(newValue);
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const path = url.pathname;
    
    // 页面访问计数
    const count = await incrementCounter(env, `views:${path}`);
    
    return Response.json({ path, views: count });
  },
};
```

### 配置管理

```typescript
interface Config {
  maintenance: boolean;
  features: {
    newUI: boolean;
    darkMode: boolean;
  };
  limits: {
    maxUploadSize: number;
    rateLimit: number;
  };
}

async function getConfig(env: Env): Promise<Config> {
  const config = await env.MY_KV.get('app:config', 'json');
  
  // 返回默认配置如果不存在
  return config || {
    maintenance: false,
    features: { newUI: false, darkMode: true },
    limits: { maxUploadSize: 10485760, rateLimit: 100 },
  };
}

async function updateConfig(env: Env, updates: Partial<Config>): Promise<void> {
  const current = await getConfig(env);
  const newConfig = { ...current, ...updates };
  await env.MY_KV.put('app:config', JSON.stringify(newConfig));
}
```

### 短链接服务

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    
    // 创建短链接: POST /create
    if (request.method === 'POST' && url.pathname === '/create') {
      const { longUrl } = await request.json();
      const shortCode = crypto.randomUUID().slice(0, 8);
      
      await env.MY_KV.put(`link:${shortCode}`, longUrl, {
        metadata: { created: Date.now(), clicks: 0 },
      });
      
      return Response.json({ 
        shortUrl: `${url.origin}/${shortCode}` 
      });
    }
    
    // 重定向: GET /:code
    const code = url.pathname.slice(1);
    if (code) {
      const { value: longUrl, metadata } = await env.MY_KV.getWithMetadata(`link:${code}`);
      
      if (longUrl) {
        // 更新点击次数
        await env.MY_KV.put(`link:${code}`, longUrl, {
          metadata: { ...metadata, clicks: (metadata?.clicks || 0) + 1 },
        });
        
        return Response.redirect(longUrl, 302);
      }
    }
    
    return new Response('Not Found', { status: 404 });
  },
};
```

## CLI 操作

```bash
# 写入键值
wrangler kv:key put --namespace-id=xxx "key" "value"

# 读取键值
wrangler kv:key get --namespace-id=xxx "key"

# 删除键值
wrangler kv:key delete --namespace-id=xxx "key"

# 列出所有键
wrangler kv:key list --namespace-id=xxx

# 批量上传
wrangler kv:bulk put --namespace-id=xxx ./data.json
```

## 最佳实践

1. **最终一致性**：KV 是最终一致的，写入后可能需要 60 秒全球同步
2. **读多写少**：KV 优化了读取性能，适合读多写少的场景
3. **合理使用 TTL**：设置过期时间避免数据堆积
4. **使用前缀**：使用前缀组织键，便于管理和列表
5. **避免热键**：分散热点数据避免单键过热

## 限制

| 限制 | 值 |
|-----|---|
| 键最大长度 | 512 字节 |
| 值最大大小 | 25 MB |
| 元数据最大大小 | 1024 字节 |
| 列表返回最大数量 | 1000 个 |

## 相关资源

- [KV 官方文档](https://developers.cloudflare.com/kv/)
- [KV 定价](https://developers.cloudflare.com/workers/platform/pricing/#workers-kv)
