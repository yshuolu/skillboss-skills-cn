# SkillBoss 参考文档

完整模型列表和详细参数文档。

## 所有支持的模型

> **提示：** 使用 `pilot --discover` 以交互方式浏览模型，或使用 `pilot --type TYPE --prefer price` 获取排名推荐。

### 对话补全

**Bedrock（AWS Claude）：**

- `bedrock/claude-4-6-opus` - Claude 4.6 Opus（最强大，100 万 token 上下文，推荐用于复杂任务）
- `bedrock/claude-4-5-opus` - Claude 4.5 Opus（强大的推理模型）
- `bedrock/claude-4-5-sonnet` - Claude 4.5 Sonnet（性能与成本均衡）
- `bedrock/claude-4-5-haiku` - Claude 4.5 Haiku（最快，适合简单任务）
- `bedrock/claude-4-sonnet` - Claude 4 Sonnet
- `bedrock/claude-3-7-sonnet` - Claude 3.7 Sonnet
- `bedrock/claude-3-5-sonnet` - Claude 3.5 Sonnet（v2）

**OpenAI：**

- `openai/gpt-5` - GPT-5 最新版
- `openai/gpt-5-mini` - GPT-5 Mini
- `openai/gpt-4.1` - GPT-4.1
- `openai/gpt-4.1-mini` - GPT-4.1 Mini
- `openai/gpt-4o` - GPT-4o 多模态
- `openai/gpt-4o-mini` - GPT-4o Mini（快速且经济）
- `openai/o4-mini` - O4 Mini 推理模型
- `openai/o3-mini` - O3 Mini 推理模型
- `openai/o1` - O1 高级推理

**OpenRouter：**

- `openrouter/deepseek/deepseek-r1` - DeepSeek R1
- `openrouter/deepseek/deepseek-r1:online` - DeepSeek R1 在线版
- `openrouter/anthropic/claude-sonnet-4:nitro` - Claude Sonnet 4 Nitro
- `openrouter/anthropic/claude-3.7-sonnet` - Claude 3.7 Sonnet
- `openrouter/google/gemini-2.5-pro-preview` - Gemini 2.5 Pro
- `openrouter/qwen/qwen3-coder-plus` - Qwen 3 Coder Plus
- `openrouter/moonshotai/kimi-k2-thinking` - Kimi K2 Thinking

**Vertex（Google Cloud）：**

- `vertex/gemini-2.5-pro` - Gemini 2.5 Pro
- `vertex/gemini-2.5-flash` - Gemini 2.5 Flash（快速）
- `vertex/gemini-2.5-flash-lite-preview-06-17` - Gemini 2.5 Flash Lite
- `vertex/gemini-3-pro-preview` - Gemini 3 Pro 预览版
- `vertex/gemini-3-flash-preview` - Gemini 3 Flash 预览版
- `vertex/codestral-2501` - Mistral Codestral

**Anthropic（直接调用）：**

- `anthropic/claude-3-5-sonnet-20241022` - Claude 3.5 Sonnet

**Minimax：**

- `minimax/abab6.5s-chat` - 中文优化（快速）
- `minimax/abab6.5g-chat` - 中文优化（通用）

**Perplexity：**

- `perplexity/sonar-pro` - AI 搜索（带引用）
- `perplexity/sonar` - AI 搜索

### 文字转语音

**ElevenLabs：**

- `elevenlabs/eleven_multilingual_v2` - 支持 29 种语言，最高质量
- `elevenlabs/sound_generation` - 音效生成

**Minimax：**

- `minimax/speech-01-turbo` - 中文 TTS 优化

**OpenAI：**

- `openai/tts-1` - 标准质量
- `openai/tts-1-hd` - HD 质量

**Replicate：**

- `replicate/lucataco/xtts-v2` - XTTS v2

### 图像生成

**Vertex（推荐）：**

- `vertex/gemini-2.5-flash-image-preview` - Gemini 2.5 Flash 图像（首选）
- `vertex/gemini-3-pro-image-preview` - Gemini 3 Pro 图像

**Replicate：**

- `replicate/black-forest-labs/flux-schnell` - 快速生成
- `replicate/black-forest-labs/flux-dev` - 高质量
- `replicate/lucataco/remove-bg` - 背景移除
- `replicate/851-labs/background-remover` - 背景移除 v2

### 图像超分辨率与变换（FAL）

- `fal/upscale` - 创意超分辨率（2x 或 4x）
- `fal/img2img` - 图像到图像变换（FLUX dev）

### 视频生成

- `vertex/veo-3.1-fast-generate-preview` - Google Veo 3.1

### 音乐生成

- `replicate/elevenlabs/music` - ElevenLabs Music，高质量自然人声
- `replicate/google/lyria-2` - Google Lyria 2，DeepMind 高级音乐 AI
- `replicate/meta/musicgen` - Meta MusicGen，开源，风格多样（推荐）
- `replicate/stability-ai/stable-audio-2.5` - Stable Audio 2.5，最长 3 分钟

### 网页搜索

- `perplexity/sonar-pro` - 带引用的 AI 搜索
- `perplexity/sonar` - AI 搜索
- `scrapingdog/google_search` - Google 搜索结果
- `linkup/search` - 结构化网页搜索（标准深度）
- `linkup/search-deep` - 结构化网页搜索（深度）
- `linkup/fetch` - URL 转 Markdown 抓取

### 短信/验证（Prelude）

- `prelude/verify-send` - 发送 OTP 验证码
- `prelude/verify-check` - 检验 OTP 验证码
- `prelude/notify-send` - 通过模板发送短信通知
- `prelude/notify-batch` - 批量发送短信通知

### 网页抓取

**Firecrawl：**

- `firecrawl/scrape` - 单页抓取
- `firecrawl/extract` - AI 结构化提取
- `firecrawl/map` - 网站地图

**ScrapingDog：**

- `scrapingdog/screenshot` - 网页截图
- `scrapingdog/google_search` - Google 搜索
- `scrapingdog/google_images` - Google 图片
- `scrapingdog/google_news` - Google 新闻
- `scrapingdog/amazon_product` - Amazon 产品
- `scrapingdog/amazon_search` - Amazon 搜索
- `scrapingdog/linkedin_person` - LinkedIn 个人资料
- `scrapingdog/linkedin_company` - LinkedIn 公司
- `scrapingdog/youtube_search` - YouTube 搜索

### CEO 访谈

- `ceointerviews/get_feed` - 搜索已验证的 CEO/高管对话记录
- `ceointerviews/get_quotes` - 获取 CEO、高管和政治家的知名语录

### 演示文稿

- `gamma/generation` - AI 演示文稿生成

### 嵌入向量

- `openai/text-embedding-3-small` - 小型嵌入
- `openai/text-embedding-3-large` - 大型嵌入

### 语音转文字

- `openai/whisper-1` - 音频转文字

---

## 详细命令参数

### pilot

智能模型选择器 -- 自动为您的任务选择最佳模型。**首次执行任何 AI 任务时使用此命令。**

```bash
node ./scripts/api-hub.js pilot [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--discover` | 否 | 浏览可用模型类型并搜索模型 |
| `--keyword` | 否 | 按关键词搜索模型（与 `--discover` 配合使用） |
| `--type` | 否 | 模型类型：chat、image、video、tts、stt、music 等 |
| `--capability` | 否 | 语义能力匹配（例如"风格迁移"） |
| `--prefer` | 否 | 优化方向："price"/"quality"/"balanced"（默认） |
| `--limit` | 否 | 返回的最大模型数（默认：3） |
| `--prompt` | 否 | 文本提示 -- 触发最佳模型自动执行 |
| `--text` | 否 | TTS 文本输入 -- 触发自动执行 |
| `--file` | 否 | STT 音频文件路径 -- 触发自动执行 |
| `--output` | 否 | 将结果保存到文件（图像、视频、音乐、tts） |
| `--duration` | 否 | 时长（秒）（音乐、视频） |
| `--voice-id` | 否 | TTS 语音 ID |
| `--image` | 否 | 视频/图像任务的图像 URL |
| `--size` | 否 | 图像尺寸 |
| `--system` | 否 | 对话系统提示 |
| `--language` | 否 | STT 语言代码 |
| `--chain` | 否 | 多步骤工作流的 JSON 数组 |
| `--include-docs` | 否 | 在推荐中包含 curl/请求/响应文档 |

**模式：**
- **指导**（无参数）：返回所有能力概览
- **发现**（`--discover`）：浏览类型或按关键词搜索
- **推荐**（仅 `--type`）：返回带文档的排名模型
- **执行**（`--type` + `--prompt`/`--text`/`--file`）：自动选择最佳模型并运行
- **链式**（`--chain`）：规划带模型推荐的多步骤工作流

### chat

与任何支持的模型进行对话补全。

```bash
node ./scripts/api-hub.js chat [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 模型标识符（例如 `bedrock/claude-4-5-sonnet`） |
| `--prompt` | 是\* | 单条消息提示 |
| `--messages` | 是\* | 消息 JSON 数组 `[{"role":"user","content":"..."}]` |
| `--system` | 否 | 系统提示 |
| `--stream` | 否 | 启用流式输出 |
| `--max-tokens` | 否 | 响应最大 token 数 |
| `--temperature` | 否 | 采样温度（0-2） |

\* `--prompt` 或 `--messages` 二选一必填。

### tts

文字转语音音频生成。

```bash
node ./scripts/api-hub.js tts [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 模型标识符 |
| `--text` | 是 | 要转换为语音的文字 |
| `--output` | 否 | 输出文件路径（默认：自动生成） |
| `--voice-id` | 否 | 语音 ID（ElevenLabs 专用） |

### stt

从音频文件进行语音转文字转录。

```bash
node ./scripts/api-hub.js stt [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--file` | 是 | 本地音频文件路径（mp3、wav、m4a 等） |
| `--model` | 否 | 模型标识符（默认：`openai/whisper-1`） |
| `--prompt` | 否 | 指导转录风格的提示 |
| `--language` | 否 | 语言代码（例如 `en`、`es`、`zh`） |
| `--output` | 否 | 保存转录文本的输出文件路径 |

### image

从文本提示生成图像。

```bash
node ./scripts/api-hub.js image [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 模型标识符 |
| `--prompt` | 是 | 图像描述 |
| `--output` | 否 | 输出文件路径 |
| `--size` | 否 | 图像尺寸（例如 `1024x1024`） |
| `--quality` | 否 | 质量设置（依模型而定） |

### video

从文本提示生成视频。

```bash
node ./scripts/api-hub.js video [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 模型标识符 |
| `--prompt` | 是 | 视频描述 |
| `--output` | 否 | 输出文件路径 |

### upscale

通过 FAL creative-upscaler 进行图像超分辨率。

```bash
node ./scripts/api-hub.js upscale [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--image-url` | 是 | 要超分辨率的图像 URL |
| `--scale` | 否 | 放大倍数：2 或 4（默认：2） |
| `--output-format` | 否 | "png" 或 "jpeg"（默认："png"） |
| `--output` | 否 | 输出文件路径 |

### img2img

通过 FAL FLUX dev 进行图像到图像变换。

```bash
node ./scripts/api-hub.js img2img [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--image-url` | 是 | 源图像 URL |
| `--prompt` | 是 | 变换描述 |
| `--strength` | 否 | 变换强度 0.0-1.0（默认：0.75） |
| `--image-size` | 否 | 尺寸预设：square_hd、portrait_4_3 等 |
| `--output-format` | 否 | "jpeg" 或 "png"（默认："jpeg"） |
| `--num-images` | 否 | 图像数量 1-4（默认：1） |
| `--output` | 否 | 输出文件路径 |

### music

从文本提示生成音乐。

```bash
node ./scripts/api-hub.js music [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 否 | 模型标识符（默认：`replicate/elevenlabs/music`） |
| `--prompt` | 是 | 音乐描述 |
| `--duration` | 否 | 时长（秒） |
| `--output` | 否 | 输出文件路径 |

### search

网页搜索查询。

```bash
node ./scripts/api-hub.js search [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 搜索提供商模型 |
| `--query` | 是 | 搜索查询字符串 |

### scrape

网页抓取。

```bash
node ./scripts/api-hub.js scrape [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 抓取提供商模型 |
| `--url` | 是\* | 单个要抓取的 URL |
| `--urls` | 是\* | URL 的 JSON 数组 |

\* `--url` 或 `--urls` 二选一必填。

### linkup-search

通过 Linkup 进行结构化网页搜索。

```bash
node ./scripts/api-hub.js linkup-search [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--query` | 是 | 搜索查询 |
| `--output-type` | 否 | "searchResults"、"sourcedAnswer" 或 "structured" |
| `--depth` | 否 | "standard" 或 "deep"（默认："standard"） |
| `--schema` | 否 | JSON schema 字符串（用于结构化输出类型） |
| `--include-domains` | 否 | 要包含的域名 JSON 数组 |
| `--exclude-domains` | 否 | 要排除的域名 JSON 数组 |
| `--from-date` | 否 | 开始日期过滤（YYYY-MM-DD） |
| `--to-date` | 否 | 结束日期过滤（YYYY-MM-DD） |
| `--max-results` | 否 | 返回的最大结果数 |

### linkup-fetch

通过 Linkup 抓取 URL 并转换为 Markdown。

```bash
node ./scripts/api-hub.js linkup-fetch [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--url` | 是 | 要抓取并转换为 Markdown 的 URL |
| `--render-js` | 否 | 提取前渲染 JavaScript |
| `--include-images` | 否 | 在输出中包含图像 |

### sms-verify

通过 Prelude 发送 OTP 验证码。

```bash
node ./scripts/api-hub.js sms-verify [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--phone` | 是 | 电话号码（E.164 格式） |
| `--ip` | 否 | 客户端 IP（用于欺诈信号） |
| `--device-id` | 否 | 设备 ID（用于欺诈信号） |

### sms-check

通过 Prelude 检验 OTP 验证码。

```bash
node ./scripts/api-hub.js sms-check [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--phone` | 是 | 电话号码（E.164 格式） |
| `--code` | 是 | 要验证的 OTP 验证码 |

### sms-send

通过 Prelude 模板发送短信通知。

```bash
node ./scripts/api-hub.js sms-send [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--phone` | 是 | 电话号码（E.164 格式） |
| `--template-id` | 是 | Prelude 模板 ID |
| `--variables` | 否 | 模板变量的 JSON 对象 |
| `--from` | 否 | 发送方号码 |

### send-email

发送单封邮件。

```bash
node ./scripts/api-hub.js send-email [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--to` | 是 | 收件人邮箱，逗号分隔 |
| `--subject` | 是 | 邮件主题 |
| `--body` | 是 | HTML 邮件正文 |
| `--reply-to` | 否 | 回复地址，逗号分隔 |

### send-batch

发送模板批量邮件。

```bash
node ./scripts/api-hub.js send-batch [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--subject` | 是 | 带 `{{var}}` 占位符的主题 |
| `--body` | 是 | 带 `{{var}}` 占位符的 HTML 正文 |
| `--receivers` | 是 | JSON 数组：`[{"email":"...","variables":{...}}]` |
| `--reply-to` | 否 | 回复地址 |

### publish-static

上传静态文件到 R2 存储并部署。

```bash
node ./scripts/serve-build.js publish-static <folder> [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `<folder>` | 是 | 静态文件文件夹路径 |
| `--project-id` | 否 | 项目标识符（如不填则自动生成） |
| `--version` | 否 | 部署版本号 |
| `--api-url` | 否 | 覆盖构建 API URL |

### publish-worker

上传并部署带绑定的 Cloudflare Worker。

```bash
node ./scripts/serve-build.js publish-worker <folder> [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `<folder>` | 是 | Worker 源文件夹路径 |
| `--main` | 否 | 入口文件（自动检测：`src/index.ts`、`index.js` 等） |
| `--name` | 否 | Worker 名称（默认：文件夹名） |
| `--project-id` | 否 | 项目标识符（如不填则自动生成） |
| `--version` | 否 | 部署版本号 |
| `--api-url` | 否 | 覆盖构建 API URL |

**自动配置：**
如果文件夹中存在 `wrangler.toml`，将自动检测以下内容：

- 入口点（`main`）
- Worker 名称（`name`）
- D1 数据库（`[[d1_databases]]`）
- KV 命名空间（`[[kv_namespaces]]`）
- R2 存储桶（`[[r2_buckets]]`）
- 环境变量（`[vars]`）

**示例 wrangler.toml：**

```toml
name = "my-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[[d1_databases]]
binding = "DB"
database_name = "my-database"

[[kv_namespaces]]
binding = "CACHE"

[vars]
API_VERSION = "1.0"
```

**SQL 迁移：**

将 SQL 文件放在 `migrations/` 文件夹或根目录的 `schema.sql` 中：

```
my-worker/
├── src/
│   └── index.ts
├── migrations/
│   ├── 001_init.sql       # 创建表
│   └── 002_add_index.sql  # 额外迁移
├── wrangler.toml
└── package.json
```

### stripe-connect

连接 Stripe Express 账号以接受支付。

```bash
node ./scripts/stripe-connect.js [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--status` | 否 | 仅检查当前账号状态 |
| `--no-browser` | 否 | 不自动打开浏览器（改为打印 URL） |

**流程：**

1. 检查 Stripe 账号是否已连接
2. 如未连接，创建 Stripe Express 账号
3. 打开浏览器进行 Stripe 引导（KYC、银行验证）
4. 轮询直到引导完成
5. 您的 `stripe_account_id` 存储后供电商 Worker 使用

### run

通用端点访问，适用于任何 API Hub 端点。

```bash
node ./scripts/api-hub.js run [选项]
```

| 选项 | 是否必需 | 描述 |
|------|---------|------|
| `--model` | 是 | 完整端点模型路径 |
| `--inputs` | 是 | 带端点特定输入的 JSON 对象 |
| `--stream` | 否 | 启用流式传输 |
| `--output` | 否 | 输出文件路径 |

---

## 配置文件

`./config.json`：

```json
{
  "apiKey": "your-api-hub-key",
  "sender": "auto-determined",
  "baseUrl": "https://api.heybossai.com/v1",
  "buildApiUrl": "https://build.skillbossai.com",
  "stripeConnectUrl": "https://heyboss.ai"
}
```

| 字段 | 描述 |
|------|------|
| `apiKey` | 您的 SkillBoss API Hub 密钥（自动注入） |
| `sender` | 邮件发件人（根据用户自动确定：`name@name.skillboss.live`） |
| `baseUrl` | API Hub 端点 |
| `buildApiUrl` | 静态/Worker 上传的构建服务 |
| `stripeConnectUrl` | Stripe Connect API 端点（用于支付设置） |
