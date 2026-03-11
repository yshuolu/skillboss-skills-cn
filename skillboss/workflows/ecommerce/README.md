# 电子商务集成工作流

使用 HeyBoss 购物服务和 Stripe 支付构建电商网站。

## 快速开始（推荐）

最快的入门方式是使用全栈模板：

```bash
# 1. 连接 Stripe（一次性设置）
node ~/.claude/skills/skillboss/scripts/stripe-connect.js

# 2. 复制模板
cp -r ~/.claude/skills/skillboss/templates/worker-ecommerce ./my-store
cd my-store

# 3. 安装依赖并构建
npm install
npm run build

# 4. 部署（创建包含项目 ID 的 .skillboss 文件）
node ~/.claude/skills/skillboss/scripts/serve-build.js publish-worker .

# 5. 创建产品（从 .skillboss 自动检测项目 ID）
node ~/.claude/skills/skillboss/scripts/product-manager.js create \
  --name "高级套餐" \
  --price 2999

# 6. 访问您的商店！
```

## 架构概览

SkillBoss 使用**集中式购物服务**进行支付处理：

```
┌─────────────────────┐      ┌───────────────────────────┐
│   您的 Worker       │ ───▶ │  shopping.heybossai.com   │
│   (前端 + API)      │      │  (支付处理)               │
└─────────────────────┘      └───────────────────────────┘
        │                              │
        │                              ▼
        │                    ┌───────────────────────────┐
        │                    │   Stripe (通过 Connect)   │
        ▼                    └───────────────────────────┘
┌─────────────────────┐
│  product-manager.js │
│  (产品 CRUD)        │
└─────────────────────┘
```

**为什么使用这种模式？**
- Stripe 密钥永远不会离开 HeyBoss 基础设施
- Worker 代码中不需要 Stripe SDK
- 通过 CLI 集中管理产品
- 自动处理 webhook

## 分步指南

### 第一步：连接 Stripe（一次性设置）

```bash
node ~/.claude/skills/skillboss/scripts/stripe-connect.js
```

这将：
1. 打开浏览器进入 Stripe 引导流程
2. 创建链接到您 SkillBoss 账号的 Stripe Express 账号
3. 启用 `charges_enabled` 和 `payouts_enabled`

随时检查状态：
```bash
node ~/.claude/skills/skillboss/scripts/stripe-connect.js --status
```

### 第二步：创建产品

通过 `product-manager.js` CLI 管理产品：

```bash
# 列出所有产品
node ~/.claude/skills/skillboss/scripts/product-manager.js list \
  --project-id your-project-id

# 创建一次性购买产品
node ~/.claude/skills/skillboss/scripts/product-manager.js create \
  --project-id your-project-id \
  --name "高级套餐" \
  --description "终身访问高级功能" \
  --price 4999 \
  --currency usd

# 创建订阅产品
node ~/.claude/skills/skillboss/scripts/product-manager.js create \
  --project-id your-project-id \
  --name "月度会员" \
  --price 999 \
  --billing-type recurring \
  --billing-period month

# 更新产品
node ~/.claude/skills/skillboss/scripts/product-manager.js update <product-id> \
  --project-id your-project-id \
  --price 5999

# 删除产品
node ~/.claude/skills/skillboss/scripts/product-manager.js delete <product-id> \
  --project-id your-project-id
```

**产品字段：**

| 字段 | 类型 | 是否必需 | 描述 |
|------|------|---------|------|
| `name` | string | 是 | 产品名称 |
| `description` | string | 否 | 产品描述 |
| `price` | number | 是 | 价格（分为单位，例如 2999 = $29.99） |
| `currency` | string | 否 | 货币代码（默认：usd） |
| `billingType` | string | 否 | `one_time` 或 `recurring` |
| `billingPeriod` | string | 否 | 对于 recurring：`day`、`week`、`month`、`year` |
| `status` | string | 否 | `active` 或 `inactive` |

### 第三步：创建您的 Worker

#### 选项 A：使用全栈模板（推荐）

```bash
cp -r ~/.claude/skills/skillboss/templates/worker-ecommerce ./my-store
cd my-store
npm install
```

包含：
- 带产品列表、结账、成功页面的 React 前端
- 带所有必需 API 路由的 Hono 后端
- Tailwind CSS 样式
- 认证（Google OAuth + 邮件 OTP）

#### 选项 B：在现有项目中添加电商功能

在您的 Hono Worker 中添加以下 API 路由：

```typescript
import {
  createCheckoutSession,
  getProducts,
  getPurchaseDetail
} from "./lib/shopping-client";

// GET /api/products - 列出产品
app.get("/api/products", async (c) => {
  const products = await getProducts(c.env.PROJECT_ID);
  return c.json(products);
});

// POST /api/create-checkout-session - 开始结账
app.post("/api/create-checkout-session", async (c) => {
  const user = c.get("user");
  if (!user) return c.json({ error: "需要登录" }, 401);

  const { products, successRouter, cancelRouter } = await c.req.json();
  const origin = new URL(c.req.url).origin;

  const result = await createCheckoutSession(
    c.env.PROJECT_ID,
    user.email,
    {
      products,
      successUrl: `${origin}${successRouter}`,
      cancelUrl: `${origin}${cancelRouter}`,
    }
  );

  return c.json(result);
});

// GET /api/products/purchase-detail - 验证购买
app.get("/api/products/purchase-detail", async (c) => {
  const sessionId = c.req.query("sessionId");
  const result = await getPurchaseDetail(c.env.PROJECT_ID, sessionId);
  return c.json(result);
});
```

### 第四步：配置 wrangler.toml

```toml
name = "my-store"
main = "src/index.ts"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]

[assets]
directory = "./dist"
not_found_handling = "single-page-application"

[vars]
PROJECT_ID = "my-store"
USER_EMAIL = "admin@example.com"
```

### 第五步：部署

```bash
npm run build
node ~/.claude/skills/skillboss/scripts/serve-build.js publish-worker .
```

## API 参考

| 端点 | 方法 | 认证 | 描述 |
|------|------|------|------|
| `/api/products` | GET | 否 | 列出所有产品 |
| `/api/create-checkout-session` | POST | 是 | 创建 Stripe 结账 |
| `/api/products/purchase-detail` | GET | 否 | 通过会话 ID 获取购买信息 |
| `/api/purchased-products` | GET | 是 | 用户购买历史 |
| `/api/products/:id/check-access` | GET | 是 | 检查产品访问权限 |

## 结账流程

```
用户点击"购买"
    │
    ▼
POST /api/create-checkout-session
    │
    ▼
返回 checkoutUrl → 重定向到 Stripe Checkout
    │
    ▼
用户在 Stripe 上完成支付
    │
    ▼
Stripe 重定向到 /checkout/success?sessionId=xxx
    │
    ▼
前端调用 /api/products/purchase-detail?sessionId=xxx
    │
    ▼
显示购买确认
```

## 故障排除

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 产品列表为空 | 未创建产品 | 使用 `product-manager.js create` |
| Stripe 未配置 | 缺少 Stripe Connect | 运行 `stripe-connect.js` |
| 结账失败 | PROJECT_ID 无效 | 检查 wrangler.toml 是否与您的项目匹配 |
| API 密钥无效 | 环境错误 | 检查 config.json 中的 apiKey |
| 访问被拒绝 | 未完成购买 | 用户需要完成购买流程 |

## 安全说明

1. **Stripe 密钥永远不会出现在您的 Worker 代码中** - 购物服务处理所有 Stripe API 调用
2. **产品信息在服务端** - 用户无法修改价格或产品数据
3. **会话验证** - 通过 Stripe 会话 ID 验证购买
4. **管理员绕过** - 谨慎使用 `USER_EMAIL`，仅用于测试/管理员访问
