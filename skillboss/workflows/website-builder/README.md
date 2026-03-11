# 网站构建器

通过 AI 辅助和一键发布，构建和部署静态网站。

## 工作流

### 第一步：了解需求

询问用户：
- 用途（落地页、作品集、产品页、博客）
- 所需内容和版块
- 设计偏好（颜色、风格、参考网站）
- 是否有现有素材（Logo、图片、文案）

### 第二步：生成网站代码

在本地创建网站文件。简单落地页的结构：

```
project/
├── index.html
├── styles.css
└── assets/
    └── (图片、favicon 等)
```

使用现代 HTML/CSS：
- 响应式设计（移动端优先）
- 清晰的语义化标记
- 易于主题定制的 CSS 自定义属性
- 优化的图片

### 第三步：本地预览（可选）

```bash
# 使用 Python 快速预览
python3 -m http.server 8000 -d ./project

# 或使用 Node
npx serve ./project
```

### 第四步：部署到生产环境

```bash
node ./scripts/serve-build.js publish-static ./project --project-id my-site
```

### 第五步：验证部署状态

**成功时**，您将看到：
```
Deployment successful!
URL: https://my-site.skillboss.live
Files uploaded: 12
Project ID: my-site
```

**重要：务必告知用户：**
1. 部署成功
2. 可访问网站的实时 URL
3. 未来更新用的项目 ID

示例回复用户：
> "您的网站已成功部署！现在可以访问 **https://my-site.skillboss.live**。已上传 12 个文件。未来更新时，可以使用相同的项目 ID 重新部署。"

**失败时**，您将看到：
```
Error: [错误消息]
```

常见错误及解决方案：
| 错误 | 原因 | 解决方案 |
|------|------|---------|
| `Folder does not exist` | 路径错误 | 检查文件夹路径是否存在 |
| `No files found` | 文件夹为空 | 确保文件夹包含文件 |
| `API key not found` | 缺少配置 | 检查 `config.json` 中是否有 `apiKey` |
| `Upload failed` | 服务器问题 | 重试，或检查网络 |

### 第六步：更新部署

如需更新，运行相同命令 - 将覆盖现有部署：

```bash
node ./scripts/serve-build.js publish-static ./project --project-id my-site
```

脚本会在项目文件夹中保存 `.skillboss` 文件，未来部署时自动检测项目 ID。

## 示例：落地页

用户："为我的 SaaS 产品构建落地页"

1. **收集信息**：产品名称、标语、功能、CTA
2. **创建结构**：
   - 带标题和 CTA 的 Hero 区块
   - 功能区块（3-4 个主要功能）
   - 社交证明/推荐语
   - 定价（如适用）
   - 带链接的页脚
3. **构建**：生成 HTML/CSS 文件
4. **部署**：发布到 R2

## 快速模板

### 最简落地页结构

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>产品名称</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header><!-- 导航 --></header>
  <main>
    <section class="hero"><!-- Hero 内容 --></section>
    <section class="features"><!-- 功能介绍 --></section>
    <section class="cta"><!-- 行动召唤 --></section>
  </main>
  <footer><!-- 页脚 --></footer>
</body>
</html>
```

## 部署选项

| 选项 | 命令 |
|------|------|
| 新建网站 | `publish-static ./dist --project-id new-site` |
| 更新已有网站 | `publish-static ./dist --project-id existing-site` |
| 带版本号 | `publish-static ./dist --project-id site --version 2` |

## URL 格式与访问

成功部署后：
- **URL 格式**：`https://{project-id}.skillboss.live`
- **SSL**：自动启用（HTTPS）
- **CDN**：通过 Cloudflare 边缘网络提供服务
- **更新**：相同 URL，重新部署时内容替换

示例：
| 项目 ID | 实时 URL |
|---------|---------|
| `my-site` | https://my-site.skillboss.live |
| `acme-landing` | https://acme-landing.skillboss.live |
| `portfolio-2024` | https://portfolio-2024.skillboss.live |

## 错误处理与降级

### 额度不足（HTTP 402）
当您看到：`Insufficient coins`

告知用户："您的 SkillBoss 额度已耗尽。请访问 https://www.skillboss.co/ 充值或订阅。"

### 上传失败（HTTP 500）
1. 使用相同命令重试一次
2. 如果仍然失败，检查：
   - 网络连接
   - 文件大小（大图片可能需要压缩）
   - 文件权限

### API 密钥无效（HTTP 401）
告知用户："您的 SkillBoss API 密钥无效。请访问 https://www.skillboss.co/ 下载新的技能包。"

## 沟通准则

**部署成功后，务必告知用户：**
1. "部署成功"
2. 可点击访问的确切 URL
3. 上传了多少文件
4. 以后如何更新网站

**成功消息示例：**
```
好消息！您的网站现已上线！

**实时 URL**：https://your-site.skillboss.live

您可以在浏览器中打开此链接查看您的网站。我已上传 8 个文件，包括 HTML、CSS 和图片。

以后需要更新网站时，只需修改文件，我会使用相同命令重新部署。
```

**失败后，告知用户：**
1. 出了什么问题
2. 如何修复
3. 主动提出重试

## 技巧

- 保持素材优化（压缩图片、压缩 CSS）
- 使用资源的相对路径
- 部署前在移动端测试
- 项目 ID 将成为 URL 的一部分：`{project-id}.skillboss.live`
- 项目 ID 应使用小写字母和连字符（例如 `my-awesome-site`）
