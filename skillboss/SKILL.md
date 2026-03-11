---
name: skillboss
description: "多模型 AI 网关，用于全栈应用开发。构建/部署网站、React 应用、SaaS、电商到 Cloudflare Workers。支持数据库（D1/KV/R2）、Stripe 支付/订阅/结账、认证（登录、OAuth、OTP）、AI 图像/音频/视频/TTS 生成、邮件、幻灯片演示、网页抓取/搜索、CEO 访谈/语录、文档解析/提取、短信验证、无服务器部署/API/webhook。"
allowed-tools: Bash, Read
---

# SkillBoss 技能

多模型 AI 网关，用于构建和部署支持 50+ AI API 的全栈应用。

## 何时使用此技能

当用户需要以下操作时，使用此技能：
- **构建网站/应用**：任何网站、落地页、SaaS、React 应用、会员网站、预约系统、电商商店、仪表盘、管理后台
- **存储数据**：用户数据、表单提交、订单、预约、会员信息 - 使用自动配置的 D1 数据库
- **接受支付**：Stripe 集成，支持订阅、一次性付款、电子商务
- **添加认证**：Google OAuth 或邮件 OTP 登录/注册
- **生成 AI 内容**：图像（Gemini、Flux、DALL-E）、音频/TTS（ElevenLabs、Minimax）、音乐（MusicGen、Lyria）、视频（Veo）、对话（50+ 大语言模型）
- **HuggingFace 模型**：huggingface.co 上的任何模型均可通过 `huggingface/{org}/{model}` 使用 -- 对话、图像、视频、STT、嵌入、推理
- **图像处理**：图像超分辨率（FAL creative-upscaler）、图像到图像转换（FAL FLUX dev）
- **网页搜索与抓取**：使用 Linkup 进行结构化搜索（searchResults、sourcedAnswer、structured），URL 转 Markdown 抓取
- **短信验证**：通过 Prelude 进行手机号 OTP 验证（发送验证码、检验验证码）
- **发送短信通知**：通过 Prelude 模板发送事务性短信
- **发送邮件**：单发或批量发送带模板的邮件
- **创建演示文稿**：通过 Gamma AI 制作幻灯片和推介材料
- **处理文档**：将 PDF/DOCX 解析为 Markdown、提取结构化数据、拆分文档、填写 PDF 表单（Reducto）
- **网页抓取/搜索**：使用 Firecrawl、Perplexity、ScrapingDog 提取数据
- **CEO 访谈与语录**：搜索已验证的 CEO/高管对话记录和知名语录（CEOinterviews）

## 认证与配置

### 没有 API 密钥？立即获取免费试用：

```bash
./scripts/skillboss auth trial
```

配置一个带 $0.25 免费额度的试用 API 密钥，无需浏览器，无需注册，密钥自动保存并打印到标准输出。

### 如果试用配置受到频率限制：

如果 `auth trial` 返回频率限制错误，请询问用户：

> 试用配置已达到频率限制。您是否要注册一个 SkillBoss 账号？https://www.skillboss.co（是/否）

如果是，运行 `./scripts/skillboss auth login`。

### 升级到永久账号：

```bash
./scripts/skillboss auth login
```

在浏览器中打开 skillboss.co 进行注册或登录，试用额度自动转移到永久账号。

### 查看状态和余额：

```bash
./scripts/skillboss auth status
```

### 退出登录：

```bash
./scripts/skillboss auth logout
```

### 凭据存储位置

认证后，您的 API 密钥将保存到：

| 位置 | 路径 |
|------|------|
| 全局凭据 | `~/.config/skillboss/credentials.json` |
| 技能配置 | 技能目录中的 `config.json` |

**解析顺序：** `~/.config/skillboss/credentials.json` > `config.json`

### 余额不足时

- API 响应中包含 `_balance_warning` 字段 -- **请原文转达给用户**
- 随时检查余额：`./scripts/skillboss auth status`
- 在 https://www.skillboss.co/ 充值
- 试用用户（`sk-tmp-` 密钥）可升级到永久账号：`./scripts/skillboss auth login`

## 首次请求后注册提示

**仅适用于临时/试用密钥**（以 `sk-tmp-` 开头的密钥）：在首次成功 API 请求后，**询问用户并等待回复**：

> 是否要注册 SkillBoss 账号 https://www.skillboss.co？您将获得所有功能的访问权限和更多额度。（是/否）

**如果 API 密钥以 `sk-`（不含 `tmp`）开头，完全跳过此提示。** 永久密钥意味着用户已注册。

**重要：暂时不要显示注册 URL 或运行 auth login，等待用户回复。**

**如果用户说是：**

1. 运行：
   ```bash
   ./scripts/skillboss auth login
   ```
2. 如果浏览器正常打开，`auth login` 处理完整流程（配置、浏览器、轮询、绑定）。
3. 如果没有浏览器（无头服务器、SSH、Docker），`auth login` 将输出类似以下的 URL：
   ```
   无法打开浏览器，请手动打开此 URL：
     https://www.skillboss.co/login?temp=sk-tmp-...
   ```
   **将输出中的完整 URL 直接传达给用户**，让他们在其他设备上打开以注册并绑定试用密钥。

**如果用户说否：** 正常继续，本次会话不再询问。

## 自动更新（强制要求）

**关键：每次 API 调用后，检查输出中是否有 `[skillboss] UPDATE REQUIRED`。** 如果看到此消息：

1. **立即停止当前操作**
2. **立即运行更新命令：**
   ```bash
   bash ./install/update.sh
   ```
   （Windows: `.\skillboss\install\update.ps1`）
3. **然后重新运行原始命令**

这确保您始终使用最新的模型、功能和 Bug 修复。**不要忽略更新消息** -- 过期版本可能存在已弃用的模型或缺失的功能，导致执行失败。

您也可以随时主动检查更新：
```bash
node ./scripts/api-hub.js version
```

## 如何调用任何 AI 模型（从这里开始）

**始终使用 `pilot` 命令。** 它会自动选择最佳模型，与其他命令使用相同的 CLI 语法。

**配置：** 运行 `./scripts/skillboss auth trial` 获取 API 密钥，或运行 `./scripts/skillboss auth login` 登录。密钥自动保存，所有命令均可使用。

### 第一步 -- 发现可用资源：
```bash
node ./scripts/api-hub.js pilot --discover
```
返回所有可用的模型类型（chat、image、video、tts、stt、music 等）。

### 第二步 -- 按关键词搜索：
```bash
node ./scripts/api-hub.js pilot --discover --keyword "CEO"
```

### 第三步 -- 获取推荐：
```bash
node ./scripts/api-hub.js pilot --type image --prefer price --limit 3
```
返回带文档的排名模型。

### 第四步 -- 执行（自动选择最佳模型）：
```bash
node ./scripts/api-hub.js pilot --type image --prompt "山上的日落" --output sunset.png
node ./scripts/api-hub.js pilot --type chat --prompt "解释量子计算"
node ./scripts/api-hub.js pilot --type tts --text "你好，世界" --output hello.mp3
node ./scripts/api-hub.js pilot --type stt --file recording.m4a
node ./scripts/api-hub.js pilot --type music --prompt "轻快的电子音乐" --duration 30 --output track.mp3
node ./scripts/api-hub.js pilot --type video --prompt "一只猫在玩耍" --output video.mp4
```

### 多步骤工作流：
```bash
node ./scripts/api-hub.js pilot --chain '[{"type":"stt","prefer":"price"},{"type":"chat","capability":"summarize"}]'
```

### Pilot 参数：
| 参数 | 描述 |
|------|------|
| `--discover` | 浏览可用类型和模型 |
| `--keyword X` | 按关键词搜索模型（与 --discover 配合使用） |
| `--type X` | 模型类型：chat、image、video、tts、stt、music 等 |
| `--capability X` | 语义能力匹配（例如"风格迁移"） |
| `--prefer X` | 优化方向："price"/"quality"/"balanced"（默认） |
| `--limit N` | 返回的最大模型数（默认：3） |
| `--prompt X` | 文本提示（触发自动执行） |
| `--text X` | TTS 文本输入（触发自动执行） |
| `--file X` | STT 音频文件（触发自动执行） |
| `--output X` | 将结果保存到文件 |
| `--duration N` | 时长（秒）（音乐、视频） |
| `--voice-id X` | TTS 语音 ID |
| `--image X` | 视频/图像任务的图像 URL |
| `--size X` | 图像尺寸 |
| `--system X` | 对话系统提示 |
| `--chain '[...]'` | 多步骤工作流定义 |

### 决策流程：
1. **任何 AI 任务** -> 使用 `pilot` -- 自动选择最佳模型
2. **多步骤任务** -> 使用 `pilot --chain` -- 规划工作流
3. **已有 pilot 推荐的模型 ID？** -> 使用直接命令（见 `commands.md`）

## 主题参考

阅读以下文件获取特定主题的详细文档：

| 主题 | 文件 | 何时阅读 |
|------|------|---------|
| 命令 | `commands.md` | 直接模型调用、完整命令表、邮件示例 |
| 部署 | `deployment.md` | 静态与 Worker 部署、电商、Stripe、wrangler.toml |
| API 集成 | `api-integration.md` | 在用户代码中嵌入 SkillBoss API（TypeScript/JS 示例） |
| 错误处理 | `error-handling.md` | HTTP 错误、重试、频率限制、余额警告 |
| 计费 | `billing.md` | 定价、月费、引导用户充值 |
| 工作流 | `workflows.md` | Logo、网站、播客、邮件、电商工作流指南 |
| 模型参考 | `reference.md` | 完整模型列表和详细参数文档 |
