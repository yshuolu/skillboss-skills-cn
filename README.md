<div align="center">

# <img src="assets/skillboss-logo.svg" alt="SkillBoss" width="56" /> SkillBoss Skills（中文版）

**专为 AI 编程代理打造的生产级技能包**

[![网站](https://img.shields.io/badge/网站-skillboss.co-blue?style=for-the-badge)](https://skillboss.co)
[![Discord](https://img.shields.io/badge/Discord-加入我们-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/U9eM6Vn6g7)
[![文档](https://img.shields.io/badge/文档-帮助中心-green?style=for-the-badge)](https://skillboss.co/help)

</div>

---

SkillBoss 是由 HeyBoss（OpenAI 基金支持）打造的 AI 技能平台，为 Claude Code、Codex 及其他代理平台提供生产级能力，涵盖内容生成、应用构建、产品部署和真实世界工作流自动化。通过提供统一、模块化的技能层，SkillBoss 帮助 AI 代理超越文本边界，大规模可靠地执行真实世界任务。

## 最新动态

**Claude 4.6 Opus** -- SkillBoss 现已支持 Claude 4.6 Opus，这是首个具备 100 万 token 上下文、智能体团队协作和自适应思考的 Opus 模型。在 Terminal-Bench 2.0（65.4%）和 GDPval-AA（1606 Elo）上取得最高分。

**音乐生成** -- 使用 ElevenLabs Music、Google Lyria 2、Meta MusicGen 和 Stable Audio 2.5 通过 AI 生成音乐。支持文本生成音乐，时长可自定义。

**一键部署** -- 使用单条命令将全栈应用（React + Hono）部署到 Cloudflare Workers，自动配置 D1 数据库、KV 和 R2 存储。

<!-- 保留以上 3 条最新内容。添加新内容时，将最旧的移入下方 <details> 块。 -->
<details>
<summary>历史更新</summary>

*（暂无历史更新）*

</details>

## 功能特性

- **100+ AI 服务** -- 大语言模型（Claude、GPT、Gemini、DeepSeek）、图像/视频生成、TTS 等
- **MCP 服务器** -- 原生模型上下文协议支持，适配 Claude Code、Cursor、Windsurf
- **技能包** -- 专为 AI 编程代理打造的生产级技能
- 将网站部署到 Cloudflare Workers
- 自动配置 D1/KV/R2 数据库
- Stripe 支付集成
- Google OAuth / 邮件 OTP 认证
- AI 图像/音频/视频生成
- 邮件发送
- 网页抓取与搜索

<div align="center">

https://github.com/user-attachments/assets/7bb8c3ff-593d-45f5-821d-9cd3fc05d33e

</div>

## 快速开始

### 1. 安装（推荐：让 AI 代理帮您安装）

只需向您的 AI 代理（Claude Code、Codex、OpenClaw 等）发送以下消息：

```
请将 https://github.com/heeyo-life/skillboss-skills 安装到您的技能目录中。
```

AI 将自动为您克隆并安装 SkillBoss Skills。

### 2. 获取 API 密钥并配置

1. 访问 [skillboss.co](https://skillboss.co) 注册或登录
2. 前往 [skillboss.co/console](https://skillboss.co/console) 获取您的 API 密钥
3. 向您的 AI 代理发送以下消息：

```
请将我的 SkillBoss API 密钥：sk-your-api-key-here 设置到 skillboss 的 config.json 文件中。
```

完成！您的 AI 代理现已具备 SkillBoss 技能。

---

### MCP 服务器安装

适用于支持 MCP 的客户端（Claude Code、Cursor、Windsurf、Cline）：

```bash
# Claude Code
claude mcp add skillboss -- npx -y @skillboss/mcp-server

# 或手动添加到 MCP 配置
```

```json
{
  "mcpServers": {
    "skillboss": {
      "command": "npx",
      "args": ["-y", "@skillboss/mcp-server"],
      "env": { "SKILLBOSS_API_KEY": "sk-your-key" }
    }
  }
}
```

### 其他安装方式

<details>
<summary>自动安装脚本（macOS/Linux）</summary>

```bash
bash ./skillboss/install/install.sh
```

</details>

<details>
<summary>手动安装</summary>

将 `skillboss/` 文件夹复制到您 AI 工具的技能目录中：

**全局安装（自动检测）**

| 平台 | 路径 |
|------|------|
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| OpenClaw | `*/openclaw/skills/` |
| Continue.dev | `~/.continue/` |

**项目级安装（手动）**

| 平台 | 路径 |
|------|------|
| Cursor | `.cursor/rules/` |
| Windsurf | `.windsurf/rules/` |
| Cline | `.clinerules/` |

</details>

## 快速使用

让您的 AI 代理：

- "将落地页部署到 Cloudflare Workers"
- "创建一个集成 Stripe 结账的电商网站"
- "为我的博客文章生成 AI 图像"
- "发送邮件通知"
- "从网站抓取产品数据"

## 文档

完整文档请参阅 `skillboss/SKILL.md`。

## 许可证

Apache 2.0
