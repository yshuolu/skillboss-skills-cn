# Logo 制作

使用 AI 驱动的图像生成设计专业 Logo 和图标。

## 工作流

### 第一步：收集需求

询问用户：
- 品牌名称和行业
- 风格偏好（极简、现代、复古、活泼、专业）
- 颜色偏好或现有品牌颜色
- 使用场景（网站、应用、印刷、社交媒体）

### 第二步：构建图像提示词

作为 AI 助手，由您直接构建优化的提示词，无需调用对话 API。

**提示词结构：**
```
[风格] logo for [品牌/概念], [视觉元素], [颜色], [额外细节], clean vector style, professional brand identity, white background
```

**示例提示词：**
- "minimalist coffee cup logo, steam forming letter M, warm brown and cream colors, clean lines, professional brand identity, white background"
- "modern tech startup logo, abstract geometric shape, blue and purple gradient, sleek and professional, white background"
- "playful mascot logo, friendly owl character, orange and teal colors, cartoon style, white background"

### 第三步：生成 Logo 变体

生成 2-3 个不同风格的变体：

```bash
# 变体 1：主要风格
node ./scripts/api-hub.js image \
  --model "vertex/gemini-2.5-flash-image-preview" \
  --prompt "[您的提示词]" \
  --output /tmp/logo-v1.png

# 变体 2：备选方案
node ./scripts/api-hub.js image \
  --model "vertex/gemini-2.5-flash-image-preview" \
  --prompt "[修改后的不同风格提示词]" \
  --output /tmp/logo-v2.png
```

### 第四步：根据反馈迭代

根据用户反馈调整提示词并重新生成。

## 错误处理与降级

### 频率限制（HTTP 429）
如果 `gemini-2.5-flash-image-preview` 达到频率限制：
1. 等待 30 秒后重试
2. 切换到备用模型：`vertex/gemini-3-pro-image-preview`
3. 最后选择：`replicate/black-forest-labs/flux-schnell`

```bash
# 备用示例
node ./scripts/api-hub.js image \
  --model "vertex/gemini-3-pro-image-preview" \
  --prompt "[提示词]" \
  --output /tmp/logo-fallback.png
```

### 额度不足（HTTP 402）
告知用户："您的 SkillBoss 额度已耗尽。请访问 https://www.skillboss.co/ 充值或订阅。"

## 模型

| 模型 | 适用场景 | 速度 |
|------|---------|------|
| `vertex/gemini-2.5-flash-image-preview` | 首选，快速 | 快速 |
| `vertex/gemini-3-pro-image-preview` | 更高质量 | 中速 |
| `replicate/black-forest-labs/flux-schnell` | 备用选项 | 快速 |

## 提示词技巧

- 添加"white background"便于后期编辑
- 添加"vector style"或"flat design"获得更简洁的 Logo
- 指定"minimalist"避免过于复杂的设计
- 明确指定颜色名称
- 添加"professional brand identity"获得商业适用结果
