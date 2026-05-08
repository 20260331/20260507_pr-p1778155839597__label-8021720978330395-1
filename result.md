# 用户登录完整流程分析

## 一、整体流程图

```mermaid
graph TD
    A[用户点击登录按钮] --> B[前端表单验证]
    B --> C{验证通过?}
    C -->|否| D[显示错误提示]
    C -->|是| E[调用登录API]
    
    E --> F{运行环境判断}
    F -->|Web模式| G[Axios POST /api/auth/login]
    F -->|Electron模式| H[Electron IPC 调用]
    
    G --> I[后端验证]
    H --> J[Electron本地验证]
    
    I --> K{验证通过?}
    J --> L{验证通过?}
    
    K -->|否| M[返回错误信息]
    K -->|是| N[生成JWT Token]
    
    L -->|否| M
    L -->|是| O[生成本地Token]
    
    N --> P[返回Token和用户信息]
    O --> P
    
    P --> Q{响应成功?}
    Q -->|否| R[前端显示错误提示]
    Q -->|是| S[存储Token到localStorage]
    
    S --> T[存储用户信息到localStorage]
    T --> U[更新Pinia Store状态]
    U --> V[路由跳转至首页]
    V --> W[进入系统首页]
```

---

## 二、详细验证流程

### 2.1 前端验证（第一层）

| 验证项 | 验证逻辑 | 失败处理 |
|--------|----------|----------|
| 用户名 | 检查是否为空 | 提示"请输入用户名" |
| 密码 | 检查是否为空 | 提示"请输入密码" |

---

### 2.2 后端/本地验证（第二层）

```mermaid
graph LR
    A[接收用户名密码] --> B[查询数据库用户记录]
    B --> C{用户存在?}
    C -->|否| D[返回"用户名或密码错误"]
    C -->|是| E[bcrypt验证密码]
    
    E --> F{密码匹配?}
    F -->|否| D
    F -->|是| G[查询用户角色]
    
    G --> H{Electron模式?}
    H -->|是| I[检查账户状态是否active]
    I --> J{状态正常?}
    J -->|否| K[返回"账户已被禁用"]
    J -->|是| L[记录登录日志]
    L --> M[验证通过]
    
    H -->|否| M
```

---

## 三、用户信息存储方式

### 3.1 存储架构图

```mermaid
graph TD
    subgraph 前端存储
        A[localStorage] --> A1[token]
        A --> A2[userInfo]
        B[Pinia Store] --> B1[token 响应式变量]
        B --> B2[userInfo 响应式变量]
        A1 --> B1
        A2 --> B2
    end
    
    subgraph 后端存储
        C[SQLite数据库] --> C1[users表]
        C1 --> C11[username]
        C1 --> C12[email]
        C1 --> C13[password_hash<br/>bcrypt加密]
        C1 --> C14[nickname]
        C1 --> C15[phone]
        C1 --> C16[gender]
        C1 --> C17[status<br/>active/inactive]
        
        C --> C2[roles表]
        C2 --> C21[id, name, description]
        
        C --> C3[user_roles表<br/>用户-角色关联]
        
        C --> C4[operation_logs表<br/>登录日志]
    end
```

### 3.2 各层存储详解

#### 前端浏览器存储

| 存储位置 | 存储内容 | 数据格式 | 用途 |
|----------|----------|----------|------|
| localStorage.token | JWT Token 或 本地Token | 字符串 | 后续请求的身份认证 |
| localStorage.userInfo | 用户基本信息 | JSON字符串 | 页面展示用户信息 |

#### 前端状态管理（Pinia）

| Store变量 | 初始值来源 | 响应式用途 |
|-----------|------------|------------|
| token | localStorage.getItem('token') | 路由守卫判断、请求拦截器 |
| userInfo | JSON.parse(localStorage.getItem('userInfo')) | 用户头像、名称展示、权限判断 |

#### 数据库存储

**users表关键字段：**

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INTEGER | 主键自增 |
| username | TEXT | 唯一，登录用 |
| email | TEXT | 唯一 |
| password_hash | TEXT | bcrypt加密后密码 |
| status | TEXT | active/inactive，控制账户可用性 |
| created_at | DATETIME | 自动记录创建时间 |

---

## 四、Token生成与验证

### 4.1 Token生成流程

```mermaid
graph TD
    A[用户验证通过] --> B{运行模式}
    B -->|Web模式| C[JWT.sign]
    C --> C1[payload: {id, username, roles}]
    C --> C2[密钥: JWT_SECRET]
    C --> C3[有效期: 24小时]
    C1 & C2 & C3 --> D[生成JWT Token]
    
    B -->|Electron模式| E[固定字符串]
    E --> F["electron-local-token"]
    
    D --> G[返回给前端]
    F --> G
```

### 4.2 Token验证（请求拦截器）

```mermaid
graph LR
    A[发起API请求] --> B{Store中存在Token?}
    B -->|是| C[添加Header<br/>Authorization: Bearer {token}]
    B -->|否| D[请求继续<br/>无认证Header]
    
    E[收到响应] --> F{状态码401?}
    F -->|是| G[调用logout<br/>清除localStorage]
    G --> H[跳转/login页面]
    F -->|否| I[正常处理响应]
```

---

## 五、路由守卫与权限控制

```mermaid
graph TD
    A[页面导航触发] --> B[router.beforeEach]
    B --> C{目标页面requiresAuth?}
    C -->|否| D[直接放行]
    
    C -->|是| E{Store中有Token?}
    E -->|否| F[重定向到/login]
    E -->|是| D
    
    G[访问/login页面] --> H{已有Token?}
    H -->|是| I[重定向到首页]
    H -->|否| D
```

---

## 六、Electron vs Web 模式差异

| 对比项 | Web模式 | Electron模式 |
|--------|---------|--------------|
| 认证方式 | JWT Token（24小时有效） | 本地固定Token |
| 登录日志 | 无日志记录 | 写入operation_logs表 |
| 账户状态检查 | 不检查 | 检查status是否为active |
| 通信方式 | HTTP请求 /api/auth/login | Electron IPC 通信 |
| 后端服务器 | 需要Express后端 | 无需后端，本地处理 |

---

## 七、关键文件对应关系

| 功能模块 | 文件路径 |
|----------|----------|
| 登录页面UI | frontend/src/views/Login.vue |
| 用户状态管理 | frontend/src/stores/user.js |
| API封装与拦截器 | frontend/src/api/index.js |
| 路由与权限守卫 | frontend/src/router/index.js |
| 后端登录接口 | backend/routes/auth.js |
| Web数据库定义 | backend/database/db.js |
| Electron登录处理 | frontend/electron/handlers.cjs |
| Electron数据库定义 | frontend/electron/db.cjs |
