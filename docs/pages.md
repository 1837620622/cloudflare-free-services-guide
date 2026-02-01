# Cloudflare Pages 完全指南

Cloudflare Pages 是一个 JAMstack 平台，用于前端开发人员协作和部署网站。支持与 Git 集成自动部署，以及静态资源托管和 Functions。

## 免费额度

| 资源 | 免费计划 | Pro 计划 ($20/月) |
|-----|---------|-------------------|
| 构建次数 | 500 次/月 | 5,000 次/月 |
| 并发构建 | 1 个 | 5 个 |
| 构建超时 | 20 分钟 | 20 分钟 |
| 站点数量 | 无限制 | 无限制 |
| 自定义域名 | 无限制 | 无限制 |
| 带宽 | 无限制 | 无限制 |
| 请求数 | 无限制 | 无限制 |
| Functions 请求 | 共享 Workers 配额 | 共享 Workers 配额 |

## 快速开始

### 通过 Git 部署

1. 将代码推送到 GitHub 或 GitLab
2. 在 Cloudflare Dashboard 中连接仓库
3. 配置构建命令和输出目录
4. 自动部署！

### 通过 CLI 部署

```bash
# 安装 Wrangler
npm install -g wrangler

# 登录
wrangler login

# 部署静态文件
wrangler pages deploy ./dist
```

### 使用 C3 创建项目

```bash
npm create cloudflare@latest my-site -- --framework=react
```

## 支持的框架

| 框架 | 构建命令 | 输出目录 |
|-----|---------|---------|
| React (CRA) | `npm run build` | `build` |
| Vue | `npm run build` | `dist` |
| Next.js | `npm run build` | `.next` |
| Nuxt.js | `npm run generate` | `dist` |
| Astro | `npm run build` | `dist` |
| SvelteKit | `npm run build` | `build` |
| Remix | `npm run build` | `build` |
| Hugo | `hugo` | `public` |
| Gatsby | `npm run build` | `public` |

## Pages Functions

Pages Functions 让你可以在 Pages 项目中运行服务器端代码。

### 目录结构

```
my-site/
├── functions/
│   ├── api/
│   │   ├── hello.ts        # /api/hello
│   │   └── users/
│   │       └── [id].ts     # /api/users/:id
│   └── _middleware.ts      # 全局中间件
├── public/
│   └── index.html
└── package.json
```

### 基础 Function

```typescript
// functions/api/hello.ts
export const onRequestGet: PagesFunction = async (context) => {
  return Response.json({ 
    message: 'Hello from Pages Functions!',
    path: context.request.url
  });
};

export const onRequestPost: PagesFunction<Env> = async (context) => {
  const body = await context.request.json();
  return Response.json({ received: body });
};
```

### 动态路由

```typescript
// functions/api/users/[id].ts
export const onRequestGet: PagesFunction = async (context) => {
  const userId = context.params.id;
  
  // 从数据库获取用户
  const user = await getUser(userId);
  
  if (!user) {
    return new Response('User not found', { status: 404 });
  }
  
  return Response.json(user);
};
```

### 中间件

```typescript
// functions/_middleware.ts
export const onRequest: PagesFunction = async (context) => {
  // 认证检查
  const auth = context.request.headers.get('Authorization');
  
  if (!auth && context.request.url.includes('/api/protected')) {
    return new Response('Unauthorized', { status: 401 });
  }
  
  // 添加请求头
  const response = await context.next();
  response.headers.set('X-Custom-Header', 'Pages');
  
  return response;
};
```

### 使用绑定

```typescript
// functions/api/data.ts
interface Env {
  KV: KVNamespace;
  DB: D1Database;
}

export const onRequestGet: PagesFunction<Env> = async (context) => {
  // 使用 KV
  const cached = await context.env.KV.get('data');
  if (cached) {
    return Response.json(JSON.parse(cached));
  }
  
  // 使用 D1
  const { results } = await context.env.DB
    .prepare('SELECT * FROM items LIMIT 10')
    .all();
  
  // 缓存结果
  await context.env.KV.put('data', JSON.stringify(results), {
    expirationTtl: 3600
  });
  
  return Response.json(results);
};
```

## 配置文件

### wrangler.toml (Functions 配置)

```toml
name = "my-site"
pages_build_output_dir = "./dist"

# KV 绑定
[[kv_namespaces]]
binding = "KV"
id = "abc123"

# D1 绑定
[[d1_databases]]
binding = "DB"
database_name = "my-db"
database_id = "def456"

# 环境变量
[vars]
API_URL = "https://api.example.com"
```

### _headers 文件

```
# 全局头
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff

# API 路由 CORS
/api/*
  Access-Control-Allow-Origin: *
  Access-Control-Allow-Methods: GET, POST, PUT, DELETE

# 缓存静态资源
/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

### _redirects 文件

```
# 重定向规则
/old-page /new-page 301
/blog/* /articles/:splat 302

# SPA 回退
/* /index.html 200
```

## 预览部署

每次 Pull Request 都会创建预览部署：

- 预览 URL: `<commit-hash>.<project>.pages.dev`
- 分支预览: `<branch>.<project>.pages.dev`

## 自定义域名

1. 在 Pages 项目设置中添加自定义域名
2. 添加 CNAME 记录指向 `<project>.pages.dev`
3. Cloudflare 自动配置 SSL 证书

```
CNAME  www    my-site.pages.dev
CNAME  @      my-site.pages.dev
```

## 环境变量

### 在 Dashboard 中设置

1. 进入 Pages 项目设置
2. 点击 "Environment variables"
3. 添加变量（可区分 Production/Preview）

### 在代码中使用

```typescript
// 构建时环境变量
const apiUrl = process.env.API_URL;

// Functions 运行时环境变量
export const onRequest: PagesFunction<Env> = async (context) => {
  const apiKey = context.env.API_KEY;
  // ...
};
```

## 本地开发

```bash
# 启动本地开发服务器
wrangler pages dev ./dist

# 指定端口
wrangler pages dev ./dist --port 3000

# 使用框架的开发服务器 + Functions
wrangler pages dev -- npm run dev
```

## 部署命令

```bash
# 直接部署
wrangler pages deploy ./dist

# 指定项目名
wrangler pages deploy ./dist --project-name my-site

# 部署到特定分支
wrangler pages deploy ./dist --branch preview
```

## 最佳实践

1. **优化构建**：使用缓存减少构建时间
2. **预渲染**：尽可能使用 SSG 而非 SSR
3. **资源优化**：压缩图片、启用 Brotli
4. **CDN 缓存**：合理设置缓存头
5. **分割代码**：使用动态导入减少首屏加载

## 相关资源

- [Pages 官方文档](https://developers.cloudflare.com/pages/)
- [Pages Functions 文档](https://developers.cloudflare.com/pages/functions/)
- [框架指南](https://developers.cloudflare.com/pages/framework-guides/)
