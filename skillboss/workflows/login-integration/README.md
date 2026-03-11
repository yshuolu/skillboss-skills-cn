# 登录集成

使用 HeyBoss users-service 将用户认证集成到部署在 Cloudflare Workers 上的 React 应用中。

## 前提条件

- 带有 Cloudflare Worker 后端的 React 应用
- 通过 `publish-worker` 部署的项目

## 工作流概述

登录集成需要**两个部分**：
1. **后端（Worker）**：使用 `@hey-boss/users-service/backend` 的认证 API 路由
2. **前端（React）**：使用 `@hey-boss/users-service/react` 的登录 UI

---

## 第一部分：后端设置（Worker）

### 步骤 1.1：安装依赖

在您的 `package.json` 中添加：

```bash
npm install hono @hey-boss/users-service
```

### 步骤 1.2：设置带认证路由的 Worker

从 `./worker-template.ts` 复制模板到您的 `src/index.ts`，或在现有 Worker 中添加以下认证路由：

**必需的认证路由**（不要修改）：
- `GET /api/oauth/google/redirect_url` - 获取 Google OAuth URL
- `POST /api/sessions` - 用 OAuth 代码换取会话
- `GET /api/users/me` - 获取当前用户
- `GET /api/logout` - 清除会话
- `POST /api/send-otp` - 发送邮件验证码
- `POST /api/verify-otp` - 验证代码并创建会话

完整实现请参阅 `./worker-template.ts`。

### 步骤 1.3：配置 wrangler.toml

创建基础 `wrangler.toml`（暂不含 `PROJECT_ID`）：

```toml
name = "my-app"
main = "src/index.ts"
compatibility_date = "2024-01-01"
```

**注意**：`PROJECT_ID` 在首次部署时自动生成。运行 `publish-worker` 后，脚本会创建包含分配的 `projectId` 的 `.skillboss` 文件。然后您可以将其添加到 `wrangler.toml`：

```toml
[vars]
PROJECT_ID = "skillboss-worker-xxxxxxxx"  # 首次部署后从 .skillboss 获取
```

`wrangler.toml` 中的 `PROJECT_ID` 是可选的 - 如果未指定，部署脚本将使用 `.skillboss` 中的值。但将其添加到 `wrangler.toml` 可以使配置更明确且可版本控制。

---

## 第二部分：前端设置（React）

### 步骤 2.1：创建 AuthProtect 组件

创建 `src/react-app/components/AuthProtect.tsx`：

```tsx
import { useAuth } from '@hey-boss/users-service/react';
import { Navigate } from 'react-router-dom';
import { ReactNode } from 'react';

interface AuthProtectProps {
  children: ReactNode;
}

export function AuthProtect({ children }: AuthProtectProps) {
  const { user, isPending } = useAuth();

  if (isPending) {
    return (
      <div className="auth-loading">
        <div className="spinner"></div>
        <p>加载中...</p>
      </div>
    );
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <>{children}</>;
}
```

### 步骤 2.2：创建 OAuth 回调页面（Google 登录必须）

**重要**：Google OAuth 使用弹窗流程。您需要一个在弹窗内运行的专用回调页面来处理 OAuth 响应。

创建 `src/react-app/pages/AuthCallbackPage.tsx`：

```tsx
import { useEffect, useState } from 'react';

/**
 * 弹窗流程的 OAuth 回调处理器
 *
 * 此页面在 Google 重定向后在弹窗窗口内运行。
 * 它将授权码换取会话，然后关闭弹窗并通知父窗口。
 */
export function AuthCallbackPage() {
  const [status, setStatus] = useState<'processing' | 'success' | 'error'>('processing');
  const [error, setError] = useState('');

  useEffect(() => {
    const handleCallback = async () => {
      try {
        const urlParams = new URLSearchParams(window.location.search);
        const code = urlParams.get('code');
        const errorParam = urlParams.get('error');

        if (errorParam) throw new Error(errorParam);
        if (!code) throw new Error('未收到授权码');

        const response = await fetch('/api/sessions', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ code }),
          credentials: 'include',
        });

        if (!response.ok) {
          const data = await response.json();
          throw new Error(data.error || '创建会话失败');
        }

        setStatus('success');

        if (window.opener) {
          window.opener.postMessage({ type: 'oauth-success' }, window.location.origin);
          window.close();
        } else {
          window.location.href = '/';
        }
      } catch (err) {
        setStatus('error');
        setError(err instanceof Error ? err.message : '登录失败');

        if (window.opener) {
          window.opener.postMessage(
            { type: 'oauth-error', error: err instanceof Error ? err.message : '登录失败' },
            window.location.origin
          );
          setTimeout(() => window.close(), 2000);
        }
      }
    };

    handleCallback();
  }, []);

  return (
    <div style={{
      display: 'flex', flexDirection: 'column', alignItems: 'center',
      justifyContent: 'center', minHeight: '100vh', padding: '20px', textAlign: 'center',
    }}>
      {status === 'processing' && (
        <><div className="spinner" /><p style={{ marginTop: '16px', color: '#666' }}>正在完成登录...</p></>
      )}
      {status === 'success' && (
        <><p style={{ color: '#27ae60', fontSize: '18px' }}>登录成功！</p><p style={{ color: '#666' }}>窗口即将关闭...</p></>
      )}
      {status === 'error' && (
        <><p style={{ color: '#e74c3c', fontSize: '18px' }}>登录失败</p><p style={{ color: '#666' }}>{error}</p></>
      )}
    </div>
  );
}
```

### 步骤 2.3：创建登录页面

创建 `src/react-app/pages/LoginPage.tsx`（支持 Google OAuth 和邮件 OTP）。

### 步骤 2.4：配置路由

更新 `src/react-app/App.tsx`：

```tsx
import { AuthProvider } from '@hey-boss/users-service/react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { LoginPage } from './pages/LoginPage';
import { AuthCallbackPage } from './pages/AuthCallbackPage';
import { AuthProtect } from './components/AuthProtect';
import { HomePage } from './pages/HomePage';

export function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Routes>
          {/* 公开路由 */}
          <Route path="/login" element={<LoginPage />} />

          {/* OAuth 回调 - 必须使用 AuthCallbackPage */}
          <Route path="/auth/callback" element={<AuthCallbackPage />} />

          {/* 受保护路由 */}
          <Route
            path="/"
            element={
              <AuthProtect>
                <HomePage />
              </AuthProtect>
            }
          />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}
```

---

## 第三部分：构建与部署

```bash
# 构建 React 应用
npm run build

# 一起部署 Worker + React 应用
node ./scripts/serve-build.js publish-worker . --name my-app
```

---

## 关键要求

### 导入路径（必须严格遵循）
```ts
// 后端（Worker）
import { ... } from '@hey-boss/users-service/backend';

// 前端（React）
import { useAuth, AuthProvider } from '@hey-boss/users-service/react';
```

### useAuth() Hook 返回值
| 属性/方法 | 用途 |
|---------|------|
| `user` | 当前用户对象（未登录时为 null） |
| `isPending` | 认证状态加载时为 true |
| `refetch()` | 刷新认证状态（OAuth 成功后调用） |
| `sendOTP(email)` | 发送验证码到邮箱 |
| `verifyOTP(email, otp)` | 验证邮件验证码 |
| `logout()` | 退出登录 |

### OAuth URL 参数
调用 `/api/oauth/google/redirect_url` 时，只传**来源域名**（不是完整回调路径）：

```ts
// 正确 - 后端自动追加 /auth/callback
`/api/oauth/google/redirect_url?originUrl=${encodeURIComponent(window.location.origin)}`

// 错误 - 导致 /auth/callback/auth/callback
`/api/oauth/google/redirect_url?originUrl=${encodeURIComponent(window.location.origin + '/auth/callback')}`
```

---

## 错误处理

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| 弹窗被阻止 | 浏览器设置 | 告知用户允许弹窗 |
| URL 中出现双重 `/auth/callback` | 向 OAuth 传递了完整回调路径 | 只传 `window.location.origin` |
| 弹窗不关闭 | 缺少 `AuthCallbackPage` | 创建回调页面组件 |
| 登录成功但页面不更新 | 缺少 `postMessage` 监听器 | 在 LoginPage 中添加消息事件监听 |
| `sendOTP failed` | 邮箱无效 | 检查邮箱格式，重试 |
| `verifyOTP failed` | 验证码错误或过期 | 请求新的 OTP |

---

## 技巧

- 始终**先设置后端认证路由**，再设置 React 前端
- 使用 `worker-template.ts` 作为新项目的起点
- `authMiddleware` 可以保护任何需要登录的 Worker 路由
- 部署前运行 `npm run build` 以更新 `dist/` 文件夹
- 开发期间检查浏览器控制台的认证错误
