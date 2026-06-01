# 🎮 KOB - King Of Bots 在线对战平台

> 基于 Spring Boot + Spring Cloud + Vue + WebSocket 实现的在线实时竞技游戏平台

![Java](https://img.shields.io/badge/Java-8-orange)
![SpringBoot](https://img.shields.io/badge/SpringBoot-2.x-brightgreen)
![Vue](https://img.shields.io/badge/Vue-2.x-42b883)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Redis](https://img.shields.io/badge/Redis-red)
![WebSocket](https://img.shields.io/badge/WebSocket-Realtime-success)

------

## 📖 项目简介

KOB（King Of Bots）是一款支持 **真人实时对战** 与 **Bot 自动对战** 的在线竞技游戏平台。

用户可以：

- 注册登录系统
- 编写并管理自己的 Bot
- 参与实时匹配
- 与其他玩家进行在线竞技
- 查看排行榜
- 查询历史对局记录

系统采用 **前后端分离 + 微服务架构** 设计，通过 WebSocket 实现实时通信，通过 Bot 运行系统支持 AI 自动对战。

------

# ✨ 项目亮点

### 🚀 微服务架构设计

项目拆分为三个核心服务：

```text
Backend
├── 用户服务
├── 对战服务
├── 排行榜服务
└── WebSocket服务

MatchingSystem
└── 玩家匹配服务

BotRunningSystem
└── Bot执行服务
```

实现：

- 高内聚
- 低耦合
- 易扩展

------

### ⚡ WebSocket实时对战

采用 WebSocket 长连接实现：

- 玩家状态同步
- 实时移动广播
- 游戏结果推送
- 匹配状态更新

相比 HTTP 轮询：

- 延迟更低
- 服务器压力更小
- 用户体验更好

------

### 🤖 Bot自动对战系统

支持用户提交 Bot 代码：

```java
public Integer nextMove(String input) {
    return 0;
}
```

系统自动：

```text
获取Bot代码
    ↓
动态编译
    ↓
执行决策
    ↓
返回移动方向
```

实现 AI 自动竞技功能。

------

### 🔐 JWT + Spring Security认证

采用：

- Spring Security
- JWT Token

实现：

- 登录认证
- 权限校验
- 接口保护

保证系统安全性。

------

### 📊 ELO积分匹配机制

采用 ELO Rating 算法：

```text
分数越接近
优先匹配

等待时间越长
允许匹配范围越大
```

保证：

- 匹配公平性
- 游戏竞技性

------

# 🏗️ 系统架构

```text
                         ┌─────────────┐
                         │    Vue前端   │
                         └──────┬──────┘
                                │
                                ▼
                    ┌────────────────────┐
                    │     Backend服务     │
                    └──────┬──────┬──────┘
                           │      │
                WebSocket  │      │ HTTP
                           │      │
                           ▼      ▼

              ┌───────────────────────┐
              │   MatchingSystem      │
              └─────────┬─────────────┘
                        │
                        ▼

              ┌───────────────────────┐
              │ BotRunningSystem      │
              └───────────────────────┘

                        │
                        ▼

                 MySQL + Redis
```

------

# 🛠️ 技术栈

## 前端

| 技术       | 作用     |
| ---------- | -------- |
| Vue2       | 前端框架 |
| Vue Router | 路由管理 |
| Vuex       | 状态管理 |
| Bootstrap  | 页面样式 |
| WebSocket  | 实时通信 |
| Axios      | 网络请求 |

------

## 后端

| 技术            | 作用           |
| --------------- | -------------- |
| Spring Boot     | 基础框架       |
| Spring Security | 权限认证       |
| JWT             | Token认证      |
| MyBatis Plus    | ORM框架        |
| WebSocket       | 实时通信       |
| Redis           | 缓存与匹配队列 |
| MySQL           | 数据存储       |

------

# 📂 项目结构

```text
kob
│
├── acapp
│   ├── src
│   ├── router
│   ├── store
│   └── views
│
├── backendcloud
│
│   ├── backend
│   │   ├── controller
│   │   ├── service
│   │   ├── websocket
│   │   └── mapper
│
│   ├── matchingsystem
│   │   └── service
│
│   └── botrunningsystem
│       └── service
│
└── README.md
```

------

# 🎯 核心业务流程

## 1. 用户匹配流程

```text
玩家点击开始匹配
        │
        ▼
加入匹配池
        │
        ▼
MatchingSystem匹配
        │
        ▼
创建游戏房间
        │
        ▼
通知双方开始游戏
```

------

## 2. Bot执行流程

```text
获取Bot代码
       │
       ▼
动态编译
       │
       ▼
执行nextMove()
       │
       ▼
返回移动方向
       │
       ▼
同步游戏状态
```

------

## 3. 对战流程

```text
WebSocket建立连接
         │
         ▼
同步地图状态
         │
         ▼
玩家移动
         │
         ▼
Bot决策
         │
         ▼
碰撞检测
         │
         ▼
胜负判定
         │
         ▼
保存对局记录
```

------

# 🗄️ 数据库设计

## user

```sql
CREATE TABLE user(
    id BIGINT PRIMARY KEY,
    username VARCHAR(100),
    password VARCHAR(100),
    photo VARCHAR(500),
    rating INT
);
```

------

## bot

```sql
CREATE TABLE bot(
    id BIGINT PRIMARY KEY,
    user_id BIGINT,
    title VARCHAR(100),
    description VARCHAR(300),
    content TEXT
);
```

------

## record

```sql
CREATE TABLE record(
    id BIGINT PRIMARY KEY,
    a_id BIGINT,
    b_id BIGINT,
    a_steps TEXT,
    b_steps TEXT,
    loser VARCHAR(50)
);
```

------

# 💡 技术难点

## ① WebSocket实时通信

难点：

- 多用户实时同步
- 游戏状态广播
- 房间管理

解决方案：

- 使用 Spring WebSocket
- 每个用户维护 Session
- 服务端统一广播状态

------

## ② Bot安全执行

难点：

- 用户代码不可控
- 死循环风险

解决方案：

- 独立 BotRunningSystem
- 超时控制
- 隔离执行环境

------

## ③ 匹配算法设计

难点：

- 快速匹配
- 保证公平

解决方案：

```text
初始允许积分差：
50

每等待1秒：
增加50
```

动态扩大匹配范围。

------

# 🚀 快速启动

## 环境要求

```text
JDK 8+
Maven 3.6+
MySQL 8.0+
Redis 6+
Node.js 16+
```

------

## 克隆项目

```bash
git clone https://github.com/xxx/kob.git

cd kob
```

------

## 启动后端

### Backend

```bash
cd backendcloud/backend

mvn spring-boot:run
```

------

### MatchingSystem

```bash
cd backendcloud/matchingsystem

mvn spring-boot:run
```

------

### BotRunningSystem

```bash
cd backendcloud/botrunningsystem

mvn spring-boot:run
```

------

## 启动前端

```bash
cd acapp

npm install

npm run serve
```

访问：

```text
http://localhost:8080
```

------

# 📈 项目收获

通过本项目掌握：

✅ Spring Boot 项目开发

✅ Spring Security + JWT 认证

✅ WebSocket 实时通信

✅ 微服务架构设计

✅ Redis 缓存应用

✅ MyBatis Plus 持久层开发

✅ Vue 前后端分离开发

✅ 在线竞技游戏平台设计

------

# 👨‍💻 作者

**HYT**

硕士研究生 | Java后端开发

研究方向：

- Java后端开发
- Spring Cloud微服务
- 分布式系统
- 人工智能与量子计算

------

⭐ 如果这个项目对你有帮助，欢迎 Star！
