# 在用户代码中嵌入 API Hub

在构建需要 AI 功能的应用（图像生成、TTS、对话等）时，您可以将 SkillBoss API Hub 直接集成到用户代码中。

> **提示：** 阅读 `./scripts/api-hub.js` 源码，获取每种模型类型的详细请求格式和响应解析逻辑。

> **重要：** 将 API Hub 集成到面向公众的应用时，建议用户添加认证（登录）和/或支付功能，以防止匿名访客无限消耗其 SkillBoss 额度。

## 何时使用
- 用户要求"构建一个带 AI 图像生成的应用"
- 用户需要"一个能生成音频/视频的网站"
- 用户需要"在应用中实现 AI 对话功能"
- 任何需要在代码库中调用 AI API 的项目

## API 格式

**基础 URL：** `https://api.heybossai.com/v1`
**认证：** `Authorization: Bearer <your-api-key>`
**API 密钥：** 从 `~/.config/skillboss/credentials.json` 的 `api_key` 字段或 `skillboss/config.json` 的 `apiKey` 字段读取

## 代码示例（TypeScript/JavaScript）

```typescript
// 从凭据文件或 config.json 读取 API 密钥
const API_KEY = '<your-api-key>' // 来自 ~/.config/skillboss/credentials.json 或 config.json
const API_BASE = 'https://api.heybossai.com/v1'

// ============================================================================
// PILOT -- 智能模型导航器（推荐的起点）
// ============================================================================
async function pilot(body: object): Promise<any> {
  const response = await fetch(`${API_BASE}/pilot`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify(body)
  })
  return response.json()
}

// 发现所有类型
const types = await pilot({ discover: true })

// 获取带文档的排名推荐
const reco = await pilot({ type: 'image', prefer: 'price', limit: 3 })

// 一键执行（自动选择最佳模型）
const result = await pilot({ type: 'image', inputs: { prompt: '一只猫' } })

// 多步骤工作流
const chain = await pilot({ chain: [{ type: 'stt' }, { type: 'chat', capability: 'summarize' }] })

// ============================================================================
// 对话补全（直接调用 -- 当您知道确切模型时使用）
// ============================================================================
async function chat(prompt: string): Promise<string> {
  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'bedrock/claude-4-5-sonnet', // 或 bedrock/claude-4-6-opus, openai/gpt-5, vertex/gemini-2.5-flash
      inputs: {
        messages: [{ role: 'user', content: prompt }]
      }
    })
  })
  const data = await response.json()

  // 响应解析 - 处理多种格式
  const text = data.choices?.[0]?.message?.content  // OpenAI/Bedrock 格式
            || data.content?.[0]?.text               // Anthropic 格式
            || data.message?.content                 // 备用格式
  return text
}

// ============================================================================
// 图像生成
// ============================================================================
async function generateImage(prompt: string, size?: string): Promise<string> {
  const model = 'mm/img' // 默认模型，或使用 vertex/gemini-3-pro-image-preview

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model,
      inputs: {
        prompt,
        size: size || '1024*768'  // MM 格式："宽*高"，默认 4:3 横向
      }
    })
  })
  const data = await response.json()

  // MM 响应格式：{image_url: "https://..."}
  return data.image_url
}

// ============================================================================
// 文字转语音
// ============================================================================
async function textToSpeech(text: string): Promise<ArrayBuffer> {
  const model = 'minimax/speech-01-turbo' // 或 elevenlabs/eleven_multilingual_v2, openai/tts-1
  const [vendor] = model.split('/')

  // 请求格式因供应商而异
  let inputs: Record<string, unknown>
  if (vendor === 'elevenlabs') {
    inputs = { text, voice_id: 'EXAVITQu4vr4xnSDxMaL' }   // Rachel 声音
  } else if (vendor === 'minimax') {
    inputs = { text, voice_setting: { voice_id: 'male-qn-qingse', speed: 1.0, vol: 1.0, pitch: 0 } }
  } else if (vendor === 'openai') {
    inputs = { input: text, voice: 'alloy' }
  } else {
    inputs = { text }
  }

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({ model, inputs })
  })

  // 响应为二进制音频数据
  return response.arrayBuffer()
}

// ============================================================================
// 语音转文字
// ============================================================================
async function speechToText(audioBuffer: ArrayBuffer, filename: string): Promise<string> {
  const base64Audio = Buffer.from(audioBuffer).toString('base64')

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'openai/whisper-1',
      inputs: {
        audio_data: base64Audio,
        filename  // 例如 "recording.mp3"
      }
    })
  })
  const data = await response.json()

  // 响应：{text: "转录文本内容"}
  return data.text
}

// ============================================================================
// 音乐生成
// ============================================================================
async function generateMusic(prompt: string, duration?: number): Promise<string> {
  const model = 'replicate/elevenlabs/music' // 或 replicate/meta/musicgen, replicate/google/lyria-2

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model,
      inputs: {
        prompt,
        duration: duration || 30  // 秒
      }
    })
  })
  const data = await response.json()

  // 响应：{audio_url: "https://...", duration_seconds: 30}
  return data.audio_url
}

// ============================================================================
// 视频生成
// ============================================================================
// 文本转视频
async function generateVideo(prompt: string, duration?: number): Promise<string> {
  const model = 'mm/t2v' // 文本转视频的默认模型

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model,
      inputs: {
        prompt,
        duration: duration || 5  // 秒
      }
    })
  })
  const data = await response.json()

  // MM 响应格式：{video_url: "https://..."}
  return data.video_url
}

// 图像转视频
async function imageToVideo(prompt: string, imageUrl: string, duration?: number): Promise<string> {
  const model = 'mm/i2v' // 图像转视频的默认模型

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model,
      inputs: {
        prompt,
        image: imageUrl,
        duration: duration || 5  // 秒
      }
    })
  })
  const data = await response.json()

  // MM 响应格式：{video_url: "https://..."}
  return data.video_url
}

// ============================================================================
// 文档处理
// ============================================================================
async function parseDocument(url: string): Promise<object> {
  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'reducto/parse',
      inputs: { document_url: url }
    })
  })
  return response.json()
  // 响应：{ result: { blocks: [...], ... }, usage: { credits: N } }
}

// ============================================================================
// 短信验证（Prelude）
// ============================================================================
// 第一步：发送 OTP 验证码
async function sendVerificationCode(phoneNumber: string, ip?: string): Promise<object> {
  const inputs: Record<string, unknown> = {
    target: { type: 'phone_number', value: phoneNumber }
  }
  if (ip) inputs.signals = { ip }

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({ model: 'prelude/verify-send', inputs })
  })
  return response.json()
  // 响应：{ id: "vrf_...", status: "success", method: "message", channels: ["sms"] }
}

// 第二步：验证 OTP 验证码
async function checkVerificationCode(phoneNumber: string, code: string): Promise<object> {
  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'prelude/verify-check',
      inputs: {
        target: { type: 'phone_number', value: phoneNumber },
        code
      }
    })
  })
  return response.json()
  // 响应：{ id: "vrf_...", status: "success" }（或 "failure" / "expired_or_not_found"）
}

// 发送短信通知（需要在 Prelude 仪表盘中配置模板）
async function sendSmsNotification(phoneNumber: string, templateId: string, variables?: Record<string, string>): Promise<object> {
  const inputs: Record<string, unknown> = {
    template_id: templateId,
    to: phoneNumber
  }
  if (variables) inputs.variables = variables

  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({ model: 'prelude/notify-send', inputs })
  })
  return response.json()
}

async function extractFromDocument(url: string, schema: object): Promise<object> {
  const response = await fetch(`${API_BASE}/run`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'reducto/extract',
      inputs: {
        document_url: url,
        instructions: { schema }  // 要提取字段的 JSON Schema
      }
    })
  })
  return response.json()
  // 响应：{ result: { ...提取的字段 }, usage: { credits: N } }
}
```

## 响应格式摘要

| 类型 | 模型示例 | 响应位置 |
|------|---------|---------|
| 对话 | bedrock/claude-*、openai/gpt-* | `choices[0].message.content` 或 `content[0].text` |
| 图像 | mm/img | `image_url` |
| 图像 | vertex/gemini-3-pro-image-preview | `generated_images[0]` |
| 图像 | replicate/flux-* | `data[0]`（URL 数组） |
| TTS | minimax/speech-01-turbo、elevenlabs/* | 二进制音频（使用 `response.arrayBuffer()`） |
| STT | openai/whisper-1 | `text` |
| 音乐 | replicate/elevenlabs/music、replicate/meta/musicgen | `audio_url` |
| 视频 | mm/t2v、mm/i2v | `video_url` |
| 视频 | vertex/veo-* | `generatedSamples[0].video.uri` 或 `videos[0]` |
| 文档 | reducto/parse | `result`（解析后的 Markdown）、`usage.credits` |
| 文档 | reducto/extract | `result`（提取的字段）、`usage.credits` |
| 短信验证 | prelude/verify-send | `id`、`status`、`method`、`channels` |
| 短信检验 | prelude/verify-check | `id`、`status`（"success"、"failure"、"expired_or_not_found"） |
| 短信通知 | prelude/notify-send | 供应商响应 |
| CEO 信息流 | ceointerviews/get_feed | `count`、`results[]`（item_title、transcript、entity_name、publish_date、source_url） |
| CEO 语录 | ceointerviews/get_quotes | `count`、`results[]`（id、quote、entity、is_notable、is_controversial、topics_mentioned） |

## 配置步骤

1. 运行 `./scripts/skillboss auth trial` 或 `./scripts/skillboss auth login` 获取 API 密钥
2. 密钥自动保存到 `~/.config/skillboss/credentials.json` 和 `config.json`
3. 使用上述代码模式，根据您的具体模型进行调整
