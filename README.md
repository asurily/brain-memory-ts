# Brain Memory TS

🧠 一个基于 TypeScript 的智能记忆管理系统，支持记忆存储、会话管理、向量搜索和 MCP 集成。

## 特性

- **记忆管理**: 创建、存储、检索和管理用户记忆
- **分层记忆**: 支持 CORE（核心）、ARCHIVED（归档）、RAW（原始）三层记忆结构
- **混合搜索**: 结合关键词搜索和向量搜索的智能检索
- **会话管理**: 完整的对话会话记录和快照功能
- **安全扫描**: 内置内容安全检测
- **MCP 集成**: 支持 Model Context Protocol，可与 Claude Desktop 等 AI 助手集成
- **CLI 工具**: 便捷的命令行界面
- **Web 界面**: 基于 React 的 Web UI
- **多种存储**: 支持内存存储和 SQLite 持久化存储

## 技术栈

- **TypeScript** - 类型安全的 JavaScript 超集
- **Node.js (ESM)** - 服务器运行时
- **Hono** - 轻量级 Web 框架
- **better-sqlite3** - 高性能 SQLite 数据库
- **Commander.js** - CLI 命令解析
- **Zod** - 数据验证
- **React** - Web UI 框架
- **@modelcontextprotocol/sdk** - MCP 协议支持
- **tsup** - 打包工具
- **tsx** - TypeScript 执行环境

## 安装

### 作为项目依赖

```bash
npm install brain-memory-ts
# 或
pnpm add brain-memory-ts
```

### 从源码安装

```bash
git clone https://github.com/your-username/brain-memory-ts.git
cd brain-memory-ts
npm install
# 或
pnpm install
```

## 快速开始

### 1. 基础使用

```typescript
import { BrainMemoryAgent, MemoryType } from 'brain-memory-ts'

// 创建 Agent
const agent = BrainMemoryAgent.builder()
  .withUserId('user-123')
  .withStorage({ type: 'sqlite', sqlite: { dbPath: './data/memory.db' } })
  .build()

await agent.initialize()

// 添加记忆
await agent.createMemory('我喜欢喝咖啡', MemoryType.MEMORY, 0.8)

// 搜索记忆
const results = await agent.searchMemories('咖啡')

await agent.shutdown()
```

更多示例请查看 [examples/basic-usage.ts](./examples/basic-usage.ts)。

### 2. 使用 CLI

```bash
# 初始化
brain-memory init

# 添加记忆
brain-memory memory add "今天学习了 TypeScript"

# 列出记忆
brain-memory memory list

# 搜索记忆
brain-memory memory search "TypeScript"
```

详细 CLI 使用指南请查看 [examples/cli-usage.md](./examples/cli-usage.md)。

### 3. MCP 集成

配置 Claude Desktop 以使用 Brain Memory：

```json
{
  "mcpServers": {
    "brain-memory": {
      "command": "node",
      "args": ["/path/to/brain-memory-ts/dist/mcp/index.js"]
    }
  }
}
```

详细的 MCP 集成指南请查看 [examples/mcp-integration.md](./examples/mcp-integration.md)。

## 核心组件

### BrainMemoryAgent

核心记忆管理类，提供所有记忆和会话操作功能。

### MemoryTierManager

管理记忆的层级转换（升级/降级/归档）。

### CuratedMemoryManager

负责记忆的创建、更新、删除和查询。

### ConversationManager

管理会话、消息和快照功能。

### HybridSearchStrategy

结合向量搜索和关键词搜索的混合搜索策略。

### SecurityScanner

内容安全扫描器，检测潜在的有害内容。

## API 文档

### BrainMemoryAgent

#### 创建 Agent

```typescript
const agent = BrainMemoryAgent.builder()
  .withUserId('user-id')
  .withStorage({ type: 'in-memory' })
  .withEmbedding({ type: 'simple' })
  .build()

await agent.initialize()
```

#### 记忆操作

```typescript
// 创建记忆
const result = await agent.createMemory(
  '记忆内容',
  MemoryType.MEMORY,
  0.8
)

// 获取记忆
const memory = await agent.getMemory('memory-id')

// 更新记忆
await agent.updateMemory('memory-id', {
  content: '新内容',
  importanceScore: 0.9
})

// 删除记忆
await agent.deleteMemory('memory-id')

// 列出记忆
const memories = await agent.listMemories({
  tier: MemoryTier.CORE,
  limit: 10
})
```

#### 会话操作

```typescript
// 创建会话
const session = await agent.createSession('source', '标题')

// 获取会话
const session = await agent.getSession('session-id')

// 列出会话
const sessions = await agent.listSessions()

// 关闭会话
await agent.closeSession('session-id')

// 添加消息
await agent.processUserMessage('session-id', '用户消息')
await agent.recordAssistantMessage('session-id', '助手回复')

// 获取消息
const messages = await agent.getMessages('session-id')
```

#### 搜索

```typescript
// 混合搜索
const results = await agent.searchMemories('查询', {
  searchType: 'hybrid',
  topK: 10,
  vectorWeight: 0.5,
  keywordWeight: 0.5
})
```

## 项目结构

```
brain-memory-ts/
├── src/
│   ├── cli/              # CLI 命令实现
│   │   └── commands/
│   ├── core/             # 核心功能
│   ├── mcp/              # MCP 服务器
│   ├── models/           # 数据模型
│   ├── server/           # HTTP 服务器
│   ├── storage/          # 存储层
│   ├── web/              # Web UI
│   └── index.ts          # 主入口
├── examples/             # 示例代码
├── dist/                 # 构建输出
├── package.json
├── tsconfig.json
└── tsup.config.ts
```

## 开发

### 安装依赖

```bash
npm install
# 或
pnpm install
```

### 开发模式

```bash
# 开发模式（监听文件变化）
npm run dev

# 开发服务器
npm run dev:server

# Web UI 开发
npm run dev:web
```

### 构建

```bash
# 构建库
npm run build

# 构建 Web UI
npm run build:web
```

### 运行示例

```bash
tsx examples/basic-usage.ts
```

## 配置

### 环境变量

复制 `.env.example` 为 `.env` 并配置：

```bash
BRAIN_MEMORY_DB_PATH=./data/brain-memory.db
BRAIN_MEMORY_PORT=3000
OPENAI_API_KEY=your-api-key  # 可选，用于 OpenAI 嵌入
```

### 配置文件

参考 `config.example.json` 创建自定义配置。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License
# brain-memory-ts
