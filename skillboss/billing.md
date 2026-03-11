# 计费与订阅

SkillBoss 需要有效的订阅或额度。

**网站：** https://www.skillboss.co/

## 月度费用

| 功能 | 费用（额度） | 费用（美元） | 备注 |
|------|------------|------------|------|
| 登录集成 | 50/月 | $2.50/月 | 每个带认证的项目 |
| 自定义域名 | 200/月 | $10/月 | 每个绑定到项目的域名 |
| D1 数据库存储 | 100/GB/月 | $5/GB/月 | 最低 0.1 GB |

## 何时引导用户

- 没有 API 密钥 -> `./scripts/skillboss auth trial`（即时获取）或 `./scripts/skillboss auth login`（永久账号）
- 额度耗尽 -> "请访问 https://www.skillboss.co/ 充值或开启自动充值"
- API 密钥无效 -> `./scripts/skillboss auth login` 刷新凭据
