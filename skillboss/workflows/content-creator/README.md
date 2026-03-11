# 内容创作

使用 AI 驱动的生成功能创建全方位多媒体内容。

## 工作流

### 第一步：明确内容需求

询问用户：
- 平台（网站、Instagram、Twitter、LinkedIn、YouTube、TikTok）
- 内容类型（图像、视频、音频、混合）
- 目标受众和语调
- 核心信息和 CTA

### 第二步：规划内容方案

作为 AI 助手，由您直接规划和创建内容，无需调用对话 API。

确定需要的素材：
- 主视觉图 / 缩略图
- 辅助图形
- 视频（如适用）
- 音频/配音（如适用）
- 文案/字幕

### 第三步：生成视觉素材

```bash
# 主视觉图
node ./scripts/api-hub.js image \
  --model "vertex/gemini-2.5-flash-image-preview" \
  --prompt "[您的视觉概念]" \
  --output /tmp/hero-image.png

# 功能/辅助图
node ./scripts/api-hub.js image \
  --model "vertex/gemini-2.5-flash-image-preview" \
  --prompt "[辅助视觉]" \
  --output /tmp/feature-1.png
```

### 第四步：生成音频（可选）

用于配音或解说：

```bash
node ./scripts/api-hub.js tts \
  --model "elevenlabs/eleven_multilingual_v2" \
  --text "[脚本文字]" \
  --output /tmp/voiceover.mp3
```

### 第五步：生成视频（可选）

用于短促销视频：

```bash
node ./scripts/api-hub.js video \
  --model "vertex/veo-3.1-fast-generate-preview" \
  --prompt "[视频描述]" \
  --output /tmp/promo-video.mp4
```

## 错误处理与降级

### 图像生成（频率限制 429）
1. 等待 30 秒后重试
2. 切换到：`vertex/gemini-3-pro-image-preview`
3. 最后选择：`replicate/black-forest-labs/flux-schnell`

### TTS（频率限制 429）
1. 等待 30 秒后重试
2. 切换到：`openai/tts-1-hd`
3. 最后选择：`minimax/speech-01-turbo`

### 视频（频率限制 429）
暂无备用方案 - 等待后重试。

### 额度不足（HTTP 402）
告知用户："您的 SkillBoss 额度已耗尽。请访问 https://www.skillboss.co/ 充值或订阅。"

## 内容套餐

### 社交媒体套餐
1. 为各平台撰写文案
2. 生成各平台特定尺寸的图像
3. （可选）制作短视频片段

### 产品发布套餐
- 主视觉图（产品主图）
- 功能图形（3-4 个亮点）
- 配音脚本 + 音频
- 社交媒体帖子

### 博客 + 音频组合
- 博客文章头图
- 文章音频版（TTS）
- 社交媒体摘要图

## 平台规格

### 图像尺寸

| 平台 | 尺寸 | 宽高比 |
|------|------|--------|
| Instagram 帖子 | 1080x1080 | 1:1 |
| Instagram 动态 | 1080x1920 | 9:16 |
| Twitter/X | 1200x675 | 16:9 |
| LinkedIn | 1200x627 | 1.91:1 |
| Facebook | 1200x630 | 1.91:1 |
| YouTube 缩略图 | 1280x720 | 16:9 |

### 视频规格

| 平台 | 时长 | 比例 |
|------|------|------|
| TikTok/Reels | 15-60 秒 | 9:16 |
| YouTube Shorts | 最长 60 秒 | 9:16 |
| Twitter/LinkedIn | 30-60 秒 | 16:9 或 1:1 |

## 模型参考

| 类型 | 模型 | 最适合 |
|------|------|--------|
| 图像 | `vertex/gemini-2.5-flash-image-preview` | 首选，快速 |
| 图像 | `vertex/gemini-3-pro-image-preview` | 高质量 |
| 图像 | `replicate/black-forest-labs/flux-schnell` | 备用选项 |
| TTS | `elevenlabs/eleven_multilingual_v2` | 专业配音 |
| TTS | `minimax/speech-01-turbo` | 中文内容 |
| 视频 | `vertex/veo-3.1-fast-generate-preview` | 短促销视频 |

## 技巧

- 保持各素材视觉风格一致
- 使用相同的配色方案和字体
- 生成多个变体以进行 A/B 测试
- 针对各平台需求优化图像
- 保持视频脚本简洁（社交媒体 15-30 秒）
