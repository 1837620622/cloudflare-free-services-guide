# Cloudflare Workers AI 完全指南

Workers AI 让你可以在 Cloudflare 的全球网络上运行机器学习模型，无需管理 GPU 基础设施。

## 免费额度

| 资源 | 免费计划 | 付费计划 |
|-----|---------|---------|
| Neurons | 10,000/天 | $0.011/1,000 Neurons |
| 模型数量 | 50+ 开源模型 | 50+ 开源模型 |
| 请求限制 | 无特别限制 | 无特别限制 |

### 什么是 Neurons？

Neurons 是 Workers AI 的计费单位，不同模型消耗不同数量的 Neurons：

| 模型类型 | 大约消耗 |
|---------|---------|
| 小型 LLM (1-3B) | 100-300 Neurons/请求 |
| 中型 LLM (7-8B) | 300-800 Neurons/请求 |
| 大型 LLM (70B) | 1000+ Neurons/请求 |
| 文本嵌入 | 1-5 Neurons/请求 |
| 图像生成 | 10,000+ Neurons/图 |

## 可用模型

### 文本生成 (LLM)

| 模型 | 参数量 | 特点 |
|-----|-------|------|
| `@cf/meta/llama-3.1-8b-instruct` | 8B | 多语言、指令优化 |
| `@cf/meta/llama-3.1-70b-instruct` | 70B | 高性能、多语言 |
| `@cf/mistral/mistral-7b-instruct-v0.2` | 7B | 快速、高效 |
| `@cf/google/gemma-2b-it-lora` | 2B | 轻量、支持 LoRA |
| `@cf/deepseek-ai/deepseek-r1-distill-qwen-32b` | 32B | 推理能力强 |
| `@cf/qwen/qwen1.5-14b-chat-awq` | 14B | 中文优化 |

### 文本嵌入

| 模型 | 维度 | 用途 |
|-----|-----|------|
| `@cf/baai/bge-base-en-v1.5` | 768 | 英文嵌入 |
| `@cf/baai/bge-small-en-v1.5` | 384 | 轻量英文嵌入 |
| `@cf/baai/bge-large-en-v1.5` | 1024 | 高精度英文嵌入 |

### 图像生成

| 模型 | 特点 |
|-----|------|
| `@cf/stabilityai/stable-diffusion-xl-base-1.0` | SDXL 基础模型 |
| `@cf/bytedance/stable-diffusion-xl-lightning` | 快速生成 |
| `@cf/lykon/dreamshaper-8-lcm` | 风格化图像 |

### 语音识别

| 模型 | 特点 |
|-----|------|
| `@cf/openai/whisper` | 多语言语音转文字 |
| `@cf/openai/whisper-tiny-en` | 轻量英文版 |

### 文本转语音

| 模型 | 特点 |
|-----|------|
| `@cf/deepgram/aura-asteria-en` | 自然英文语音 |
| `@cf/myshell-ai/melotts` | 多语言 TTS |

### 其他模型

| 模型 | 用途 |
|-----|------|
| `@cf/microsoft/resnet-50` | 图像分类 |
| `@cf/meta/m2m100-1.2b` | 多语言翻译 |
| `@cf/huggingface/distilbert-sst-2-int8` | 情感分析 |
| `@cf/baai/bge-reranker-base` | 搜索重排序 |

## 快速开始

### 配置绑定

```toml
# wrangler.toml
[ai]
binding = "AI"
```

### 基础使用

```typescript
interface Env {
  AI: Ai;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt } = await request.json();
    
    const response = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
      messages: [
        { role: 'system', content: 'You are a helpful assistant.' },
        { role: 'user', content: prompt },
      ],
      max_tokens: 1024,
    });
    
    return Response.json(response);
  },
};
```

## 详细示例

### 聊天对话

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { messages } = await request.json();
    
    const response = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
      messages: [
        { role: 'system', content: '你是一个友好的AI助手，请用中文回答。' },
        ...messages,
      ],
      max_tokens: 2048,
      temperature: 0.7,
      top_p: 0.9,
    });
    
    return Response.json(response);
  },
};
```

### 流式响应

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt } = await request.json();
    
    const stream = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
      messages: [{ role: 'user', content: prompt }],
      stream: true,
    });
    
    return new Response(stream, {
      headers: { 'Content-Type': 'text/event-stream' },
    });
  },
};
```

### 文本嵌入

```typescript
async function getEmbeddings(env: Env, texts: string[]) {
  const response = await env.AI.run('@cf/baai/bge-base-en-v1.5', {
    text: texts,
  });
  
  return response.data; // Float32Array[]
}

// 使用示例
const embeddings = await getEmbeddings(env, [
  'Hello world',
  'How are you?'
]);
```

### 图像生成

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt } = await request.json();
    
    const response = await env.AI.run(
      '@cf/stabilityai/stable-diffusion-xl-base-1.0',
      {
        prompt,
        num_steps: 20,
        guidance: 7.5,
      }
    );
    
    return new Response(response, {
      headers: { 'Content-Type': 'image/png' },
    });
  },
};
```

### 语音识别

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const audioData = await request.arrayBuffer();
    
    const response = await env.AI.run('@cf/openai/whisper', {
      audio: [...new Uint8Array(audioData)],
    });
    
    return Response.json({
      text: response.text,
      language: response.detected_language,
    });
  },
};
```

### 图像分类

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const imageData = await request.arrayBuffer();
    
    const response = await env.AI.run('@cf/microsoft/resnet-50', {
      image: [...new Uint8Array(imageData)],
    });
    
    return Response.json(response);
  },
};
```

### 翻译

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { text, source_lang, target_lang } = await request.json();
    
    const response = await env.AI.run('@cf/meta/m2m100-1.2b', {
      text,
      source_lang,
      target_lang,
    });
    
    return Response.json({ translated: response.translated_text });
  },
};
```

## RAG 实现 (检索增强生成)

结合 Vectorize 和 D1 实现 RAG：

```typescript
interface Env {
  AI: Ai;
  DB: D1Database;
  VECTOR_INDEX: VectorizeIndex;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { question } = await request.json();
    
    // 1. 将问题转换为向量
    const questionEmbedding = await env.AI.run('@cf/baai/bge-base-en-v1.5', {
      text: question,
    });
    
    // 2. 在向量数据库中搜索相似内容
    const vectorResults = await env.VECTOR_INDEX.query(
      questionEmbedding.data[0],
      { topK: 5 }
    );
    
    // 3. 从 D1 获取相关文档
    const ids = vectorResults.matches.map(m => m.id);
    const { results: docs } = await env.DB
      .prepare(`SELECT content FROM documents WHERE id IN (${ids.map(() => '?').join(',')})`)
      .bind(...ids)
      .all();
    
    // 4. 使用上下文生成回答
    const context = docs.map(d => d.content).join('\n\n');
    
    const response = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
      messages: [
        {
          role: 'system',
          content: `基于以下上下文回答问题：\n\n${context}`,
        },
        { role: 'user', content: question },
      ],
    });
    
    return Response.json(response);
  },
};
```

## Function Calling

```typescript
const tools = [
  {
    name: 'get_weather',
    description: '获取指定城市的天气',
    parameters: {
      type: 'object',
      properties: {
        city: { type: 'string', description: '城市名称' },
      },
      required: ['city'],
    },
  },
];

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt } = await request.json();
    
    const response = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
      messages: [{ role: 'user', content: prompt }],
      tools,
    });
    
    // 处理工具调用
    if (response.tool_calls) {
      for (const call of response.tool_calls) {
        if (call.name === 'get_weather') {
          const weather = await fetchWeather(call.arguments.city);
          // 继续对话...
        }
      }
    }
    
    return Response.json(response);
  },
};
```

## OpenAI 兼容接口

Workers AI 提供 OpenAI 兼容的 API：

```typescript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: env.CLOUDFLARE_API_TOKEN,
  baseURL: `https://api.cloudflare.com/client/v4/accounts/${env.ACCOUNT_ID}/ai/v1`,
});

const completion = await openai.chat.completions.create({
  model: '@cf/meta/llama-3.1-8b-instruct',
  messages: [{ role: 'user', content: 'Hello!' }],
});
```

## 最佳实践

1. **选择合适的模型**：根据任务复杂度选择模型大小
2. **控制 Token 数量**：设置合理的 `max_tokens`
3. **使用流式响应**：提升用户体验
4. **缓存结果**：对重复查询使用 KV 缓存
5. **监控使用量**：关注 Neurons 消耗

## 相关资源

- [Workers AI 官方文档](https://developers.cloudflare.com/workers-ai/)
- [模型目录](https://developers.cloudflare.com/workers-ai/models/)
- [AI Gateway](https://developers.cloudflare.com/ai-gateway/)
- [Vectorize](https://developers.cloudflare.com/vectorize/)
