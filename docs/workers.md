# Cloudflare Workers 完全指南

Cloudflare Workers 是一个无服务器计算平台，让你可以在全球边缘网络上运行 JavaScript、TypeScript 和 WebAssembly 代码。

## 免费额度

| 资源 | 免费计划 | 付费计划 ($5/月起) |
|-----|---------|-------------------|
| 请求数 | 100,000 次/天 | 1000万 次/月起 |
| CPU 时间 | 10ms/请求 | 最高 5 分钟/请求 |
| 脚本数量 | 100 个 | 500 个 |
| 脚本大小 | 1 MB (压缩后) | 10 MB (压缩后) |
| 环境变量 | 64 个 | 128 个 |
| 子请求 | 50 个/请求 | 1000 个/请求 |

## 快速开始

### 安装 Wrangler CLI

```bash
npm install -g wrangler
```

### 登录 Cloudflare

```bash
wrangler login
```

### 创建新项目

```bash
npm create cloudflare@latest my-worker
```

### 项目结构

```
my-worker/
├── src/
│   └── index.ts
├── wrangler.toml
├── package.json
└── tsconfig.json
```

## 基础 Worker 示例

### Hello World

```typescript
// src/index.ts
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    return new Response('Hello World!');
  },
};
```

### JSON API

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);
    
    if (url.pathname === '/api/hello') {
      return Response.json({ 
        message: 'Hello from the edge!',
        timestamp: new Date().toISOString()
      });
    }
    
    return new Response('Not Found', { status: 404 });
  },
};
```

### 路由处理

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const { pathname } = url;
    
    // 路由表
    const routes: Record<string, () => Promise<Response>> = {
      '/': () => Promise.resolve(new Response('Home')),
      '/api/users': () => handleUsers(request, env),
      '/api/posts': () => handlePosts(request, env),
    };
    
    const handler = routes[pathname];
    if (handler) {
      return handler();
    }
    
    // 动态路由匹配
    if (pathname.startsWith('/api/users/')) {
      const userId = pathname.split('/')[3];
      return handleUser(userId, request, env);
    }
    
    return new Response('Not Found', { status: 404 });
  },
};
```

## wrangler.toml 配置

```toml
name = "my-worker"
main = "src/index.ts"
compatibility_date = "2025-01-01"

# 环境变量
[vars]
ENVIRONMENT = "production"
API_VERSION = "v1"

# KV 命名空间
[[kv_namespaces]]
binding = "MY_KV"
id = "abc123"

# D1 数据库
[[d1_databases]]
binding = "DB"
database_name = "my-database"
database_id = "def456"

# R2 存储桶
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "my-bucket"

# AI 绑定
[ai]
binding = "AI"

# 定时任务
[triggers]
crons = ["0 0 * * *", "*/15 * * * *"]
```

## 高级功能

### 请求处理

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 获取请求信息
    const method = request.method;
    const headers = request.headers;
    const url = new URL(request.url);
    
    // 处理不同方法
    switch (method) {
      case 'GET':
        return handleGet(request);
      case 'POST':
        const body = await request.json();
        return handlePost(body);
      case 'PUT':
        return handlePut(request);
      case 'DELETE':
        return handleDelete(request);
      default:
        return new Response('Method Not Allowed', { status: 405 });
    }
  },
};
```

### CORS 处理

```typescript
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};

export default {
  async fetch(request: Request): Promise<Response> {
    // 处理预检请求
    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }
    
    // 正常响应添加 CORS 头
    const response = await handleRequest(request);
    Object.entries(corsHeaders).forEach(([key, value]) => {
      response.headers.set(key, value);
    });
    
    return response;
  },
};
```

### 定时任务 (Cron Triggers)

```typescript
export default {
  // HTTP 请求处理
  async fetch(request: Request, env: Env): Promise<Response> {
    return new Response('Hello!');
  },
  
  // 定时任务处理
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext): Promise<void> {
    switch (event.cron) {
      case '0 0 * * *':
        // 每天午夜执行
        await dailyCleanup(env);
        break;
      case '*/15 * * * *':
        // 每15分钟执行
        await checkHealthStatus(env);
        break;
    }
  },
};
```

### WebSocket 支持

```typescript
export default {
  async fetch(request: Request): Promise<Response> {
    const upgradeHeader = request.headers.get('Upgrade');
    
    if (upgradeHeader === 'websocket') {
      const [client, server] = Object.values(new WebSocketPair());
      
      server.accept();
      server.addEventListener('message', (event) => {
        server.send(`Echo: ${event.data}`);
      });
      
      return new Response(null, {
        status: 101,
        webSocket: client,
      });
    }
    
    return new Response('Expected WebSocket', { status: 400 });
  },
};
```

## 本地开发

```bash
# 启动本地开发服务器
wrangler dev

# 指定端口
wrangler dev --port 8787

# 使用本地模式（不连接远程）
wrangler dev --local
```

## 部署

```bash
# 部署到生产环境
wrangler deploy

# 部署到预览环境
wrangler deploy --env preview

# 查看部署日志
wrangler tail
```

## 最佳实践

1. **最小化冷启动**：保持代码精简，避免大型依赖
2. **使用边缘缓存**：利用 Cache API 减少重复计算
3. **异步处理**：使用 `ctx.waitUntil()` 处理非阻塞任务
4. **错误处理**：始终捕获异常并返回适当的错误响应
5. **监控和日志**：使用 Workers Logs 和 Analytics 监控性能

## 相关资源

- [Workers 官方文档](https://developers.cloudflare.com/workers/)
- [Wrangler CLI 文档](https://developers.cloudflare.com/workers/wrangler/)
- [Workers 示例仓库](https://github.com/cloudflare/workers-sdk)
