# 刘看山AI桌面助手

基于 Tauri 2.0 构建的知乎AI桌面助手，融合知乎内容生态、大模型对话、知识图谱3D可视化、趋势分析仪表盘和AI思维链可视化。

## 技术栈

- **桌面框架**: Tauri 2.0 (Rust后端 + React前端)
- **前端**: React 18 + TypeScript + Tailwind CSS
- **3D可视化**: Three.js + React Three Fiber
- **2D图表**: ECharts
- **思维链**: React Flow
- **数字人**: Lottie React
- **状态管理**: Zustand
- **路由**: Wouter
- **大模型API**: OpenAI / DeepSeek / 智谱AI / 通义千问 (OpenAI-compatible)
- **本地数据库**: SQLite (rusqlite)
- **网络请求**: reqwest

## 功能特性

### 知乎内容生态
- **实时热榜**: 知乎实时热榜聚合展示
- **站内搜索**: 知乎问题、回答、文章搜索
- **全网搜索**: 全网内容搜索
- **圈子浏览**: 查看圈子详情和帖子
- **评论互动**: 查看/创建/删除评论
- **点赞**: 内容点赞/取消点赞
- **故事**: 浏览和阅读知乎故事
- **发布想法**: 发布图文想法到指定圈子
- **关注流**: 查看关注用户的动态（OAuth）
- **粉丝/关注**: 查看粉丝和关注列表（OAuth）

### AI 能力
- **AI对话**: SSE流式响应，支持多轮对话
- **Harness Engine**: 意图识别 + 工具调用，自动判断用户需求并调用知乎API
- **创作简报**: 基于话题生成竞品分析、切入角度、标题建议
- **趋势分析**: 热榜话题趋势洞察

### 可视化
- **3D知识图谱**: 用户能力图谱三维可视化
- **趋势仪表盘**: ECharts数据可视化
- **思维链流程图**: React Flow展示AI推理过程
- **数字人**: Lottie动画交互角色

## 开发环境

### 前置依赖

```bash
# Rust (1.75+)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Node.js 20+
# https://nodejs.org/ 下载安装

# Tauri CLI
cargo install tauri-cli
```

### 知乎 API 配置

本应用使用两套知乎凭证体系：

#### 1. 开放API（已内置）
用于热榜、搜索、发布、评论、点赞、圈子、故事等功能。

> 开放API凭证已硬编码在应用中，无需手动配置。

#### 2. OAuth 2.0（需自行配置）
用于用户信息、粉丝列表、关注列表、关注流等用户相关功能。

在应用**设置页面**填写以下信息：
- OAuth App ID
- OAuth App Key
- OAuth Redirect URI（默认 `http://localhost:1420/callback`）

或设置环境变量：

```bash
export ZHIHU_OAUTH_APP_ID="your_oauth_app_id"
export ZHIHU_OAUTH_APP_KEY="your_oauth_app_key"
export ZHIHU_OAUTH_REDIRECT_URI="http://localhost:1420/callback"
```

### 大模型 API 配置

在应用设置页面配置大模型 API，或设置环境变量：

```bash
# 通用配置
export LLM_API_KEY="your-api-key"
export LLM_API_BASE="https://api.openai.com/v1"
export LLM_MODEL="gpt-4o"
export LLM_PROVIDER="openai"  # openai | deepseek | zhipu | qwen
```

支持的提供商：
| 提供商 | API Base | 模型示例 |
|--------|----------|----------|
| OpenAI | `https://api.openai.com/v1` | gpt-4o, gpt-4o-mini |
| DeepSeek | `https://api.deepseek.com/v1` | deepseek-chat, deepseek-reasoner |
| 智谱AI | `https://open.bigmodel.cn/api/paas/v4` | glm-4, glm-4-plus |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | qwen-turbo, qwen-plus |

### 启动开发

```bash
# 安装前端依赖
npm install

# 启动 Tauri 开发服务器（同时启动前端 Vite + 后端 Rust）
cargo tauri dev
```

### 构建发布版

```bash
# 构建当前平台安装包
cargo tauri build

# 输出目录
src-tauri/target/release/bundle/
```

## 项目结构

```
liu-kan-shan-desktop/
├── src/                          # 前端 (React + TypeScript)
│   ├── components/               # UI组件
│   │   ├── sidebar/              # 侧边栏面板（热榜、搜索）
│   │   ├── graph/                # 知识图谱3D可视化
│   │   ├── trend/                # 趋势分析仪表盘
│   │   ├── chain/                # 思维链流程图
│   │   ├── chat/                 # 聊天相关组件
│   │   └── ui/                   # 基础UI组件
│   ├── pages/                    # 页面
│   │   ├── HomePage.tsx          # 主页
│   │   ├── ChatPage.tsx          # AI对话页
│   │   ├── SettingsPage.tsx      # 设置页
│   │   └── OAuthCallback.tsx     # OAuth回调页
│   ├── stores/                   # 状态管理 (Zustand)
│   ├── hooks/                    # 自定义Hooks
│   ├── lib/                      # 工具库
│   └── types/                    # 类型定义
├── src-tauri/                    # Rust后端
│   ├── src/
│   │   ├── main.rs               # 程序入口
│   │   ├── lib.rs                # 库入口
│   │   ├── commands/             # Tauri IPC命令
│   │   │   ├── zhihu_cmds.rs     # 知乎API命令
│   │   │   ├── auth.rs           # 认证相关命令
│   │   │   ├── system.rs         # 系统设置命令
│   │   │   ├── graph.rs          # 知识图谱命令
│   │   │   └── trend.rs          # 趋势分析命令
│   │   ├── zhihu/                # 知乎API模块
│   │   │   ├── client.rs         # 统一API客户端
│   │   │   ├── models.rs         # 数据模型
│   │   │   ├── error.rs          # 错误处理
│   │   │   ├── sign.rs           # 签名工具（已弃用）
│   │   │   └── api/              # 遗留API封装
│   │   ├── harness/              # Harness Engine
│   │   │   └── engine.rs         # 意图识别与工具调用引擎
│   │   ├── llm/                  # LLM模块
│   │   │   ├── remote.rs         # 远程API调用
│   │   │   ├── function_calling.rs # 函数调用解析
│   │   │   └── streaming.rs      # SSE流处理
│   │   ├── db/                   # 本地数据库
│   │   │   ├── mod.rs            # 数据库连接管理
│   │   │   └── sqlite.rs         # SQLite操作
│   │   ├── knowledge_graph/      # 知识图谱
│   │   ├── trend/                # 趋势预测
│   │   ├── mem0/                 # Mem0长期记忆
│   │   ├── mcp/                  # MCP客户端
│   │   └── utils/                # 工具模块
│   │       └── crypto.rs         # JWT加密
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── .env                      # 环境变量（示例）
├── docs/                         # 文档
└── logo/                         # 应用图标
```

## 核心架构

### Harness Engine

事件驱动的AI调度引擎，核心流程：

1. **意图识别**: 分析用户输入，判断意图类型（聊天、搜索热榜、分析趋势、生成简报等）
2. **工具调用**: 根据意图自动调用知乎API获取实时数据
3. **上下文构建**: 将API结果注入prompt上下文
4. **LLM生成**: 调用大模型生成回复
5. **SSE流式返回**: 通过流式响应返回给用户

### 双凭证体系

| 功能 | 认证方式 | 凭证位置 |
|------|----------|----------|
| 热榜、搜索、发布、评论、点赞、圈子、故事 | 开放API Bearer Token | 内置硬编码 |
| 用户信息、粉丝、关注、关注流 | OAuth 2.0 | 用户自行配置 |

## 开发注意事项

1. **所有LLM调用均走远程API**，不依赖本地模型
2. **开放API凭证已内置**，设置页面仅需配置OAuth凭证
3. **SQLite数据库**自动初始化，无需手动建表
4. **JWT Token**用于前端用户会话管理，存储于内存
5. **OAuth Token**持久化存储于SQLite，支持多用户

## 许可证

MIT
