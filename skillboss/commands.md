# 命令参考

> **优先使用 `pilot`（见 SKILL.md）。** 这些命令适用于您已从 pilot 推荐中获得模型 ID 的情况。

以下示例假设您在 AI 工具的技能目录中（包含 `skillboss/` 的文件夹）。

## 直接模型调用

### 对话：
```bash
node ./scripts/api-hub.js chat --model MODEL_ID --prompt "你好" --stream
```

### 图像：
```bash
node ./scripts/api-hub.js image --prompt "日落美景" --output /tmp/sunset.png
```

### 视频：
```bash
node ./scripts/api-hub.js video --prompt "一只猫在玩耍" --output /tmp/cat.mp4
```

### 音乐：
```bash
node ./scripts/api-hub.js music --prompt "轻快的电子音乐" --output /tmp/music.mp3
```

### TTS（文字转语音）：
```bash
node ./scripts/api-hub.js tts --model MODEL_ID --text "你好" --output /tmp/hello.mp3
```

### STT（语音转文字）：
```bash
node ./scripts/api-hub.js stt --file recording.mp3
```

### 图像超分辨率 / 图像转图像：
```bash
node ./scripts/api-hub.js upscale --image-url "https://example.com/photo.jpg" --output /tmp/upscaled.png
node ./scripts/api-hub.js img2img --image-url "https://example.com/photo.jpg" --prompt "水彩风格" --output /tmp/result.jpg
```

### 文档处理：
```bash
node ./scripts/api-hub.js document --model MODEL_ID --url "https://example.com/doc.pdf"
```

### 搜索 / 抓取 / Linkup：
```bash
node ./scripts/api-hub.js linkup-search --query "最新 AI 资讯"
node ./scripts/api-hub.js linkup-fetch --url "https://example.com"
```

### 短信 / 邮件：
```bash
node ./scripts/api-hub.js sms-verify --phone "+8612345678901"
node ./scripts/api-hub.js send-email --to "user@example.com" --subject "你好" --body "<p>您好！</p>"
```

### 通用运行：
```bash
node ./scripts/api-hub.js run --model MODEL_ID --inputs '{"key":"value"}'
```

### 部署：
```bash
node ./scripts/serve-build.js publish-static ./dist
node ./scripts/serve-build.js publish-worker ./worker
node ./scripts/stripe-connect.js
```

## 完整命令表

| 命令 | 描述 | 主要参数 |
|------|------|---------|
| **`pilot`** | **智能模型选择器 -- 自动选择最佳模型（推荐）** | `--type`、`--prompt`/`--text`/`--file`、`--discover`、`--prefer`、`--output` |
| `chat` | 对话完成 | `--model`、`--prompt`/`--messages`、`--system`、`--stream` |
| `tts` | 文字转语音 | `--model`、`--text`、`--voice-id`、`--output` |
| `stt` | 语音转文字 | `--file`、`--model`、`--language`、`--output` |
| `image` | 图像生成 | `--prompt`、`--size`、`--output`、`--model` |
| `upscale` | 图像超分辨率 | `--image-url`、`--scale`、`--output` |
| `img2img` | 图像转图像变换 | `--image-url`、`--prompt`、`--strength`、`--output` |
| `video` | 视频生成 | `--prompt`、`--output`、`--image`、`--duration`、`--model` |
| `music` | 音乐生成 | `--prompt`、`--duration`、`--output`、`--model` |
| `search` | 网页搜索 | `--model`、`--query` |
| `linkup-search` | 结构化网页搜索 | `--query`、`--output-type`、`--depth` |
| `linkup-fetch` | URL 转 Markdown 抓取 | `--url`、`--render-js` |
| `scrape` | 网页抓取 | `--model`、`--url`/`--urls` |
| `document` | 文档处理 | `--model`、`--url`、`--schema`、`--output` |
| `gamma` | 演示文稿 | `--model`、`--input-text` |
| `sms-verify` | 发送 OTP 验证码 | `--phone` |
| `sms-check` | 检验 OTP 验证码 | `--phone`、`--code` |
| `sms-send` | 发送短信通知 | `--phone`、`--template-id` |
| `send-email` | 单发邮件 | `--to`、`--subject`、`--body` |
| `send-batch` | 批量发送邮件 | `--receivers`、`--subject`、`--body` |
| `publish-static` | 发布到 R2 | `<folder>`、`--project-id` |
| `publish-worker` | 部署 Worker | `<folder>`、`--main`、`--name` |
| `stripe-connect` | 连接 Stripe | `--status` |
| `run` | 通用端点（按 ID 调用任何模型） | `--model`、`--inputs`、`--stream`、`--output` |
| `list-models` | 列出可用模型 | `--type`、`--vendor` |
| `version` | 检查更新 | （无） |

## 发现模型

使用 `pilot --discover` 浏览所有可用模型，或使用 `pilot --discover --keyword "搜索词"` 进行搜索。

```bash
node ./scripts/api-hub.js pilot --discover
node ./scripts/api-hub.js pilot --discover --keyword "CEO"
node ./scripts/api-hub.js list-models --type chat
```

## 邮件示例

### 单发邮件：
```bash
node ./scripts/api-hub.js send-email --to "a@b.com,c@d.com" --subject "更新通知" --body "<p>内容在此</p>"
```

### 模板批量发送：
```bash
node ./scripts/api-hub.js send-batch \
  --subject "你好 {{name}}" \
  --body "<p>你好 {{name}}，订单 #{{order_id}} 已准备就绪。</p>" \
  --receivers '[{"email":"alice@b.com","variables":{"name":"小明","order_id":"123"}}]'
```
