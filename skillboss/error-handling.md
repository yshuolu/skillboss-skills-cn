# 错误处理与降级

## 自动重试

客户端脚本自动处理临时故障：
- **网络错误**：最多重试 3 次，使用指数退避（5s、10s、15s）
- **频率限制（429）**：使用 `Retry-After` 响应头自动等待并重试

无需手动等待或重试，直接运行命令，让其自动处理临时问题。

## 频率限制（HTTP 429）

当您看到：`Rate limited. Waiting Xs before retry...`（已达频率限制，等待 X 秒后重试...）

客户端自动处理此问题。如果所有重试都失败，请考虑：
1. 等待几分钟后再次运行
2. 使用 `pilot` 自动选择备用模型：
```bash
node ./scripts/api-hub.js pilot --type TYPE --prefer price --prompt "..."
```
Pilot 自动路由到适合您任务类型的最佳可用模型。

## 余额不足警告

当 API 响应包含 `_balance_warning` 字段时（在 JSON 响应或最终 SSE 块中）：

**重要：请原文将警告消息转达给用户。** `_balance_warning` 字段包含带有当前余额和操作链接的完整警告。示例响应：
```json
{
  "_balance_warning": "警告：您的余额非常低（3.5 额度）。请访问 https://www.skillboss.co/ 充值。"
}
```

直接告诉用户：`警告：{_balance_warning}`

## 额度不足（HTTP 402）

当您看到：`Insufficient coins`（额度不足）

**检查余额并告知用户：**
```bash
./scripts/skillboss auth status
```

**告知用户：**
```
您的 SkillBoss 额度已耗尽。

继续使用：
1. 访问 https://www.skillboss.co/ 充值或开启自动充值
2. 试用用户：运行 `./scripts/skillboss auth login` 升级到永久账号

充值后，重新执行命令。
```

## 无效令牌（HTTP 401）

当您看到：`Invalid token`（无效令牌）

**修复方法：**
```bash
./scripts/skillboss auth login
```

这将配置新密钥并打开浏览器进行登录。如果用户已有账号，凭据将自动刷新。

## 请求失败（HTTP 500）

1. 使用相同参数重试一次
2. 如果仍然失败，尝试减少输入大小（缩短文本、缩小图像）
3. 向用户报告错误详情
