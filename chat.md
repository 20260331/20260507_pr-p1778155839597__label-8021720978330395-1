# 分析登录流程与用户存储

> **Workspace:** d:\code\trae\gsb\20260507_pr\B-2288-代码理解-1\TestM_2

---

## User
分析当前项目，整理清楚用户从点击登录按钮到成功进入系统的完整过程，中间都做了哪些验证，用户信息怎么存储的。用流程图来说明，不要写代码，将结果存入 result.md 中。

## Assistant
分析完成，结果已写入 `result.md`。以下是核心发现的概要：

## 登录完整流程

用户点击登录按钮后，经历 **5 个验证点** 才能成功进入系统：

| 序号 | 验证点 | 位置 | 验证内容 |
|------|--------|------|----------|
| 1 | 前端非空验证 | `Login.vue:83-95` | 用户名、密码不能为空 |
| 2 | 用户存在性验证 | 后端/主进程 | 数据库中是否存在该 username |
| 3 | 账户状态验证 | Electron 主进程 `handlers.cjs:16` | status 是否为 inactive |
| 4 | 密码匹配验证 | 后端/主进程 | bcrypt.compareSync 哈希比对 |
| 5 | 路由守卫验证 | `router/index.js:47-57` | Pinia Store 中 token 是否存在 |

## 关键发现

- **双模式运行**：项目同时支持 Web 端（Express + JWT）和 Electron 桌面端（IPC 通信），通过 `window.electronAPI` 是否存在来判断走哪条路径
- **验证差异**：Electron 端额外检查了用户 `status` 字段（禁用账户无法登录），而 Web 后端 **未做此检查**，这是一个安全差异
- **Token 差异**：Web 端使用 JWT（有效期 24h，含 id/username/roles），Electron 端使用固定字符串 `"electron-local-token"`
- **用户信息存储**：前端通过 Pinia Store 将 token 和 userInfo 存入 `localStorage`；后端密码以 bcrypt 哈希存储在 SQLite 中，不保存明文
- **后续鉴权**：Axios 请求拦截器自动在 Header 中注入 `Authorization: Bearer <token>`，响应拦截器监测 401 自动登出

