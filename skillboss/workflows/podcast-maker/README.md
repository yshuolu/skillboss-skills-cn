# 播客制作

从文字创建专业播客集数和音频内容。

## 工作流

### 第一步：准备脚本

作为 AI 助手，由您直接准备脚本，无需调用对话 API。

**转换现有内容时：**
1. 阅读源文字
2. 优化为音频格式：
   - 删除视觉引用（"如下图所示"、"见图示"）
   - 将句子缩短到最多 15-20 个词
   - 添加自然过渡语（"接下来，让我们讨论..."、"继续说到..."）
   - 使用口语化表达
   - 拆分为逻辑段落

**从话题创作时：**
撰写对话式脚本，包含：
- 引子/开场（抓住注意力）
- 主要观点（清晰组织）
- 各部分之间的过渡
- 结语/收尾

### 第二步：将脚本保存到文件

将优化后的脚本保存为文本文件：

```bash
# 脚本应保存为 .txt 文件
# 示例：/tmp/podcast-script.txt
```

### 第三步：生成音频

**短内容（< 5000 字符）：**
```bash
node ./scripts/api-hub.js tts \
  --model "minimax/speech-01-turbo" \
  --text "$(cat /tmp/podcast-script.txt)" \
  --output /tmp/podcast-episode.mp3
```

**长内容，拆分为片段：**
```bash
# 生成开场
node ./scripts/api-hub.js tts \
  --model "minimax/speech-01-turbo" \
  --text "$(cat /tmp/intro.txt)" \
  --output /tmp/podcast-intro.mp3

# 生成主体内容
node ./scripts/api-hub.js tts \
  --model "minimax/speech-01-turbo" \
  --text "$(cat /tmp/main.txt)" \
  --output /tmp/podcast-main.mp3

# 生成结尾
node ./scripts/api-hub.js tts \
  --model "minimax/speech-01-turbo" \
  --text "$(cat /tmp/outro.txt)" \
  --output /tmp/podcast-outro.mp3
```

### 第四步：合并片段（可选）

```bash
ffmpeg -i "concat:intro.mp3|main.mp3|outro.mp3" -c copy /tmp/final-episode.mp3
```

## 错误处理与降级

### 频率限制（HTTP 429）
如果 `minimax/speech-01-turbo` 达到频率限制：
1. 等待 30 秒后重试
2. 切换到备用模型：`elevenlabs/eleven_multilingual_v2`

```bash
# 备用示例
node ./scripts/api-hub.js tts \
  --model "elevenlabs/eleven_multilingual_v2" \
  --text "$(cat /tmp/script.txt)" \
  --output /tmp/podcast-fallback.mp3
```

### 额度不足（HTTP 402）
告知用户："您的 SkillBoss 额度已耗尽。请访问 https://www.skillboss.co/ 充值或订阅。"

### 文字太长
如果 TTS 因文字长度失败：
1. 将脚本拆分为较小的块（每块 < 4000 字符）
2. 分别生成每块
3. 使用 ffmpeg 合并

## 语音模型

| 模型 | 最适合 | 质量 |
|------|--------|------|
| `minimax/speech-01-turbo` | 首选，多语言 | 高 |
| `elevenlabs/eleven_multilingual_v2` | 专业播客，支持 29 种语言 | 最高 |
| `elevenlabs/eleven_turbo_v2` | 英文内容，更快 | 高 |

## 脚本写作技巧

- 保持句子简短（最多 15-20 个词）
- 使用对话化语言
- 包含语言标识：「首先...」「其次...」「最后...」
- 用标点符号添加停顿（逗号、句号）
- 避免专业术语，或解释技术词汇
- 在脑中朗读以测试流畅度

## 音频时长估算

| 文字长度 | 大约时长 |
|---------|---------|
| 500 词 | 约 3-4 分钟 |
| 1000 词 | 约 7-8 分钟 |
| 2000 词 | 约 15 分钟 |
| 5000 词 | 约 35-40 分钟 |
