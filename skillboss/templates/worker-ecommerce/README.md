# 电商 Worker 模板

全栈电商模板，包含 React 前端和 Hono 后端，可在 Cloudflare Workers 上部署，通过 HeyBoss 购物服务集成 Stripe 结账。

## 快速开始

```bash
# 1. 将此模板复制到您的项目
cp -r ~/.claude/skills/skillboss/templates/worker-ecommerce ./my-store
cd my-store

# 2. 安装依赖
npm install

# 3. 配置您的项目
# 编辑 wrangler.toml，设置 PROJECT_ID 和 USER_EMAIL

# 4. 创建产品（见下方"管理产品"）

# 5. 构建并部署
npm run build
node ~/.claude/skills/skillboss/scripts/serve-build.js publish-worker .
```

## 前提条件

部署前需要：

1. **Stripe Connect 账号** - 运行一次：
   ```bash
   node ~/.claude/skills/skillboss/scripts/stripe-connect.js
   ```

2. **产品** - 创建至少一个产品（见下方）

## 架构

此模板**不需要** `STRIPE_SECRET_KEY`。所有支付操作都委托给 HeyBoss 购物服务。

| 方面 | 值 |
|------|-----|
| Stripe API | 通过购物服务（非直接） |
| 所需密钥 | 无（仅需 PROJECT_ID） |
| 产品 | 购物服务数据库 |
| Webhooks | 购物服务处理 |

## 管理产品

使用 product-manager CLI：

```bash
# 列出产品
node ~/.claude/skills/skillboss/scripts/product-manager.js list --project-id your-project-id

# 创建产品
node ~/.claude/skills/skillboss/scripts/product-manager.js create \
  --project-id your-project-id \
  --name "高级套餐" \
  --description "访问所有高级功能" \
  --price 2999 \
  --currency usd

# 创建订阅
node ~/.claude/skills/skillboss/scripts/product-manager.js create \
  --project-id your-project-id \
  --name "月度订阅" \
  --price 999 \
  --billing-type recurring \
  --billing-period month

# 更新产品
node ~/.claude/skills/skillboss/scripts/product-manager.js update <product-id> \
  --project-id your-project-id \
  --price 3999

# 删除产品
node ~/.claude/skills/skillboss/scripts/product-manager.js delete <product-id> \
  --project-id your-project-id
```

## 配置

编辑 `wrangler.toml`：

```toml
[vars]
# 必需：您的项目 ID（首次部署时自动创建）
PROJECT_ID = "my-store"

# 必需：管理员邮箱 - 绕过购买检查，用于测试
USER_EMAIL = "admin@example.com"
```

## 本地开发

```bash
# 启动前端开发服务器（热重载）
npm run dev

# 在另一个终端，启动 Worker（API 端点）
npm run dev:worker
```

Vite 开发服务器将 `/api/*` 请求代理到 Worker。

## 项目结构

```
├── src/
│   ├── index.ts              # Hono 后端（API 路由）
│   └── react-app/
│       ├── main.tsx          # React 入口
│       ├── App.tsx           # 路由设置
│       ├── components/
│       │   ├── Layout.tsx    # 带导航的共享布局
│       │   ├── ProductCard.tsx
│       │   └── ProtectedContent.tsx
│       ├── pages/
│       │   ├── HomePage.tsx
│       │   ├── ProductsPage.tsx
│       │   ├── LoginPage.tsx          # Google OAuth + 邮件 OTP
│       │   ├── AuthCallbackPage.tsx   # OAuth 弹窗回调
│       │   ├── CheckoutSuccessPage.tsx
│       │   └── CheckoutCancelPage.tsx
│       └── hooks/
│           └── useAuth.tsx   # 重新导出 @hey-boss/users-service/react
├── lib/
│   └── shopping-client.ts    # 购物服务 API 客户端
├── wrangler.toml             # Cloudflare Worker 配置
└── package.json
```

## 认证

此模板使用 `@hey-boss/users-service` 进行认证：

- **Google OAuth** - 基于弹窗的流程，带 `/auth/callback` 处理器
- **邮件 OTP** - 发送验证码到邮箱

`useAuth` Hook 提供：
- `user` - 当前用户（未登录时为 null）
- `isPending` - 检查认证状态时为 true
- `logout()` - 退出登录
- `sendOTP(email)` - 发送邮件验证码
- `verifyOTP(email, code)` - 验证代码并登录
- `refetch()` - 刷新认证状态

## 自定义

### 添加受保护内容

使用 `ProtectedContent` 组件将内容限制在已购买用户：

```tsx
import ProtectedContent from "./components/ProtectedContent";

function PremiumPage() {
  return (
    <ProtectedContent productId="your-product-id">
      <div>此内容仅购买后可见！</div>
    </ProtectedContent>
  );
}
```

### 样式

此模板使用 Tailwind CSS。编辑 `tailwind.config.js` 自定义：

```js
export default {
  theme: {
    extend: {
      colors: {
        primary: '#your-color',
      },
    },
  },
}
```

## 部署

修改后：

```bash
# 构建前端
npm run build

# 部署到 Cloudflare Workers
node ~/.claude/skills/skillboss/scripts/serve-build.js publish-worker .
```

## 故障排除

**产品不加载？**
- 检查 wrangler.toml 中的 PROJECT_ID 是否与您的项目匹配
- 确保产品已创建且 `status: active`

**结账失败？**
- 验证 Stripe Connect 已设置：`node ~/.claude/skills/skillboss/scripts/stripe-connect.js --status`
- 检查是否已登录（结账需要认证）

**管理员访问不起作用？**
- 确保 USER_EMAIL 与您的登录邮箱完全匹配
- 修改 wrangler.toml 后重新部署
