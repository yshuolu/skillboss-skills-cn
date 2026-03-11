# 邮件营销活动

创建并发送专业的邮件营销活动。

## 工作流

### 第一步：收集活动详情

询问用户：
- 活动类型（欢迎邮件、促销邮件、新闻通讯、公告）
- 目标受众
- 核心信息和 CTA（行动召唤）
- 收件人列表（邮箱和个性化数据）

### 第二步：准备邮件内容

作为 AI 助手，由您直接撰写邮件内容，无需调用对话 API。

**邮件结构：**
```html
<html>
<body style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
  <h1>[带 {{name}} 个性化的标题]</h1>
  <p>[开场段落 - 吸引读者]</p>
  <p>[主要信息 - 核心价值主张]</p>
  <a href="[CTA_LINK]" style="display: inline-block; background: #007bff; color: white; padding: 12px 24px; text-decoration: none; border-radius: 4px;">[CTA 按钮文字]</a>
  <p>[结语]</p>
  <p>此致，<br>[发件人姓名]</p>
</body>
</html>
```

### 第三步：单封邮件测试

批量发送前始终先测试：

```bash
node ./scripts/api-hub.js send-email \
  --to "your-test-email@example.com" \
  --subject "测试：[您的主题行]" \
  --body "<html><body>[您的邮件 HTML]</body></html>"
```

### 第四步：发送批量活动

准备带邮箱和变量的收件人 JSON：

```bash
node ./scripts/api-hub.js send-batch \
  --subject "{{name}} 您好，[主题行]" \
  --body "<html><body><p>{{name}} 您好，</p>[邮件内容]</body></html>" \
  --receivers '[
    {"email":"alice@example.com","variables":{"name":"小红"}},
    {"email":"bob@example.com","variables":{"name":"小明"}}
  ]'
```

## 输入格式

### 收件人 JSON 结构

```json
[
  {
    "email": "user@example.com",
    "variables": {
      "name": "张三",
      "product_name": "SkillBoss",
      "discount": "20",
      "promo_code": "SAVE20",
      "cta_link": "https://example.com/offer"
    }
  }
]
```

### 模板变量

在主题和正文中使用 `{{variable_name}}`，每个收件人必须有对应的变量。

**模板中可用的变量：**
- `{{name}}` - 收件人姓名
- `{{email}}` - 收件人邮箱
- 在收件人 JSON 中定义的任何自定义变量

## 错误处理与降级

### 请求失败（HTTP 500）
1. 检查邮箱地址格式是否有效
2. 检查 HTML 是否格式正确
3. 重试一次

### 额度不足（HTTP 402）
告知用户："您的 SkillBoss 额度已耗尽。请访问 https://www.skillboss.co/ 充值或订阅。"

### 收件人无效
如果部分邮件发送失败：
- API 返回部分成功并列出失败的邮件
- 仅重试失败的邮件

## 邮件模板

### 欢迎邮件
```html
<html>
<body style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
  <h1>欢迎加入 {{product_name}}，{{name}}！</h1>
  <p>很高兴有您加入我们。</p>
  <p>接下来您可以：</p>
  <ul>
    <li>完善您的个人资料</li>
    <li>探索我们的功能</li>
    <li>加入我们的社区</li>
  </ul>
  <a href="{{cta_link}}" style="display: inline-block; background: #007bff; color: white; padding: 12px 24px; text-decoration: none; border-radius: 4px;">立即开始</a>
  <p>此致，<br>{{product_name}} 团队</p>
</body>
</html>
```

### 促销邮件
```html
<html>
<body style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
  <h1>{{name}}，不要错过这个机会！</h1>
  <p>限时享受 {{discount}}% 折扣优惠。</p>
  <p style="font-size: 24px; font-weight: bold; color: #e74c3c;">使用优惠码：{{promo_code}}</p>
  <a href="{{shop_link}}" style="display: inline-block; background: #e74c3c; color: white; padding: 12px 24px; text-decoration: none; border-radius: 4px;">立即购买</a>
  <p><small>优惠有效期至 {{expiry_date}}</small></p>
</body>
</html>
```

## 最佳实践

- 始终先进行单封邮件测试
- 主题行控制在 50 个字符以内
- 使用个性化（`{{name}}`）提高参与度
- 每封邮件只有一个明确的 CTA
- 确保移动端友好的 HTML（max-width: 600px）
- 在最佳时间发送（周二至周四，上午 10 点至下午 2 点）

## 发件人配置

邮件发件人根据您的账号自动配置为 `username@username.skillboss.live`。
