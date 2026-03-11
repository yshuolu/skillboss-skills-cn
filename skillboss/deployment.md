# 部署

## 部署类型（二选一 -- 不可同时使用）

每个项目使用**恰好一种**部署类型，两者**互斥**：

| 类型 | 命令 | 适用场景 |
|------|------|---------|
| **静态** | `publish-static` | 纯前端（HTML/CSS/JS），没有任何服务器代码 |
| **Worker** | `publish-worker` | 有任何服务器端代码（Hono 路由、API 端点、D1 数据库等） |

**关键：永远不要对同一个项目同时运行 `publish-static` 和 `publish-worker`。**

- **全栈应用（React + Hono 后端）？** -> 仅使用 `publish-worker`。它通过 Cloudflare 的资源绑定自动提供已构建的前端（`dist/` 或 `build/`）。
- **纯静态网站（无 `index.ts`，无 API）？** -> 仅使用 `publish-static`。

常见错误：带有 `index.ts` 使用 Hono 的 Vite 项目是一个 Worker 部署 -- 不是静态网站加 Worker。Worker 同时服务您的 API 路由和 React 应用的静态文件。

## 全栈部署（React + Worker）

对于带有 Worker 后端的 React 应用（例如 Vite + Hono），仅使用 `publish-worker` -- 这是一次同时服务 API 和前端的部署。

> **警告：一次部署，不是两次。** 永远不要对全栈应用运行 `publish-static`。`publish-worker` 命令已通过 Cloudflare 的资源绑定提供静态文件（`dist/` 或 `build/`）。

```bash
# 先构建 React 应用
npm run build

# 一起部署 Worker + React 应用
node ./scripts/serve-build.js publish-worker . --name my-fullstack-app
```

**自动检测文件夹：**
- `dist/` - Vite、Create React App 或自定义构建
- `build/` - Create React App 默认

静态资源通过 Cloudflare 的资源绑定提供，因此您的 Worker 可以同时服务：
- API 路由（例如 `/api/*`、`/todos`）
- React 应用（其他所有路由，SPA 回退到 `index.html`）

## 电商与 Worker 部署

对于需要后端功能的项目（电商、API、数据库），使用 Worker 部署。

### 支付架构

SkillBoss 使用**集中式购物服务**进行支付处理：

```
您的 Worker  -->  shopping.heybossai.com  -->  Stripe
    |                    |
    |                    \--- 处理 webhook、订阅、退款
    v
HeyBoss 仪表盘（产品管理）
```

**为什么使用这种模式？**
- Stripe 密钥永远不会离开 HeyBoss 基础设施
- Worker 代码中不需要 Stripe SDK
- 通过仪表盘管理产品，而非代码
- 自动处理支付事件的 webhook

**您的 Worker 只需要 `PROJECT_ID`** -- 无需 `STRIPE_SECRET_KEY`。

### 1. 连接 Stripe（一次性设置）

```bash
node ./scripts/stripe-connect.js
```

这将打开浏览器完成 Stripe Express 账号引导。接受支付前必须完成此步骤。

### 2. 创建产品

产品存储在 HeyBoss 购物服务数据库中（不是 Stripe，不是本地 D1）：
- **通过仪表盘：** 使用 HeyBoss 仪表盘 UI 创建产品
- **通过 API：** 调用购物服务的 `/admin-products`

产品包含：名称、价格（分为单位）、货币、计费类型（one_time/recurring）等。
完整 API 文档请参阅 `workflows/ecommerce/README.md`。

### 3. 创建您的 Worker

使用电商模板：
```bash
cp -r ./templates/worker-ecommerce ./my-store
```

或在您现有的 Worker 中添加购物服务端点。详情请参阅 `workflows/ecommerce/README.md`。

### 4. 部署 Worker

```bash
node ./scripts/serve-build.js publish-worker ./worker
```

返回 `*.heyboss.live` URL，D1 数据库和 PROJECT_ID 自动配置。

> $ **月度费用：** D1 数据库存储费用为 100 额度/GB/月（$5/GB/月），最低 0.1 GB。

> $ **月度费用：** 自定义域名费用为 200 额度/月（$10/月），每个绑定到项目的域名。

### Worker 配置

在您的 Worker 文件夹中创建 `wrangler.toml`：
```toml
name = "my-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[[d1_databases]]
binding = "DB"
database_name = "my-db"

[vars]
API_VERSION = "1.0"
```

### 在代码中使用 Pilot API

在 TypeScript/JavaScript 应用中使用 Pilot，请参阅 `api-integration.md` 中的代码示例。Pilot 端点为 `POST ${API_BASE}/pilot`。
