# 用户登录流程分析

## 项目技术栈

- **前端**：Vue 3 + Vue Router + Pinia + Axios
- **后端**：Express.js + better-sqlite3 + JWT + bcryptjs
- **桌面端**：Electron（可选，通过 IPC 通信替代 HTTP API）
- **数据库**：SQLite（users.db）

---

## 完整登录流程图

```mermaid
flowchart TD
    A[用户点击登录按钮] --> B[前端表单验证]
    B --> C{用户名是否为空?}
    C -- 是 --> D[显示错误: 请输入用户名]
    C -- 否 --> E{密码是否为空?}
    E -- 是 --> F[显示错误: 请输入密码]
    E -- 否 --> G{运行环境判断}

    G --> H{window.electronAPI 是否存在?}
    H -- 是,Electron环境 --> I[通过 IPC 调用 electronAPI.login]
    H -- 否,Web环境 --> J[通过 Axios 发送 POST /api/auth/login]

    I --> K[Electron 主进程 handlers.cjs 处理]
    K --> K1[SQLite 查询用户 by username]
    K1 --> K2{用户是否存在?}
    K2 -- 否 --> K3[返回: 用户名或密码错误]
    K2 -- 是 --> K4{用户状态是否为 inactive?}
    K4 -- 是 --> K5[返回: 账户已被禁用]
    K4 -- 否 --> K6[bcrypt.compareSync 验证密码]
    K6 --> K7{密码是否匹配?}
    K7 -- 否 --> K8[返回: 用户名或密码错误]
    K7 -- 是 --> K9[查询用户角色]
    K9 --> K10[记录操作日志到 operation_logs 表]
    K10 --> K11[返回 token: electron-local-token + 用户信息]

    J --> L[Express 后端 auth.js 处理]
    L --> L1[SQLite 查询用户 by username]
    L1 --> L2{用户是否存在?}
    L2 -- 否 --> L3[返回 401: 用户名或密码错误]
    L2 -- 是 --> L4[bcrypt.compareSync 验证密码]
    L4 --> L5{密码是否匹配?}
    L5 -- 否 --> L6[返回 401: 用户名或密码错误]
    L5 -- 是 --> L7[查询用户角色]
    L7 --> L8[jwt.sign 生成 JWT Token]
    L8 --> L9[返回 token + 用户信息]

    K3 --> ERR[前端捕获错误, Toast 提示]
    K5 --> ERR
    K8 --> ERR
    L3 --> ERR
    L6 --> ERR

    K11 --> M[前端接收登录成功响应]
    L9 --> N[响应拦截器提取 response.data]
    N --> M

    M --> O[userStore.setToken 保存 Token]
    O --> P[userStore.setUserInfo 保存用户信息]
    P --> Q[Toast 提示: 登录成功!]
    Q --> R[延迟 500ms]
    R --> S[router.push 跳转到 / 路径]

    S --> T[Vue Router beforeEach 导航守卫]
    T --> U{目标路由 requiresAuth?}
    U -- 否 --> V[直接放行]
    U -- 是 --> W{userStore.token 是否存在?}
    W -- 否 --> X[重定向到 /login]
    W -- 是 --> Y[放行, 进入 Layout 组件]

    Y --> Z[🎉 成功进入系统]
```

---

## 各阶段详细说明

### 1. 前端表单验证（Login.vue:83-95）

| 验证项 | 规则 | 错误提示 |
|--------|------|----------|
| 用户名 | 非空 | 请输入用户名 |
| 密码 | 非空 | 请输入密码 |

> **注意**：登录表单验证较简单，仅检查非空；注册表单（Register.vue）则有更严格的验证（用户名≥3字符、邮箱格式、手机号格式、密码≥6字符、确认密码一致性）。

### 2. 运行环境判断（api/index.js:46-48）

前端通过检测 `window.electronAPI` 是否存在来判断运行环境：

- **Electron 桌面端**：通过 `ipcRenderer.invoke('auth:login', data)` 调用主进程
- **Web 端**：通过 Axios 发送 `POST /api/auth/login`

### 3. 后端验证逻辑

#### 3a. Electron 主进程验证（handlers.cjs:12-47）

```
1. 根据 username 查询 SQLite users 表
2. 验证用户是否存在 → 不存在返回错误
3. 验证用户状态 → inactive 返回"账户已被禁用"
4. bcrypt.compareSync 对比密码哈希 → 不匹配返回错误
5. 查询用户角色（users → user_roles → roles 联表）
6. 写入操作日志到 operation_logs 表
7. 返回固定 token: "electron-local-token" + 用户信息
```

#### 3b. Express 后端验证（routes/auth.js:30-56）

```
1. 根据 username 查询 SQLite users 表
2. 验证用户是否存在 → 不存在返回 401
3. bcrypt.compareSync 对比密码哈希 → 不匹配返回 401
4. 查询用户角色（users → user_roles → roles 联表）
5. jwt.sign 生成 JWT Token（包含 id, username, roles，有效期 24h）
6. 返回 JWT Token + 用户信息
```

> **关键差异**：Electron 端额外检查了用户 `status` 字段（禁用账户无法登录），而 Web 后端未做此检查。Electron 端使用固定 token，Web 端使用 JWT。

### 4. 用户信息存储方式

#### 前端存储（stores/user.js）

| 数据 | 存储位置 | Key | 格式 |
|------|----------|-----|------|
| Token | localStorage | `token` | 字符串 |
| 用户信息 | localStorage | `userInfo` | JSON 序列化对象 |

用户信息包含字段：
```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "roles": ["管理员"]
}
```

> Electron 环境下额外包含 `nickname` 字段，token 固定为 `"electron-local-token"`；Web 环境下 token 为 JWT 字符串。

#### 后端存储（SQLite 数据库）

| 表名 | 作用 | 关键字段 |
|------|------|----------|
| `users` | 用户基本信息 | id, username, email, password_hash, status, nickname, phone, gender |
| `roles` | 角色定义 | id, name, description |
| `user_roles` | 用户-角色关联 | user_id, role_id |
| `operation_logs` | 操作日志 | user_id, action, details, ip_address |

密码以 bcrypt 哈希存储（saltRounds=10），数据库中不保存明文密码。

### 5. 后续请求鉴权（api/index.js:12-23）

登录成功后，所有 API 请求通过 **Axios 请求拦截器** 自动注入 Token：

```
Authorization: Bearer <token>
```

响应拦截器（api/index.js:26-42）监测 401 状态码，自动执行 `userStore.logout()` 清除本地存储并跳转回登录页。

### 6. 路由守卫（router/index.js:47-57）

每次路由跳转前执行：

| 条件 | 处理 |
|------|------|
| 目标路由 `requiresAuth: true` 且无 token | 重定向到 `/login` |
| 目标路由为 `/login` 且已有 token | 重定向到 `/`（首页） |
| 其他情况 | 正常放行 |

---

## 登录流程验证总结

```mermaid
flowchart LR
    A[验证点1\n前端非空验证] --> B[验证点2\n用户存在性验证]
    B --> C[验证点3\n账户状态验证\n仅Electron端]
    C --> D[验证点4\n密码匹配验证\nbcrypt]
    D --> E[验证点5\n路由守卫验证\ntoken存在性]
```

| 序号 | 验证点 | 执行位置 | 验证内容 | 失败结果 |
|------|--------|----------|----------|----------|
| 1 | 前端非空验证 | Login.vue | 用户名、密码不能为空 | 显示红色错误提示 |
| 2 | 用户存在性验证 | 后端/主进程 | 数据库中是否存在该 username | 返回"用户名或密码错误" |
| 3 | 账户状态验证 | Electron 主进程 | status 是否为 inactive | 返回"账户已被禁用" |
| 4 | 密码匹配验证 | 后端/主进程 | bcrypt.compareSync 哈希比对 | 返回"用户名或密码错误" |
| 5 | 路由守卫验证 | Vue Router | token 是否存在于 Pinia Store | 重定向到 /login |
