# Cloudflare 其他免费服务指南

本文档涵盖 Cloudflare 提供的其他免费服务，包括 Email Routing、DNS、CDN、安全防护等。

## 服务概览

| 服务 | 免费额度 | 说明 |
|-----|---------|------|
| DNS | 无限制 | 全球 Anycast DNS |
| CDN | 无限制带宽 | 全球内容分发 |
| SSL/TLS | 免费证书 | 自动 HTTPS |
| DDoS 防护 | 无限制 | 企业级防护 |
| Email Routing | 无限制 | 邮件转发 |
| Tunnel | 无限制 | 安全隧道 |
| Access | 50 用户 | 零信任访问 |
| Stream | 1000 分钟存储 | 视频托管 |
| Images | 5000 张 | 图片优化 |

## Email Routing

免费的邮件转发服务，将自定义域名邮件转发到个人邮箱。

### 免费额度

- **转发数量**：无限制
- **自定义地址**：无限制
- **目标邮箱**：无限制

### 配置步骤

1. 在 Dashboard 添加域名
2. 进入 Email > Email Routing
3. 添加转发规则

### 转发规则示例

```
contact@example.com → personal@gmail.com
support@example.com → support@company.com
*@example.com → catchall@gmail.com (通配符)
```

### Workers 集成

```typescript
export default {
  async email(message: EmailMessage, env: Env, ctx: ExecutionContext): Promise<void> {
    // 检查发件人
    if (message.from.endsWith('@spam.com')) {
      message.setReject('Spam detected');
      return;
    }
    
    // 修改主题并转发
    const newHeaders = new Headers(message.headers);
    newHeaders.set('Subject', `[Forwarded] ${message.headers.get('Subject')}`);
    
    await message.forward('personal@gmail.com', newHeaders);
  },
};
```

## DNS 服务

全球最快的 DNS 解析服务之一。

### 免费功能

- **无限制查询**：无查询限制
- **全球 Anycast**：200+ 数据中心
- **DNSSEC**：免费启用
- **DNS 记录**：无限制

### 常用记录类型

| 类型 | 用途 | 示例 |
|-----|------|------|
| A | IPv4 地址 | `192.0.2.1` |
| AAAA | IPv6 地址 | `2001:db8::1` |
| CNAME | 别名 | `www → example.com` |
| MX | 邮件服务器 | `mail.example.com` |
| TXT | 文本记录 | SPF, DKIM |
| NS | 名称服务器 | - |

### API 管理 DNS

```bash
# 列出 DNS 记录
curl -X GET "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records" \
  -H "Authorization: Bearer {api_token}"

# 创建 A 记录
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records" \
  -H "Authorization: Bearer {api_token}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "A",
    "name": "www",
    "content": "192.0.2.1",
    "proxied": true
  }'
```

## CDN 和缓存

全球内容分发网络，零出口费用。

### 免费功能

- **无限带宽**：无流量限制
- **全球节点**：200+ 数据中心
- **自动压缩**：Brotli, Gzip
- **HTTP/3**：免费启用

### 缓存规则

```
# 缓存静态资源
*.js, *.css, *.png → 缓存 1 年
*.html → 缓存 1 小时
/api/* → 不缓存
```

### 页面规则

```
# 始终 HTTPS
example.com/*
→ Always Use HTTPS: On

# 缓存所有内容
example.com/static/*
→ Cache Level: Cache Everything
→ Edge Cache TTL: 1 month

# 绕过缓存
example.com/api/*
→ Cache Level: Bypass
```

## SSL/TLS

免费的 SSL 证书和 HTTPS 加密。

### 免费功能

- **通用 SSL**：自动颁发
- **完全加密**：端到端 HTTPS
- **自动续期**：无需手动操作
- **TLS 1.3**：最新加密协议

### 加密模式

| 模式 | 说明 |
|-----|------|
| Off | 不加密（不推荐）|
| Flexible | 用户到 CDN 加密 |
| Full | 全程加密（允许自签名）|
| Full (Strict) | 全程加密（需有效证书）|

## DDoS 防护

企业级 DDoS 防护，完全免费。

### 免费功能

- **L3/L4 防护**：网络层攻击
- **L7 防护**：应用层攻击
- **无限缓解**：无流量限制
- **自动检测**：实时防护

### WAF 规则

免费计划包含基础 WAF 规则：

```
# 阻止常见攻击
SQL Injection → Block
XSS → Block
Command Injection → Block
```

## Cloudflare Tunnel

安全地将本地服务暴露到互联网。

### 免费功能

- **无限隧道**：无数量限制
- **无限带宽**：无流量限制
- **自动重连**：高可用

### 安装和使用

```bash
# 安装 cloudflared
brew install cloudflare/cloudflare/cloudflared

# 登录
cloudflared tunnel login

# 创建隧道
cloudflared tunnel create my-tunnel

# 运行隧道
cloudflared tunnel run my-tunnel
```

### 配置文件

```yaml
# config.yml
tunnel: my-tunnel-id
credentials-file: /path/to/credentials.json

ingress:
  - hostname: app.example.com
    service: http://localhost:3000
  - hostname: api.example.com
    service: http://localhost:8080
  - service: http_status:404
```

## Cloudflare Access

零信任访问控制。

### 免费额度

- **用户数**：50 用户
- **应用数**：无限制
- **策略数**：无限制

### 配置示例

1. 添加应用程序
2. 设置访问策略
3. 选择身份提供商（Google, GitHub 等）

### 策略示例

```
# 仅允许公司邮箱
Rule: Email ends with @company.com
Action: Allow

# 仅允许特定国家
Rule: Country is China OR Country is United States
Action: Allow
```

## Cloudflare Stream

视频托管和流媒体服务。

### 免费额度

- **存储**：1000 分钟
- **观看**：无限制
- **编码**：自动转码

### 上传视频

```bash
curl -X POST \
  "https://api.cloudflare.com/client/v4/accounts/{account_id}/stream" \
  -H "Authorization: Bearer {api_token}" \
  -F file=@video.mp4
```

### 嵌入播放器

```html
<iframe
  src="https://iframe.videodelivery.net/{video_id}"
  style="border: none"
  height="720"
  width="1280"
  allow="accelerometer; gyroscope; autoplay; encrypted-media; picture-in-picture"
  allowfullscreen
></iframe>
```

## Cloudflare Images

图片优化和转换服务。

### 免费额度

- **存储**：5000 张图片
- **转换**：无限制
- **交付**：无限制

### 功能

- 自动格式转换（WebP, AVIF）
- 尺寸调整
- 裁剪和旋转
- 质量优化

### 变体 URL

```
原图: https://imagedelivery.net/{account_hash}/{image_id}/public
缩略图: https://imagedelivery.net/{account_hash}/{image_id}/thumbnail
自定义: https://imagedelivery.net/{account_hash}/{image_id}/w=200,h=200,fit=crop
```

## Vectorize

向量数据库服务。

### 免费额度

- **向量数量**：500 万
- **维度**：最高 1536
- **索引数**：10 个

### 创建索引

```bash
wrangler vectorize create my-index --dimensions=768 --metric=cosine
```

### 使用示例

```typescript
interface Env {
  VECTOR_INDEX: VectorizeIndex;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 插入向量
    await env.VECTOR_INDEX.upsert([
      { id: 'doc1', values: [0.1, 0.2, ...], metadata: { title: 'Doc 1' } },
      { id: 'doc2', values: [0.3, 0.4, ...], metadata: { title: 'Doc 2' } },
    ]);
    
    // 查询相似向量
    const results = await env.VECTOR_INDEX.query([0.15, 0.25, ...], {
      topK: 5,
      returnMetadata: true,
    });
    
    return Response.json(results);
  },
};
```

## AI Gateway

AI API 的统一网关。

### 免费功能

- **请求数**：无限制
- **缓存**：减少 API 调用
- **日志**：请求分析
- **限流**：防止超支

### 支持的提供商

- OpenAI
- Anthropic
- Azure OpenAI
- Google AI
- Workers AI
- 更多...

### 配置

```typescript
const response = await fetch(
  `https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/openai/chat/completions`,
  {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${OPENAI_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'gpt-4',
      messages: [{ role: 'user', content: 'Hello!' }],
    }),
  }
);
```

## 速率限制

免费的请求速率限制。

### 配置

```toml
# wrangler.toml
[[ratelimits]]
name = "API_LIMITER"
namespace_id = "1001"
simple = { limit = 100, period = 60 }
```

### 使用

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const ip = request.headers.get('CF-Connecting-IP');
    const { success } = await env.API_LIMITER.limit({ key: ip });
    
    if (!success) {
      return new Response('Too Many Requests', { status: 429 });
    }
    
    return new Response('OK');
  },
};
```

## 总结

Cloudflare 提供了丰富的免费服务，覆盖了现代应用开发的各个方面：

- **计算**：Workers, Pages
- **存储**：D1, KV, R2
- **AI**：Workers AI, AI Gateway
- **网络**：DNS, CDN, Tunnel
- **安全**：SSL, DDoS, WAF, Access
- **媒体**：Stream, Images

所有这些服务都可以免费开始使用，非常适合个人项目、原型开发和小型应用。

## 相关资源

- [Cloudflare 官网](https://www.cloudflare.com/)
- [开发者文档](https://developers.cloudflare.com/)
- [定价页面](https://www.cloudflare.com/plans/)
- [开发者 Discord](https://discord.cloudflare.com/)
