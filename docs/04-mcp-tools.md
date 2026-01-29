# MCP 工具使用指南：扩展 LLM 编程能力

## 目录

- [一、引言](#一引言)
  - [1.1 什么是 MCP](#11-什么是-mcp)
  - [1.2 为什么需要 MCP 工具](#12-为什么需要-mcp-工具)
  - [1.3 MCP 生态系统](#13-mcp-生态系统)
- [二、web-reader 工具](#二web-reader-工具)
  - [2.1 工具概述](#21-工具概述)
  - [2.2 基本使用](#22-基本使用)
  - [2.3 实际应用场景](#23-实际应用场景)
  - [2.4 高级技巧](#24-高级技巧)
  - [2.5 最佳实践](#25-最佳实践)
- [三、web-search 工具](#三web-search-工具)
  - [3.1 工具概述](#31-工具概述)
  - [3.2 基本使用](#32-基本使用)
  - [3.3 实际应用场景](#33-实际应用场景)
  - [3.4 高级技巧](#34-高级技巧)
  - [3.5 最佳实践](#35-最佳实践)
- [四、组合使用 MCP 工具](#四组合使用-mcp-工具)
  - [4.1 研究工作流](#41-研究工作流)
  - [4.2 实际案例](#42-实际案例)
- [五、其他常用 MCP 工具](#五其他常用-mcp-工具)
  - [5.1 文件系统工具](#51-文件系统工具)
  - [5.2 Git 工具](#52-git-工具)
  - [5.3 数据库工具](#53-数据库工具)
  - [5.4 自定义工具](#54-自定义工具)
- [六、MCP 工具与 SpecDD](#六mcp-工具与-specdd)
  - [6.1 在 SpecDD 各阶段的应用](#61-在-specdd-各阶段的应用)
  - [6.2 案例研究：使用 MCP 工具的 SpecDD 工作流](#62-案例研究使用-mcp-工具的-specdd-工作流)
- [七、最佳实践和技巧](#七最佳实践和技巧)
  - [7.1 使用策略](#71-使用策略)
  - [7.2 常见模式](#72-常见模式)
  - [7.3 高级技巧](#73-高级技巧)
- [八、故障排除](#八故障排除)
  - [8.1 常见问题](#81-常见问题)
  - [8.2 性能优化](#82-性能优化)
- [九、工具生态](#九工具生态)
  - [9.1 官方工具](#91-官方工具)
  - [9.2 社区工具](#92-社区工具)
  - [9.3 创建自定义工具](#93-创建自定义工具)
- [十、总结](#十总结)
  - [10.1 核心要点](#101-核心要点)
  - [10.2 最佳实践总结](#102-最佳实践总结)
  - [10.3 下一步](#103-下一步)

---

## 一、引言

### 1.1 什么是 MCP

**MCP**（Model Context Protocol，模型上下文协议）是一种开放协议，用于标准化大语言模型（LLM）与外部工具和数据源的交互。通过 MCP，LLM 可以安全、高效地访问外部资源，大幅扩展其能力边界。

#### 核心特性

```yaml
MCP 特性:
  标准化接口:
    - 统一的工具调用协议
    - 一致的参数传递方式
    - 标准化的错误处理

  安全性:
    - 明确的权限控制
    - 可审计的操作日志
    - 隔离的执行环境

  可扩展性:
    - 支持自定义工具
    - 模块化架构
    - 社区生态支持
```

#### 在 LLM 编程中的价值

MCP 工具让 LLM 能够：

1. **访问实时信息**：突破训练数据的时效性限制
2. **执行实际操作**：读取文件、运行代码、调用 API
3. **获取上下文**：理解项目结构、读取文档
4. **验证结果**：运行测试、检查代码质量

### 1.2 为什么需要 MCP 工具

#### 知识获取

传统的 LLM 使用存在知识时效性问题：

```markdown
问题场景：
- LLM 训练数据截止于 2024 年初
- 无法了解最新的库版本和 API 变更
- 无法获取实时的技术趋势

MCP 解决方案：
✅ 使用 web-search 搜索最新文档
✅ 使用 web-reader 读取官方文档
✅ 获取实时、准确的信息
```

#### 代码执行和验证

```markdown
问题场景：
- LLM 生成的代码可能包含语法错误
- 无法验证代码是否实际可运行
- 缺乏对项目上下文的深度理解

MCP 解决方案：
✅ 读取项目文件和代码结构
✅ 运行测试并获取结果
✅ 基于实际反馈进行迭代改进
```

#### 文件操作和项目理解

```markdown
问题场景：
- LLM 无法"看到"项目的完整结构
- 难以理解复杂的代码关系
- 无法追踪代码的变更历史

MCP 解决方案：
✅ 读取项目文件和目录结构
✅ 分析代码依赖关系
✅ 查看 Git 历史和变更记录
```

### 1.3 MCP 生态系统

#### 核心工具

以下是 LLM 编程中最常用的 MCP 工具：

| 工具名称 | 主要功能 | 典型用途 |
|---------|---------|---------|
| **web-reader** | 读取和解析网页内容 | 研究文档、学习新技术、获取 API 参考 |
| **web-search** | 搜索最新信息 | 发现最佳实践、查找解决方案、研究趋势 |
| **filesystem** | 文件系统操作 | 读写项目文件、分析代码结构 |
| **git** | Git 版本控制 | 查看历史、创建分支、提交代码 |
| **database** | 数据库操作 | 查询数据、验证 SQL、分析模式 |

#### 社区工具

MCP 拥有活跃的社区贡献了数百个工具：

```yaml
类别:
  API 集成:
    - GitHub API
    - Stripe API
    - Slack Integration

  开发工具:
    - Docker 集成
    - Kubernetes 操作
    - CI/CD 工具

  数据处理:
    - CSV/Excel 操作
    - 数据分析工具
    - 可视化工具
```

#### 自定义工具

您还可以创建自己的 MCP 工具来：

- 集成内部系统和 API
- 自动化团队工作流
- 封装常用的操作模式

**示例场景**：
```python
# 自定义工具示例：内部文档搜索
{
  "name": "internal-docs-search",
  "description": "搜索公司内部文档库",
  "parameters": {
    "query": {"type": "string", "required": true},
    "category": {"type": "string", "required": false}
  }
}
```

---

## 二、web-reader 工具

### 2.1 工具概述

**web-reader** 是一个强大的 MCP 工具，用于读取和解析远程网页内容。它能够将网页转换为结构化的 Markdown 格式，便于 LLM 理解和处理。

#### 核心能力

```yaml
web-reader 能力:
  内容提取:
    - 自动提取主要内容
    - 移除广告和导航元素
    - 保留关键信息结构

  格式转换:
    - HTML → Markdown
    - 保留标题层级
    - 保持代码块格式
    - 转换表格和列表

  增强功能:
    - 图片保留或摘要
    - 链接提取和摘要
    - 元数据提取
```

#### 主要用途

1. **研究参考材料**：读取开源项目文档、技术规格
2. **学习新技术**：获取官方教程和最佳实践
3. **API 文档查阅**：读取 API 参考文档
4. **问题解决**：查找已知问题的解决方案

### 2.2 基本使用

#### 参数说明

web-reader 工具的完整参数列表：

```yaml
mcp__web_reader__webReader:
  url:
    type: string
    required: true
    description: 要读取的网页 URL（必须以 http:// 或 https:// 开头）

  return_format:
    type: string
    default: "markdown"
    options:
      - "markdown"  # Markdown 格式（推荐）
      - "text"      # 纯文本格式
    description: 返回内容的格式

  timeout:
    type: integer
    default: 20
    range: 5-120
    description: 请求超时时间（秒）

  retain_images:
    type: boolean
    default: true
    description: 是否保留图片（以 Markdown 图片语法保留）

  with_images_summary:
    type: boolean
    default: false
    description: 是否包含图片摘要信息

  with_links_summary:
    type: boolean
    default: false
    description: 是否包含页面链接摘要

  no_cache:
    type: boolean
    default: false
    description: 是否禁用缓存（强制重新获取）

  keep_img_data_url:
    type: boolean
    default: false
    description: 是否将图片转换为 data URL（内嵌）

  no_gfm:
    type: boolean
    default: false
    description: 是否禁用 GitHub Flavored Markdown
```

#### 基本示例

**示例 1：读取项目 README**

```markdown
# 用户提示
请使用 web-reader 工具读取 OpenSpec 项目的 README：
https://github.com/Fission-AI/OpenSpec

然后总结 SpecDD 的核心概念。
```

**LLM 执行过程**：
```
1. LLM 调用 web-reader 工具
2. 工具获取 https://github.com/Fission-AI/OpenSpec
3. 转换为 Markdown 格式
4. 返回内容给 LLM
5. LLM 分析并总结核心概念
```

**输出示例**：
```markdown
# OpenSpec

OpenSpec 是一个 SpecDD（Specification Driven Development）工具...

## 核心概念总结

基于 README 内容，SpecDD 的核心概念包括：

1. **规格作为单一真相来源**
   - 所有实现都基于规格
   - 规格是活的文档

2. **Delta Spec**
   - 增量式规格管理
   - 变更作为提案提出

3. **四阶段工作流**
   - New → Apply → Archive
   - 持续迭代优化

...
```

**示例 2：读取 API 文档**

```markdown
# 用户提示
请使用 web-reader 读取 FastAPI 的官方教程页面：
https://fastapi.tiangolo.com/tutorial/

然后提取以下信息：
1. FastAPI 的主要特性
2. 如何创建一个简单的路由
3. 依赖注入的基本用法
```

### 2.3 实际应用场景

#### 场景 1：研究开源项目

```markdown
# 任务：深入研究 OpenSpec 项目

## 步骤 1：读取 README
请使用 web-reader 读取：
https://github.com/Fission-AI/OpenSpec

## 步骤 2：读取核心文档
依次读取以下文档：
1. Getting Started: [URL]
2. Concepts: [URL]
3. Workflows: [URL]

## 步骤 3：总结要点
请总结：
- SpecDD 的核心原则
- 推荐的工作流程
- 最佳实践建议
```

**实际效果**：
```yaml
研究结果:
  核心原则:
    - 规格优先（Spec First）
    - 渐进式细化（Progressive Refinement）
    - 可追踪性（Traceability）

  工作流程:
    - New: 创建新规格
    - Apply: 应用规格变更
    - Archive: 归档完成的规格

  最佳实践:
    - 从高层需求开始
    - 逐步细化实现细节
    - 保持规格的活跃性
```

#### 场景 2：学习新技术

```markdown
# 任务：学习 Bun 运行时

## 目标
了解 Bun 的核心特性、安装方法和基本用法

## 执行计划
1. 读取官方文档：https://bun.sh/docs
2. 提取关键信息：
   - Bun 的主要优势
   - 与 Node.js 的差异
   - 常用命令
3. 提供一个简单的示例代码
```

**输出示例**：
```markdown
# Bun 学习总结

## 主要特性
- 极快的启动速度（比 Node.js 快 3-4 倍）
- 原生 TypeScript 支持
- 内置包管理器
- 兼容 Node.js 生态系统

## 基本用法
```bash
# 安装
curl -fsSL https://bun.sh/install | bash

# 运行代码
bun run index.ts

# 安装依赖
bun install
```

## 简单示例
```typescript
// Bun 支持 TypeScript 开箱即用
const server = Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response("Hello Bun!");
  },
});

console.log(`Listening on http://localhost:${server.port}`);
```
```

#### 场景 3：获取 API 文档

```markdown
# 任务：理解 Pandas DataFrame API

## 目标
获取 DataFrame 的主要方法和使用示例

## 执行
使用 web-reader 读取：
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html

然后总结：
1. 常用的创建方法
2. 数据操作方法（前 10 个）
3. 数据分析方法（前 10 个）
4. 每个方法的简要说明和示例
```

### 2.4 高级技巧

#### 技巧 1：批量读取相关文档

```markdown
# 批量学习主题

请使用 web-reader 依次读取以下文档，然后综合总结：

## React 18 新特性
1. 官方发布说明：https://react.dev/blog/2022/03/29/react-v18
2. 并发特性介绍：https://react.dev/learn/concurrent-features
3. Suspense 文档：https://react.dev/reference/react/Suspense

综合以上文档，请总结：
- React 18 的三大核心特性
- 如何使用并发模式
- Suspense 的实际应用场景
```

**优势**：
- 一次性获取完整知识
- LLM 可以综合多个来源
- 形成系统化理解

#### 技巧 2：对比阅读

```markdown
# 工具对比研究

## 任务：对比 Vue 3 和 React 18

请使用 web-reader 读取：
1. Vue 3 官方文档：https://vuejs.org/guide/introduction.html
2. React 官方文档：https://react.dev/learn

## 对比维度
- 响应式系统 vs 单向数据流
- 组件定义方式
- 状态管理方案
- 学习曲线
- 生态系统

请生成一个详细的对比表格和使用建议。
```

**输出示例**：
```markdown
# Vue 3 vs React 18 对比

| 特性 | Vue 3 | React 18 |
|-----|-------|----------|
| 响应式 | ✅ 内置响应式系统 | ❌ 需要外部库（如 MobX） |
| 组件定义 | Options/Composition API | Hooks |
| 学习曲线 | ⭐⭐ 较平缓 | ⭐⭐⭐ 稍陡 |
| 生态系统 | 官方方案完整 | 社区方案丰富 |

## 使用建议
- 选择 Vue 3：快速开发、团队新手多
- 选择 React 18：大型项目、灵活性要求高
```

#### 技巧 3：深度研究工作流

```markdown
# 深度研究：Kubernetes 最佳实践

## 第 1 层：概述
读取官方介绍：
https://kubernetes.io/docs/concepts/overview/

## 第 2 层：核心概念
依次读取：
1. Pods: [URL]
2. Services: [URL]
3. Deployments: [URL]

## 第 3 层：最佳实践
读取：
https://kubernetes.io/docs/concepts/configuration/overview/

## 第 4 层：实战指南
读取生产环境最佳实践：
https://kubernetes.io/docs/concepts/security/pod-security-standards/

## 最终输出
基于以上研究，生成一个 "Kubernetes 生产部署检查清单"
```

### 2.5 最佳实践

#### ✅ 推荐做法

```markdown
1. **明确指定 URL**
   ✅ 好："使用 web-reader 读取 https://example.com/docs"
   ❌ 差："读取那个文档"

2. **说明阅读目的**
   ✅ 好："读取此文档，总结核心概念和最佳实践"
   ❌ 差："读取这个页面"

3. **要求结构化输出**
   ✅ 好："请以表格形式对比三种方案"
   ❌ 差："告诉我这些方案的区别"

4. **验证信息准确性**
   ✅ 好："读取文档后，请验证与官方 API 的一致性"
   ❌ 差：盲目信任读取的内容

5. **交叉参考多个来源**
   ✅ 好："读取 A 文档和 B 文档，对比它们的观点"
   ❌ 差：仅依赖单一来源
```

#### ❌ 避免的做法

```markdown
1. **避免不必要的调用**
   ❌ 重复读取相同的内容
   ✅ 第一次读取后，在后续对话中引用

2. **避免读取过大的文档**
   ❌ 一次性读取整个 API 参考
   ✅ 分章节阅读，逐步深入

3. **避免盲目信任**
   ❌ 直接使用读取的代码而不验证
   ✅ 理解代码逻辑，验证后使用

4. **注意版权和许可**
   ❌ 大量复制受版权保护的内容
   ✅ 引用关键部分，注明来源

5. **避免忽略内容时效性**
   ❌ 使用过时的文档
   ✅ 检查文档日期，优先使用最新版本
```

---

## 三、web-search 工具

### 3.1 工具概述

**web-search** 是一个强大的搜索工具，让 LLM 能够访问互联网上的最新信息。它突破了 LLM 训练数据的时效性限制，使 LLM 能够获取实时的技术趋势、最佳实践和社区反馈。

#### 核心能力

```yaml
web-search 能力:
  实时搜索:
    - 访问最新内容
    - 获取社区讨论
    - 发现趋势和方向

  智能筛选:
    - 相关性排序
    - 质量评估
    - 去重和归纳

  灵活配置:
    - 域名过滤
    - 时间范围
    - 结果数量
```

#### 主要用途

1. **发现最佳实践**：搜索最新的技术实践和社区推荐
2. **查找解决方案**：找到具体问题的解决方法
3. **技术调研**：对比不同技术栈和工具
4. **趋势跟踪**：了解行业发展方向

### 3.2 基本使用

#### 参数说明

web-search 工具的完整参数列表：

```yaml
WebSearch:
  query:
    type: string
    required: true
    description: 搜索查询词（支持自然语言和关键词）

  allowed_domains:
    type: array
    items:
      type: string
    description: 限制搜索的域名列表（仅搜索这些域名）

  blocked_domains:
    type: array
    items:
      type: string
    description: 排除的域名列表（不搜索这些域名）

  head_limit:
    type: integer
    default: 10
    range: 3-50
    description: 返回的最大结果数量
```

#### 基本示例

**示例 1：搜索最佳实践**

```markdown
# 用户提示
请搜索 "LLM programming best practices 2026"

然后总结：
1. 最新的最佳实践
2. 社区推荐的工具
3. 常见问题和解决方案
```

**LLM 执行过程**：
```
1. LLM 调用 web-search 工具
2. 工具搜索 "LLM programming best practices 2026"
3. 返回相关的搜索结果（标题、URL、摘要）
4. LLM 分析搜索结果
5. 提取关键信息并总结
```

**输出示例**：
```markdown
# LLM 编程最佳实践（2026）

## 核心发现

基于搜索结果，2026 年的 LLM 编程最佳实践包括：

### 1. 迭代式开发成为主流
- 不要期望一次性生成完整代码
- 采用"小步快跑"的迭代策略
- 每次迭代聚焦单一目标

### 2. 软件工程基础仍然关键
- 测试驱动开发（TDD）与 LLM 结合
- 代码审查流程不可或缺
- 设计模式和架构原则依然适用

### 3. 提示工程专业化
- 系统化的提示模板库
- 上下文管理成为核心技能
- 角色定义和任务拆解技巧

## 推荐工具
- Claude Code：适合复杂任务
- Cursor：优秀的代码编辑器集成
- GitHub Copilot：日常编码辅助

## 常见陷阱
- ❌ 过度依赖 LLM，失去技术判断力
- ❌ 忽视代码审查
- ❌ 缺乏测试验证
```

**示例 2：查找解决方案**

```markdown
# 用户提示
我遇到了这个错误：

TypeError: Cannot read property 'map' of undefined
  at UserList.tsx:15:10

请搜索这个错误的常见原因和解决方案。
```

### 3.3 实际应用场景

#### 场景 1：查找解决方案

```markdown
# 任务：解决 React 错误

## 错误信息
Warning: Each child in a list should have a unique "key" prop.

## 搜索策略
请搜索：
"React unique key prop warning solution 2026"

## 期望输出
1. 错误原因分析
2. 推荐的解决方案
3. 最佳实践代码示例
4. 如何避免类似问题
```

**输出示例**：
```markdown
# React Key Prop 警告解决方案

## 错误原因
React 需要唯一标识来追踪列表项的变化，用于：
- 高效更新 DOM
- 保持组件状态
- 优化渲染性能

## 解决方案

### ❌ 错误做法
```jsx
{items.map(item => (
  <Item value={item.value} />
))}
```

### ✅ 正确做法
```jsx
{items.map(item => (
  <Item
    key={item.id}  // 使用唯一、稳定的 ID
    value={item.value}
  />
))}
```

## 最佳实践
1. 优先使用数据中的唯一 ID（如数据库 ID）
2. 避免使用数组索引作为 key（除非列表是静态的）
3. 确保 key 在兄弟元素中是唯一的

## 特殊情况
### 无 ID 的列表
```jsx
// 使用组合键
{items.map((item, index) => (
  <Item
    key={`${item.type}-${index}`}
    value={item.value}
  />
))}
```
```

#### 场景 2：研究技术选型

```markdown
# 任务：评估前端框架

## 目标
在 React、Vue 3 和 Svelte 之间做出选择

## 搜索策略
依次搜索：
1. "React vs Vue vs Svelte 2026 comparison"
2. "Svelte production ready 2026"
3. "Vue 3 performance benchmark"

## 对比维度
- 性能表现
- 学习曲线
- 生态系统成熟度
- 就业市场需求
- 社区活跃度
```

**输出示例**：
```markdown
# 前端框架对比（2026）

## 性能对比
| 框架 | Bundle Size | Runtime Performance | Update Speed |
|------|------------|---------------------|--------------|
| Svelte | ⭐⭐⭐ 最小 | ⭐⭐⭐ 编译时优化 | ⭐⭐⭐ 无虚拟 DOM |
| Vue 3 | ⭐⭐ 中等 | ⭐⭐⭐ 响应式系统 | ⭐⭐⭐ Proxy 优化 |
| React | ⭐ 较大 | ⭐⭐ 虚拟 DOM | ⭐⭐ 需要优化 |

## 生态系统
- **React**：⭐⭐⭐ 最成熟的生态，UI 库丰富
- **Vue 3**：⭐⭐ 官方方案完整，社区活跃
- **Svelte**：⭐ 成长中，第三方库较少

## 学习曲线
- **Svelte**：⭐⭐ 最简单，概念直观
- **Vue 3**：⭐⭐ 中等，文档优秀
- **React**：⭐ 需要深入理解 Hooks

## 选择建议
### 选择 React 如果：
- 需要大量第三方库
- 团队已有 React 经验
- 就业考虑（市场需求最大）

### 选择 Vue 3 如果：
- 快速开发原型
- 团队新手较多
- 喜欢渐进式框架

### 选择 Svelte 如果：
- 追求极致性能
- 小型项目或独立开发
- 愿意尝试新技术
```

#### 场景 3：发现最佳实践

```markdown
# 任务：学习 React 性能优化

## 搜索策略
第 1 轮：广泛搜索
"React performance optimization 2026"

第 2 轮：深入特定主题
基于第 1 轮结果，搜索：
- "React useMemo useCallback best practices"
- "React virtualization long lists"
- "React code splitting strategies"

## 输出要求
生成一个 "React 性能优化清单"，包括：
- 常见性能瓶颈
- 优化技巧（按重要性排序）
- 代码示例
- 工具推荐
```

### 3.4 高级技巧

#### 技巧 1：限定年份确保时效性

```markdown
# ❌ 不好的查询
搜索 "Python async programming"

# ✅ 好的查询
搜索 "Python async/await best practices 2026"

为什么？
- 加上年份确保获取最新信息
- Python 的异步编程在 3.11+ 有重大改进
- 2024-2026 年的实践更符合当前标准
```

#### 技巧 2：限定域名提高质量

```markdown
# 只搜索官方文档
使用 allowed_domains: ["python.org", "fastapi.tiangolo.com"]

搜索 "FastAPI authentication tutorial"

# 优势
- 确保信息权威性
- 避免过时的博客文章
- 获取官方推荐的最佳实践
```

**示例**：
```markdown
# 任务：学习 FastAPI 安全

请搜索 "FastAPI security authentication"
并仅查看以下域名：
- fastapi.tiangolo.com（官方文档）
- tiangolo.com（作者博客）

然后总结官方推荐的安全实践。
```

#### 技巧 3：多轮搜索策略

```markdown
# 第 1 轮：广泛搜索了解主题
搜索 "TypeScript generics"

# 第 2 轮：深入特定问题
基于第 1 轮结果，搜索：
"TypeScript generic constraints best practices"

# 第 3 轮：查找实际应用
搜索 "TypeScript generics real world examples"

# 第 4 轮：解决疑难问题
搜索 "TypeScript generics inference issues"

每轮搜索都基于前一轮的发现，逐步深入。
```

#### 技巧 4：排除特定结果

```markdown
# 使用 blocked_domains 排除低质量来源

blocked_domains:
  - "example.com"  # 已知有误导信息的网站
  - "spam-site.net"  # 低质量内容农场

搜索 "Rust programming tutorial"
```

### 3.5 最佳实践

#### ✅ 推荐做法

```markdown
1. **使用具体的查询词**
   ✅ "FastAPI JWT authentication example code"
   ❌ "FastAPI auth"

2. **加上年份确保时效性**
   ✅ "React Hooks best practices 2026"
   ❌ "React best practices"

3. **交叉验证多个来源**
   ✅ 搜索后，要求 LLM："请综合至少 3 个来源的信息"
   ❌ 仅依赖单一搜索结果

4. **优先信任官方文档**
   ✅ 使用 allowed_domains 限制为官方域名
   ❌ 盲目信任博客文章

5. **记录信息来源**
   ✅ "根据官方文档 [URL] 和专家文章 [URL]..."
   ❌ "据说这样做..."
```

#### ❌ 避免的做法

```markdown
1. **避免过于宽泛的查询**
   ❌ "Python programming"
   ✅ "Python async/await error handling patterns"

2. **不要忽略搜索结果的日期**
   ❌ 使用 2020 年的教程学习 React 18
   ✅ 检查文章日期，优先使用 2025-2026 年的内容

3. **避免单一来源依赖**
   ❌ 仅读一篇文章就下结论
   ✅ 搜索多个来源，对比验证

4. **避免在关键时刻使用**
   ❌ 在安全决策时仅依赖搜索结果
   ✅ 安全相关决策，查阅官方文档并进行人工审查

5. **不要忽视上下文**
   ❌ 直接复制代码而不理解
   ✅ 理解代码逻辑，适配具体场景
```

---

## 四、组合使用 MCP 工具

### 4.1 研究工作流

将 web-search 和 web-reader 组合使用，可以发挥更大的威力。以下是三种典型的工作流模式。

#### 工作流 1：深度研究一个主题

```
┌─────────────────────────────────────────────────────┐
│ 深度研究工作流：学习 SpecDD 方法论                   │
└─────────────────────────────────────────────────────┘

第 1 步：广泛搜索
┌─────────────────────────────────┐
│ web-search:                     │
│ "SpecDD methodology best        │
│  practices 2026"                │
│                                 │
│ 目的：了解概况和主要来源         │
└─────────────────────────────────┘
           ↓
第 2 步：读取权威来源
┌─────────────────────────────────┐
│ web-reader:                     │
│ https://github.com/Fission-AI/  │
│ OpenSpec (README)               │
│                                 │
│ 目的：获取官方、准确的信息       │
└─────────────────────────────────┘
           ↓
第 3 步：深入细节
┌─────────────────────────────────┐
│ web-reader:                     │
│ OpenSpec Concepts 文档          │
│ OpenSpec Workflows 文档         │
│                                 │
│ 目的：理解核心概念和工作流       │
└─────────────────────────────────┘
           ↓
第 4 步：学习示例
┌─────────────────────────────────┐
│ web-reader:                     │
│ OpenSpec Examples               │
│ 或社区案例                      │
│                                 │
│ 目的：看实际应用                │
└─────────────────────────────────┘
           ↓
第 5 步：综合总结
┌─────────────────────────────────┐
│ LLM 生成：                      │
│ - 学习笔记                      │
│ - 核心要点总结                  │
│ - 实践建议                      │
│                                 │
│ 目的：内化知识                  │
└─────────────────────────────────┘
```

**实际示例**：

```markdown
# 深度研究：学习 SpecDD

## 第 1 步：广泛搜索
请搜索 "SpecDD methodology OpenSpec best practices"

## 第 2 步：阅读权威文档
基于搜索结果，使用 web-reader 读取 OpenSpec 项目的 README：
https://github.com/Fission-AI/OpenSpec

## 第 3 步：深入核心概念
依次读取：
1. Concepts 文档
2. Workflows 文档
3. Best Practices 文档

## 第 4 步：查找实际案例
搜索 "SpecDD case study examples"
并阅读 1-2 个实际应用案例

## 第 5 步：生成学习指南
基于以上所有研究，为我生成：
1. SpecDD 核心概念总结（200 字）
2. 实施步骤清单
3. 常见陷阱和解决方案
4. 与传统方法的对比
```

#### 工作流 2：问题解决

```
┌─────────────────────────────────────────────────────┐
│ 问题解决工作流：修复代码错误                         │
└─────────────────────────────────────────────────────┘

第 1 步：搜索解决方案
┌─────────────────────────────────┐
│ web-search:                     │
│ "错误信息"                       │
│                                 │
│ 目的：找到可能的解决方案         │
└─────────────────────────────────┘
           ↓
第 2 步：阅读相关文档
┌─────────────────────────────────┐
│ web-reader:                     │
│ 官方文档（基于搜索结果）        │
│                                 │
│ 目的：深入理解问题原因           │
└─────────────────────────────────┘
           ↓
第 3 步：查找示例代码
┌─────────────────────────────────┐
│ web-search:                     │
│ "错误名" + "example code"       │
│                                 │
│ 目的：找到可参考的实现           │
└─────────────────────────────────┘
           ↓
第 4 步：实施解决方案
┌─────────────────────────────────┐
│ LLM 生成：                      │
│ - 修复代码                      │
│ - 解释修复原因                  │
│ - 预防措施                      │
│                                 │
│ 目的：解决问题并预防复发         │
└─────────────────────────────────┘
           ↓
第 5 步：验证
┌─────────────────────────────────┐
│ 测试修复后的代码                │
│ 验证问题已解决                  │
│                                 │
│ 目的：确保解决方案有效           │
└─────────────────────────────────┘
```

**实际示例**：

```markdown
# 问题：修复 FastAPI 依赖注入错误

## 错误信息
FastAPIError: Invalid args parameter: ...
Cannot use Dependent with non-callable type

## 第 1 步：搜索解决方案
请搜索 "FastAPI Dependent non-callable type error"

## 第 2 步：阅读官方文档
基于搜索结果，读取 FastAPI 官方文档关于依赖注入的章节：
https://fastapi.tiangolo.com/tutorial/dependencies/

## 第 3 步：查找示例
搜索 "FastAPI dependency injection correct example"

## 第 4 步：生成修复代码
基于研究结果，请：
1. 解释错误原因
2. 提供修复后的代码
3. 说明如何避免类似错误

## 第 5 步：验证
（运行测试确认修复有效）
```

#### 工作流 3：技术选型

```
┌─────────────────────────────────────────────────────┐
│ 技术选型工作流：选择合适的工具或框架                 │
└─────────────────────────────────────────────────────┘

第 1 步：发现候选方案
┌─────────────────────────────────┐
│ web-search:                     │
│ "任务" + "tools" + "2026"       │
│                                 │
│ 目的：了解有哪些选择             │
└─────────────────────────────────┘
           ↓
第 2 步：深入研究
┌─────────────────────────────────┐
│ web-reader:                     │
│ 各方案的官方文档                │
│                                 │
│ 目的：深入了解每个方案           │
└─────────────────────────────────┘
           ↓
第 3 步：社区反馈
┌─────────────────────────────────┐
│ web-search:                     │
│ "方案 A vs 方案 B"              │
│ "方案 A production experience"  │
│                                 │
│ 目的：了解实际使用经验           │
└─────────────────────────────────┘
           ↓
第 4 步：决策分析
┌─────────────────────────────────┐
│ LLM 生成：                      │
│ - 详细对比表格                  │
│ - 优缺点分析                    │
│ - 使用场景建议                  │
│                                 │
│ 目的：辅助人工决策               │
└─────────────────────────────────┘
           ↓
第 5 步：人工决策
┌─────────────────────────────────┐
│ 综合考虑项目需求、团队能力等    │
│ 做出最终选择                    │
│                                 │
│ 目的：做出明智的技术决策         │
└─────────────────────────────────┘
```

**实际示例**：

```markdown
# 技术选型：选择 Python Web 框架

## 第 1 步：发现候选
搜索 "Python web framework comparison 2026"

候选方案：FastAPI、Flask、Django

## 第 2 步：深入研究
使用 web-reader 依次读取：
1. FastAPI 官方文档：https://fastapi.tiangolo.com/
2. Flask 官方文档：https://flask.palletsprojects.com/
3. Django 官方文档：https://docs.djangoproject.com/

## 第 3 步：社区反馈
搜索：
- "FastAPI vs Flask vs Django Reddit 2026"
- "FastAPI production ready"
- "Flask vs Django microservices"

## 第 4 步：生成对比分析
基于所有研究，生成一个详细的对比表格，包括：
- 性能指标
- 学习曲线
- 生态系统
- 适用场景
- 社区反馈

## 第 5 步：人工决策
（基于对比分析，选择最适合项目的框架）
```

### 4.2 实际案例

#### 案例 1：学习新框架

```markdown
# 目标：学习 Next.js 15

## 完整学习流程

### 阶段 1：了解新特性
```bash
# 使用 web-search
搜索 "Next.js 15 new features changes"
```

**预期收获**：
- 了解 Next.js 15 的主要更新
- 知道与 14 版本的区别
- 判断是否值得升级

### 阶段 2：官方文档学习
```bash
# 使用 web-reader
读取 https://nextjs.org/docs
重点阅读：
- Getting Started
- App Router
- Server Components
```

**预期收获**：
- 系统了解核心概念
- 学习官方推荐的模式
- 掌握基础用法

### 阶段 3：实践教程
```bash
# 使用 web-search
搜索 "Next.js 15 tutorial beginner"
搜索 "Next.js 15 full stack example"
```

**预期收获**：
- 跟随教程动手实践
- 看实际项目示例
- 学习最佳实践

### 阶段 4：最佳实践
```bash
# 使用 web-search
搜索 "Next.js 15 best practices"
搜索 "Next.js 15 performance optimization"
```

**预期收获**：
- 了解生产环境注意事项
- 学习性能优化技巧
- 避免常见陷阱

### 阶段 5：生成学习指南
```markdown
基于以上所有研究，请为我生成：

1. **Next.js 15 快速参考卡**
   - 核心概念（1 页）
   - 常用命令清单
   - 文件结构说明

2. **实战项目建议**
   - 适合练手的项目类型
   - 分阶段实现计划
   - 每个阶段的学习目标

3. **常见问题 FAQ**
   - 迁移问题
   - 性能问题
   - 部署问题
```

**学习成果**：
- ✅ 系统理解 Next.js 15
- ✅ 掌握核心概念和用法
- ✅ 能够独立开发项目
- ✅ 了解最佳实践

---

#### 案例 2：解决性能问题

```markdown
# 问题：React 应用性能差

## 背景
- React 18 应用
- 页面加载慢
- 列表滚动卡顿

## 解决流程

### 第 1 步：诊断问题
```bash
# 使用 web-search
搜索 "React performance issues common causes 2026"
```

**发现的可能原因**：
1. 不必要的重新渲染
2. 大列表未虚拟化
3. 图片未优化
4. Bundle 过大

### 第 2 步：深入学习优化技术
```bash
# 使用 web-reader
读取 React 官方性能优化指南：
https://react.dev/learn/render-and-commit
https://react.dev/reference/react/memo
```

**学到的优化技术**：
- React.memo 防止不必要的重新渲染
- useMemo 和 useCallback 缓存
- 虚拟化长列表
- 代码分割和懒加载

### 第 3 步：查找工具
```bash
# 使用 web-search
搜索 "React performance profiling tools 2026"
搜索 "React DevTools profiler"
```

**发现的工具**：
- React DevTools Profiler
- Chrome DevTools Performance
- bundle analyzer

### 第 4 步：生成优化方案
```markdown
基于研究结果，为我的 React 应用生成性能优化方案：

1. **诊断清单**
   - 检查哪些组件渲染频繁
   - 测量组件渲染时间
   - 分析 Bundle 大小

2. **优化优先级**
   - P0: 虚拟化长列表（影响最大）
   - P1: 优化大型组件的重新渲染
   - P2: 图片优化
   - P3: 代码分割

3. **具体实施方案**
   每个优化点提供：
   - 问题分析
   - 解决方案代码
   - 验证方法

4. **效果测量**
   - 性能指标对比（优化前 vs 优化后）
   - 用户体验改善
```

**优化成果**：
- ✅ 识别出 3 个主要性能瓶颈
- ✅ 应用虚拟化，列表滚动 FPS 从 15 提升到 60
- ✅ 优化重新渲染，CPU 使用率降低 40%
- ✅ Bundle 大小减少 30%

---

#### 案例 3：集成第三方服务

```markdown
# 目标：集成 Stripe 支付到 FastAPI 应用

## 完整集成流程

### 第 1 步：了解集成方法
```bash
# 使用 web-search
搜索 "Stripe API integration Python FastAPI"
```

**发现的关键信息**：
- Stripe 提供 Python SDK
- 需要 Webhook 处理支付事件
- 安全性最佳实践

### 第 2 步：阅读官方文档
```bash
# 使用 web-reader
1. 读取 Stripe API 文档：
   https://stripe.com/docs/api

2. 读取 Python 库文档：
   https://stripe.com/docs/libraries#python

3. 读取 Webhook 指南：
   https://stripe.com/docs/webhooks
```

**核心概念**：
- Payment Intent 模型
- Webhook 签名验证
- 错误处理
- 测试模式

### 第 3 步：查找实际示例
```bash
# 使用 web-search
搜索 "FastAPI Stripe webhook example"
搜索 "Stripe subscription Python implementation"
```

**找到的资源**：
- 官方示例代码
- 社区最佳实践
- 常见陷阱

### 第 4 步：生成集成代码
```markdown
基于文档和示例，生成完整的 Stripe + FastAPI 集成：

1. **基础配置**
   - 环境变量设置
   - Stripe 客户端初始化
   - 配置验证

2. **核心功能**
   - 创建支付意图
   - 处理 Webhook
   - 验证签名
   - 错误处理

3. **测试策略**
   - 使用 Stripe 测试模式
   - Webhook 测试工具
   - 单元测试示例

4. **安全最佳实践**
   - 密钥管理
   - Webhook 签名验证
   - 错误信息脱敏
   - 日志记录

5. **生产部署检查清单**
   - 环境变量配置
   - SSL 证书
   - Webhook 端点公网访问
   - 监控和告警
```

**集成成果**：
- ✅ 成功集成 Stripe 支付
- ✅ 实现支付意图创建
- ✅ 正确处理 Webhook 事件
- ✅ 通过安全审查
- ✅ 编写完整测试

---

## 五、其他常用 MCP 工具

除了 web-reader 和 web-search，MCP 生态中还有许多其他有用的工具。本节介绍几种在 LLM 编程中常用的工具。

### 5.1 文件系统工具

**工具名称**：`mcp__filesystem`

#### 功能概述

```yaml
filesystem 工具:
  主要功能:
    - 读取文件内容
    - 写入文件
    - 列出目录
    - 检查文件是否存在
    - 获取文件元数据

  典型用途:
    - 分析项目结构
    - 批量处理代码
    - 生成配置文件
    - 读取项目文档
```

#### 使用示例

**示例 1：分析项目依赖**

```markdown
# 任务：检查项目依赖

请读取项目的 requirements.txt 文件，
然后：
1. 列出所有依赖项
2. 检查每个依赖是否有最新版本
3. 识别过时的依赖
4. 生成更新建议
```

**示例 2：批量代码重构**

```markdown
# 任务：重构代码风格

请读取 src/ 目录下所有的 .ts 文件，
然后：
1. 识别不符合新代码风格的代码
2. 生成重构后的代码
3. 更新文件
4. 创建 git commit
```

**示例 3：生成配置文件**

```markdown
# 任务：创建 ESLint 配置

基于项目的技术栈（使用 web-search 查找最佳实践），
生成 .eslintrc.json 配置文件，包括：
1. 适合项目的规则集
2. 自定义规则
3. 插件配置
```

### 5.2 Git 工具

**工具名称**：`mcp__git`

#### 功能概述

```yaml
git 工具:
  主要功能:
    - 查看提交历史
    - 创建分支
    - 提交代码
    - 查看差异
    - 管理远程仓库

  典型用途:
    - 代码审查
    - 变更追踪
    - 协作开发
    - 版本管理
```

#### 使用示例

**示例 1：智能代码审查**

```markdown
# 任务：审查 Pull Request

请查看 PR #123 的变更：
1. 读取所有修改的文件
2. 分析代码质量和潜在问题
3. 提供改进建议
4. 生成审查评论
```

**示例 2：生成 Changelog**

```markdown
# 任务：生成版本更新日志

请分析 v2.0.0 和 v1.9.0 之间的所有提交，
然后：
1. 分类变更（新功能、Bug 修复、Breaking Changes）
2. 按重要性排序
3. 生成用户友好的 Changelog
```

**示例 3：分支管理**

```markdown
# 任务：清理已合并的分支

请：
1. 列出所有本地分支
2. 检查哪些分支已经合并到 main
3. 删除已合并的分支
4. 保留最近 N 个分支作为备份
```

### 5.3 数据库工具

**工具名称**：`mcp__database`

#### 功能概述

```yaml
database 工具:
  主要功能:
    - 执行 SQL 查询
    - 分析表结构
    - 生成数据报告
    - 验证 SQL 语法

  典型用途:
    - 数据分析
    - 性能优化
    - Schema 设计
    - 数据迁移
```

#### 使用示例

**示例 1：性能分析**

```markdown
# 任务：分析慢查询

请：
1. 查询数据库日志，找出执行时间超过 1 秒的查询
2. 分析这些查询的执行计划
3. 提供优化建议
4. 生成优化后的 SQL
```

**示例 2：数据质量检查**

```markdown
# 任务：数据完整性检查

请：
1. 检查 users 表中是否有重复的 email
2. 检查外键约束是否违反
3. 检查数据类型是否一致
4. 生成数据质量报告
```

**示例 3：Schema 设计验证**

```markdown
# 任务：验证数据库设计

请分析当前 schema：
1. 检查索引是否合理
2. 识别缺失的索引
3. 检查表关系是否正确
4. 提供优化建议
```

### 5.4 自定义工具

MCP 的强大之处在于您可以创建自定义工具来满足特定需求。

#### 创建自定义工具的步骤

**步骤 1：定义工具接口**

```yaml
# 定义工具规范
name: "internal-docs-search"
description: "搜索公司内部文档库"
version: "1.0.0"

parameters:
  query:
    type: string
    required: true
    description: 搜索查询词

  category:
    type: string
    required: false
    enum: ["api", "guides", "faq"]
    description: 文档分类

  limit:
    type: integer
    default: 10
    description: 返回结果数量
```

**步骤 2：实现工具逻辑**

```python
# server.py (MCP Server 实现)
from mcp import Server, types

server = Server("internal-docs-search")

@server.call_tool()
async def search_internal_docs(
    query: str,
    category: str = None,
    limit: int = 10
) -> list[types.TextContent]:
    """
    搜索内部文档库
    """
    # 连接到内部文档系统
    results = await internal_search_engine.search(
        query=query,
        category=category,
        limit=limit
    )

    # 格式化结果
    formatted_results = [
        {
            "title": r.title,
            "url": r.url,
            "snippet": r.snippet,
            "relevance": r.score
        }
        for r in results
    ]

    return [
        types.TextContent(
            type="text",
            text=json.dumps(formatted_results, indent=2)
        )
    ]
```

**步骤 3：注册到 MCP**

```json
// config.json
{
  "mcpServers": {
    "internal-docs": {
      "command": "python",
      "args": ["-m", "my_mcp_tools.server"],
      "env": {
        "DOCS_API_KEY": "your-api-key",
        "DOCS_BASE_URL": "https://docs.internal.com"
      }
    }
  }
}
```

**步骤 4：使用自定义工具**

```markdown
# 使用自定义工具

请搜索内部文档库，查找关于：
"微服务架构最佳实践"

分类：guides
限制：5 个结果

然后总结：
1. 核心原则
2. 常见模式
3. 注意事项
```

#### 自定义工具的最佳实践

```yaml
设计原则:
  单一职责:
    - 每个工具做一件事并做好
    - 避免过于复杂的功能

  清晰命名:
    - 使用描述性的工具名
    - 提供详细的参数说明

  错误处理:
    - 提供有用的错误信息
    - 处理边界情况

  性能优化:
    - 避免长时间运行的操作
    - 实现超时机制
    - 考虑缓存策略

  安全考虑:
    - 验证输入参数
    - 限制访问权限
    - 审计日志记录
```

---

## 六、MCP 工具与 SpecDD

在第二章中，我们详细介绍了 SpecDD（规格驱动开发）方法论。MCP 工具可以在 SpecDD 的各个阶段发挥重要作用，提高开发效率和决策质量。

### 6.1 在 SpecDD 各阶段的应用

#### 阶段 1：Specify（规格定义）

**目标**：明确需求，创建清晰的规格说明

**MCP 工具应用**：

```markdown
# 使用 web-search 研究类似功能
请搜索 "[功能名] best practices implementation examples"

期望输出：
- 业界的最佳实践
- 常见的实现模式
- 潜在的陷阱和挑战

# 使用 web-reader 阅读参考项目
请读取类似项目的规格文档：
[参考项目 URL]

期望输出：
- 规格文档的结构
- 需求描述的方式
- 验收标准的定义
```

**实际示例**：

```markdown
# 项目：用户认证系统

## Specify 阶段使用 MCP 工具

### 步骤 1：研究最佳实践
web-search: "JWT authentication best practices 2026"

发现：
- 使用 JWT + Refresh Token 模式
- 实施 token rotation
- 设置合理的过期时间

### 步骤 2：阅读权威文档
web-reader: https://jwt.io/introduction

理解：
- JWT 的结构和原理
- 安全考虑
- 常见攻击方式

### 步骤 3：查看示例项目
web-reader: https://github.com/example/auth-system

学习：
- 规格文档如何组织
- 需求如何描述
- 验收标准如何定义

### 输出：完善的规格文档
基于以上研究，创建 spec.md：
- 明确的功能需求
- 技术选型理由
- 安全要求
- 验收标准
```

#### 阶段 2：Plan（技术规划）

**目标**：设计技术方案，评估技术栈

**MCP 工具应用**：

```markdown
# 使用 web-search 评估技术栈
请搜索 "[技术A] vs [技术B] performance comparison 2026"

期望输出：
- 性能对比
- 生态系统成熟度
- 学习曲线
- 社区活跃度

# 使用 web-reader 深入了解选型
请读取候选技术栈的官方文档：
[技术文档 URL]

期望输出：
- 核心概念和架构
- 最佳实践
- 已知限制
- 典型使用场景
```

**实际示例**：

```markdown
# 项目：用户认证系统

## Plan 阶段使用 MCP 工具

### 技术选型：密码哈希算法

web-search: "bcrypt vs argon2 password hashing 2026"

对比结果：
| 特性 | bcrypt | argon2 |
|-----|---------|--------|
| 抗 GPU 攻击 | ⭐⭐ | ⭐⭐⭐ |
| 内存消耗 | 低 | 高 |
| CPU 消耗 | 中 | 中 |
| 库成熟度 | ⭐⭐⭐ | ⭐⭐ |
| 推荐度 | 2015 前 | 2015+ |

决策：选择 argon2（更安全）

### 深入了解 argon2
web-reader: https://passlib.readthedocs.io/

学习：
- 正确的参数配置
- 与 FastAPI 集成方法
- 测试策略

### 输出：技术规划文档
- 技术栈选型和理由
- 架构设计
- 实施步骤
- 风险评估
```

#### 阶段 3：Tasks（任务分解）

**目标**：将规格分解为可执行的任务

**MCP 工具应用**：

```markdown
# 使用 web-search 查找参考实现
请搜索 "[功能] implementation example [语言/框架]"

期望输出：
- 实现示例
- 代码组织方式
- 常见问题和解决方案

# 使用 web-reader 学习最佳实践
请读取官方最佳实践指南：
[最佳实践 URL]

期望输出：
- 推荐的代码结构
- 设计模式
- 测试策略
```

**实际示例**：

```markdown
# 项目：用户认证系统

## Tasks 阶段使用 MCP 工具

### 任务分解参考
web-search: "FastAPI JWT authentication implementation example"

发现典型的任务分解：
1. 安装依赖
2. 配置 JWT 设置
3. 创建 token 生成函数
4. 实现认证路由
5. 创建依赖注入
6. 编写测试

### 学习最佳实践
web-reader: https://fastapi.tiangolo.com/tutorial/security/

学习：
- FastAPI 的安全工具
- OAuth2 流程
- 依赖注入模式

### 输出：任务清单
- [ ] Task 1: 配置项目依赖
- [ ] Task 2: 实现密码哈希工具
- [ ] Task 3: 创建 JWT token 处理
- [ ] Task 4: 实现注册 API
- [ ] Task 5: 实现登录 API
- [ ] Task 6: 添加认证依赖
- [ ] Task 7: 编写集成测试
```

#### 阶段 4：Implement（代码实现）

**目标**：编写高质量代码

**MCP 工具应用**：

```markdown
# 遇到问题时
web-search: "[错误信息] solution"

期望输出：
- 可能的原因
- 解决方案
- 预防措施

# 查阅 API 文档
web-reader: [API 文档 URL]

期望输出：
- API 用法
- 参数说明
- 代码示例
```

**实际示例**：

```markdown
# 项目：用户认证系统

## Implement 阶段使用 MCP 工具

### 问题：依赖注入错误
遇到错误：
"FastAPIError: Cannot use Dependent with non-callable type"

web-search: "FastAPI Dependent non-callable type error"

解决方案：
- 检查依赖函数的参数类型
- 使用正确的依赖注入语法

web-reader: https://fastapi.tiangolo.com/tutorial/dependencies/

深入学习：
- 依赖注入的正确模式
- 类依赖 vs 函数依赖
- 依赖的参数验证

### 问题：JWT 验证失败
web-search: "FastAPI JWT verification failed signature"

找到原因：
- 密钥配置不正确
- token 算法不匹配

解决方案：
- 统一 JWT 配置
- 实施正确的密钥管理

### 输出：高质量的实现
- ✅ 代码符合最佳实践
- ✅ 通过所有测试
- ✅ 安全审查通过
```

### 6.2 案例研究：使用 MCP 工具的 SpecDD 工作流

让我们通过一个完整的项目案例，展示如何在 SpecDD 的全流程中使用 MCP 工具。

#### 项目：构建用户认证系统

##### Step 1: 研究（Specify 前期）

```markdown
## 研究阶段

### 第 1 步：搜索最佳实践
web-search: "JWT authentication best practices 2026"
web-search: "REST API authentication methods comparison"

### 第 2 步：阅读权威文档
web-reader: https://jwt.io/introduction
web-reader: https://oauth.net/2/

### 第 3 步：查找实现示例
web-search: "FastAPI JWT authentication example GitHub"

### 研究发现总结
1. **认证方法选择**：JWT + Refresh Token
2. **安全要求**：
   - HTTPS only
   - 短期 access token（15分钟）
   - 长期 refresh token（7天）
   - Token rotation
3. **密码安全**：使用 argon2 哈希
```

##### Step 2: 规格定义（Specify）

```markdown
## 创建规格文档

基于研究，使用 LLM 生成 spec.md：

```markdown
# Spec: 用户认证系统

## 功能需求
1. 用户注册
2. 用户登录
3. Token 刷新
4. 登出

## 技术选型
- 认证方法：JWT + Refresh Token
- 密码哈希：argon2
- 框架：FastAPI
- 数据库：PostgreSQL

## 安全要求
- 所有端点必须使用 HTTPS
- 密码必须使用 argon2 哈希
- JWT 签名必须使用强随机密钥
- 实施速率限制

## 验收标准
- [ ] 用户可以成功注册
- [ ] 用户可以成功登录并获得 token
- [ ] Token 可以用于认证
- [ ] Token 可以刷新
- [ ] 密码错误返回适当的错误
- [ ] 通过安全审查
```
```

##### Step 3: 技术规划（Plan）

```markdown
## 技术规划

### 评估技术栈
web-search: "FastAPI authentication libraries comparison"
web-search: "argon2 vs bcrypt 2026"

### 深入了解工具
web-reader: https://passlib.readthedocs.io/
web-reader: https://fastapi.tiangolo.com/tutorial/security/

### 架构设计
基于研究，设计：
```
┌─────────────────────────────────────┐
│         API Layer (FastAPI)         │
├─────────────────────────────────────┤
│  ┌─────────┐  ┌─────────────────┐   │
│  │  Auth   │  │   Protected     │   │
│  │ Routes  │  │   Routes        │   │
│  └────┬────┘  └────────┬────────┘   │
│       │                │            │
│  ┌────▼────────────────▼────┐      │
│  │     Auth Middleware       │      │
│  └─────────────┬─────────────┘      │
├────────────────┼────────────────────┤
│         ┌──────▼──────┐             │
│         │ JWT Handler │             │
│         └──────┬──────┘             │
├────────────────┼────────────────────┤
│         ┌──────▼──────┐             │
│         │ User Store  │             │
│         │(PostgreSQL) │             │
│         └─────────────┘             │
└─────────────────────────────────────┘
```

### 输出：技术规划文档
- 架构设计
- 数据库 Schema
- API 端点设计
- 安全策略
```

##### Step 4: 任务分解（Tasks）

```markdown
## 任务分解

### 查找参考实现
web-search: "FastAPI JWT complete example"

### 学习最佳实践
web-reader: [找到的优质示例项目]

### 生成任务清单
基于参考实现，分解任务：

**Phase 1: 基础设施**
- [ ] Task 1.1: 设置项目结构
- [ ] Task 1.2: 配置数据库连接
- [ ] Task 1.3: 创建用户表
- [ ] Task 1.4: 配置环境变量

**Phase 2: 核心功能**
- [ ] Task 2.1: 实现密码哈希工具
- [ ] Task 2.2: 实现 JWT 生成和验证
- [ ] Task 2.3: 实现注册 API
- [ ] Task 2.4: 实现登录 API
- [ ] Task 2.5: 实现 token 刷新 API

**Phase 3: 安全和测试**
- [ ] Task 3.1: 添加速率限制
- [ ] Task 3.2: 编写单元测试
- [ ] Task 3.3: 编写集成测试
- [ ] Task 3.4: 安全审查
```

##### Step 5: 实现（Implement）

```markdown
## 实现阶段

### 遇到问题和解决

#### 问题 1：JWT 配置
web-search: "FastAPI JWT configuration environment variables"
web-reader: https://pydantic-docs.helpmanual.io/

解决：使用 Pydantic Settings 管理配置

#### 问题 2：密码哈希
web-search: "passlib argon2 FastAPI example"

解决：正确配置 passlib with argon2

#### 问题 3：测试策略
web-search: "FastAPI testing authentication pytest"

解决：使用 pytest + httpx 测试 API

### 最终实现
✅ 所有功能完成
✅ 所有测试通过
✅ 安全审查通过
```

##### 回顾：MCP 工具的价值

```yaml
MCP 工具在 SpecDD 中的价值总结:

  Specify 阶段:
    ✅ web-search: 发现最佳实践
    ✅ web-reader: 学习权威文档
    → 创建更完善的规格

  Plan 阶段:
    ✅ web-search: 评估技术栈
    ✅ web-reader: 深入了解工具
    → 做出明智的技术决策

  Tasks 阶段:
    ✅ web-search: 查找参考实现
    ✅ web-reader: 学习最佳实践
    → 合理的任务分解

  Implement 阶段:
    ✅ web-search: 解决问题
    ✅ web-reader: 查阅 API 文档
    → 高质量的实现
```

---

## 七、最佳实践和技巧

本节总结使用 MCP 工具的最佳实践、常见模式和高级技巧，帮助您更有效地利用 MCP 工具。

### 7.1 使用策略

#### 策略 1：信息优先级

```markdown
在使用 MCP 工具时，按照以下优先级获取信息：

**优先级 1：官方文档（web-reader）**
- 最权威、最准确
- 通常有完整示例
- 更新及时

示例：
使用 web-reader 读取官方文档
allowed_domains: ["fastapi.tiangolo.com"]

**优先级 2：权威教程（web-reader）**
- 官方博客
- 认证作者的教程
- 知名技术网站

示例：
使用 web-reader 读取知名作者的深度教程

**优先级 3：最新文章（web-search）**
- 社区最佳实践
- 实战经验分享
- 注意发布日期

示例：
搜索时加上年份："[主题] best practices 2026"

**优先级 4：社区讨论（web-search）**
- Reddit、HackerNews 讨论
- Stack Overflow 答案
- GitHub Issues

示例：
搜索 "[问题] Reddit discussion"
```

#### 策略 2：验证流程

```markdown
验证三原则：

1. **交叉参考多个来源**
   ✅ 好：读取 3 个来源，对比它们的信息
   ❌ 差：仅依赖单一来源

   示例：
   - 官方文档
   - 社区最佳实践文章
   - 实际项目示例

2. **检查信息时效性**
   ✅ 好：检查文档日期，优先使用最新版本
   ❌ 差：使用 2020 年的教程学习 2026 年的技术

   示例：
   搜索时明确指定年份："[主题] 2026"

3. **实验验证关键信息**
   ✅ 好：自己动手验证
   ❌ 差：盲目信任所有信息

   示例：
   - 创建小型测试项目
   - 验证代码示例
   - 测试边界情况
```

#### 策略 3：成本优化

```markdown
减少 MCP 工具调用成本：

1. **缓存常用文档**
   ✅ 第一次：完整读取文档
   ✅ 后续：引用已读取的内容
   ❌ 避免重复读取相同 URL

   示例：
   "我们之前已经读取过 FastAPI 官方文档，
    基于那次阅读，请回答..."

2. **批量读取相关内容**
   ✅ 好："依次读取文档 A、B、C，然后综合分析"
   ❌ 差：分别读取 A、B、C

   优势：
   - 减少上下文切换
   - LLM 可以综合信息
   - 提高效率

3. **先搜索后读取**
   ✅ 好的流程：
      1. web-search: 发现相关文档
      2. web-reader: 读取最有价值的文档
   ❌ 差：盲目读取所有可能的文档

4. **使用具体 URL**
   ✅ 好：直接提供文档 URL
   ❌ 差：搜索模糊主题，再读取多个结果

   示例：
   - 知道确切 URL：直接使用 web-reader
   - 不知道 URL：先用 web-search 找到，再读取
```

### 7.2 常见模式

#### 模式 1：探索性学习

```markdown
目标：学习新技术或框架

工作流：
┌─────────────────────────────────────┐
│ 1. web-search: 广泛搜索             │
│    "[新技术] overview tutorial"     │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 2. web-reader: 深入阅读官方文档      │
│    读取 Getting Started             │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 3. web-search: 查找教程和示例        │
│    "[新技术] tutorial example"      │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 4. 实践：动手实验                   │
│    创建测试项目，尝试功能            │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 5. web-search: 解决遇到的问题        │
│    "[错误] solution"                │
└─────────────────────────────────────┘

最终输出：
- 系统的知识笔记
- 最佳实践总结
- 常见陷阱清单
- 实战项目示例
```

**实际示例**：

```markdown
# 学习 Rust 异步编程

## 第 1 步：广泛搜索
web-search: "Rust async programming overview 2026"

## 第 2 步：官方文档
web-reader: https://doc.rust-lang.org/std/future/index.html
web-reader: https://rust-lang.github.io/async-book/

## 第 3 步：查找教程
web-search: "Rust async await tutorial example"

## 第 4 步：实践
（创建小型 async 项目）

## 第 5 步：解决问题
web-search: "Rust async Send bounds error"

## 生成学习笔记
基于以上过程，总结：
- 核心概念
- 常用模式
- 注意事项
- 实战技巧
```

#### 模式 2：问题驱动

```markdown
目标：解决具体的编程问题

工作流：
┌─────────────────────────────────────┐
│ 1. web-search: 搜索问题             │
│    "[错误信息] solution"            │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 2. web-reader: 阅读相关文档         │
│    官方文档或高质量解答             │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 3. 实践：尝试解决方案               │
│    实施修复                         │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 4. 迭代：如果未解决，重复           │
│    调整搜索词，深入研究             │
└─────────────────────────────────────┘

最终输出：
- 问题根因分析
- 解决方案代码
- 预防措施
- 相关知识总结
```

**实际示例**：

```markdown
# 问题：React useEffect 无限循环

## 第 1 步：搜索问题
web-search: "React useEffect infinite loop dependency array"

## 第 2 步：阅读文档
web-reader: https://react.dev/reference/react/useEffect

## 第 3 步：实践
（修复 dependency array）

## 第 4 步：如果还有问题
web-search: "React useEffect object dependency"

## 生成问题总结
- 为什么会发生
- 如何正确使用 dependency array
- 常见模式和反模式
```

#### 模式 3：对比评估

```markdown
目标：技术选型或工具选择

工作流：
┌─────────────────────────────────────┐
│ 1. web-search: 搜索对比文章         │
│    "方案A vs 方案B comparison"      │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 2. web-reader: 深入了解各方案        │
│    读取各方案的官方文档             │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 3. web-search: 查找社区反馈         │
│    "方案A production experience"    │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 4. 分析：生成对比报告               │
│    多维度对比，给出建议             │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│ 5. 决策：人工选择                  │
│    基于报告，结合项目需求决策       │
└─────────────────────────────────────┘

最终输出：
- 详细对比表格
- 优缺点分析
- 使用场景建议
- 决策依据
```

### 7.3 高级技巧

#### 技巧 1：构建个人知识库

```markdown
定期使用 MCP 工具构建和维护知识库：

## 流程

### 1. 读取最新文档
web-reader: [重要文档 URL]

### 2. 提取关键信息
要求 LLM：
"请从这篇文档中提取：
1. 核心概念（10 个要点）
2. 最佳实践（5-7 条）
3. 常见陷阱（3-5 个）
4. 重要代码片段"

### 3. 存储到知识库
将提取的信息保存到：
- Notion/Obsidian 笔记
- Markdown 文件
- 个人 Wiki

### 4. 定期更新
每季度重新读取文档，更新知识库

## 知识库结构示例
knowledge-base/
├── languages/
│   ├── python/
│   │   ├── async-programming.md
│   │   ├── type-hints.md
│   │   └── testing.md
│   └── rust/
│       ├── ownership.md
│       └── async.md
├── frameworks/
│   ├── fastapi/
│   │   ├── authentication.md
│   │   └── dependency-injection.md
│   └── react/
│       ├── hooks.md
│       └── performance.md
└── patterns/
    ├── design-patterns.md
    └── best-practices.md
```

#### 技巧 2：自动化工作流

```markdown
创建自动化脚本，定期使用 MCP 工具：

## 1. 依赖更新监控
每周运行：
```python
# 使用 MCP 工具自动检查依赖
web-search: "[库名] latest version 2026"
web-reader: [库的 Release Notes]

# 生成更新报告
- 新版本特性
- Breaking Changes
- 升级建议
```

## 2. 安全漏洞扫描
每月运行：
```python
web-search: "[库名] security vulnerability 2026"

# 生成安全报告
- 已知漏洞
- 影响版本
- 修复版本
- 升级建议
```

## 3. 技术趋势跟踪
每季度运行：
```python
web-search: "[技术领域] trends 2026"

# 生成趋势报告
- 新兴技术
- 淘汰技术
- 最佳实践演进
```

## 4. 最佳实践更新
每半年运行：
```python
# 为核心技术栈查找最新最佳实践
for tech in ["FastAPI", "React", "PostgreSQL"]:
    web-search: f"{tech} best practices 2026"
    web-reader: [找到的权威文章]

# 更新团队文档
```
```

#### 技巧 3：团队协作增强

```markdown
使用 MCP 工具增强团队知识共享：

## 1. 共享研究结果
当团队成员使用 MCP 工具研究后：

**格式化分享模板**：
```markdown
# [主题] 研究总结

## 研究日期
2026-01-29

## 使用的资源
- web-search: "[查询词]"
- web-reader: [URL1], [URL2]

## 核心发现
1. ...
2. ...

## 推荐资源
- [文章标题](URL) - 推荐理由
- [文档](URL) - 推荐理由

## 行动建议
- ...
```

## 2. 维护团队常用链接列表
创建 `team-resources.md`：
```markdown
# 团队常用资源

## FastAPI
- 官方文档：https://fastapi.tiangolo.com/
- 最佳实践：[链接]
- 常见问题：[链接]

## React
- 官方文档：https://react.dev/
- ...
```

## 3. 创建内部知识库
定期将研究结果整合到内部 Wiki：
- 技术决策记录（ADR）
- 最佳实践指南
- 故障排除手册
- 代码审查清单

## 4. 定期分享会
每两周举行"技术发现分享会"：
- 分享使用 MCP 工具的发现
- 讨论新技术的应用
- 更新团队知识库
```

---

## 八、故障排除

本节介绍使用 MCP 工具时可能遇到的常见问题、解决方案和性能优化技巧。

### 8.1 常见问题

#### 问题 1：web-reader 无法访问

**症状**：
```
Error: Timeout fetching URL
Error: Access denied
Error: 404 Not Found
```

**可能原因**：
1. URL 不正确或已失效
2. 网站限制爬虫访问
3. 网络连接问题
4. 超时时间过短

**解决方案**：

```markdown
## 诊断步骤

### 1. 验证 URL
✅ 检查：
- URL 是否拼写正确
- 网站是否还在运行
- 是否需要特定的路径

示例：
❌ "https://github.com/Fission-AI/OpenSpec/blob/main"
✅ "https://github.com/Fission-AI/OpenSpec"

### 2. 检查网站可访问性
✅ 在浏览器中手动访问 URL
✅ 检查是否需要登录
✅ 检查是否有限制（如 Cloudflare）

### 3. 增加超时时间
```yaml
web-reader 参数调整：
  timeout: 20  # 默认
  timeout: 60  # 增加到 60 秒
```

### 4. 使用备选源
如果官方文档无法访问：
- 搜索镜像站点
- 查找 GitHub 仓库副本
- 使用文档的 PDF 版本

### 5. 检查网络环境
- VPN 设置
- 防火墙规则
- DNS 解析

## 预防措施
1. 优先使用稳定的官方 URL
2. 备份重要的文档到本地
3. 维护常用文档列表
```

#### 问题 2：web-search 结果过时

**症状**：
- 搜索结果都是几年前的文章
- 建议的库已不再维护
- 代码示例使用过时的 API

**解决方案**：

```markdown
## 确保时效性的策略

### 1. 搜索时明确指定年份
✅ 好的查询：
"[主题] best practices 2026"
"[框架] tutorial 2025"
"[语言] new features 2026"

❌ 差的查询：
"[主题] best practices"
"[框架] tutorial"

### 2. 验证搜索结果的日期
要求 LLM：
"请检查每个搜索结果的发布日期，
只使用 2025-2026 年的内容"

### 3. 限制搜索时间范围
如果工具支持，使用时间过滤：
```yaml
web-search 参数：
  date_range: "2025-01-01:2026-12-31"
```

### 4. 优先选择官方和权威来源
使用 allowed_domains 限制：
```yaml
allowed_domains:
  - official-site.com
  - docs.framework.com
```

### 5. 交叉验证信息
- 查看多个来源
- 检查文档的最后更新日期
- 确认示例代码版本
```

#### 问题 3：信息过载

**症状**：
- 搜索结果太多，难以筛选
- 文档太长，关键信息被淹没
- 信息质量参差不齐

**解决方案**：

```markdown
## 处理信息过载的策略

### 1. 使用更具体的查询
❌ 宽泛查询：
"React performance"

✅ 具体查询：
"React memo useCallback performance optimization 2026"

### 2. 限定搜索域名
```yaml
allowed_domains:
  - react.dev        # 仅官方文档
  - vercel.com       # 官方博客
```

### 3. 分步骤搜索
将大主题分解：
```
第 1 步："React rendering basics"
第 2 步："React memo usage"
第 3 步："React useCallback patterns"
第 4 步："React performance profiling"
```

### 4. 要求结构化输出
要求 LLM：
"请以表格形式总结：
- 核心概念（不超过 10 个）
- 最佳实践（5-7 条）
- 常见陷阱（3-5 个）"

### 5. 限制结果数量
```yaml
web-search 参数：
  head_limit: 5  # 只获取前 5 个结果
```

### 6. 聚焦特定部分
对于长文档：
✅ "请读取第 1-3 章"
✅ "请聚焦于'最佳实践'章节"
❌ "请读取整个文档"
```

#### 问题 4：低质量或错误信息

**症状**：
- 代码示例有错误
- 建议不符合最佳实践
- 信息相互矛盾

**解决方案**：

```markdown
## 确保信息质量的策略

### 1. 验证信息来源
✅ 优先信任：
- 官方文档
- 知名技术博客
- 受认可的技术网站

❌ 谨慎对待：
- 个人博客（无验证）
- 内容农场
- 日期不明的文章

### 2. 交叉验证
要求 LLM：
"请综合至少 3 个来源的信息，
指出它们之间的共识和分歧"

### 3. 查看原始文档
即使有搜索结果摘要，
也使用 web-reader 读取原文：
```markdown
1. web-search: 找到相关文档
2. web-reader: 读取完整原文
3. 验证摘要的准确性
```

### 4. 实验验证
对于关键技术：
```markdown
1. 使用 MCP 工具研究
2. 创建测试项目
3. 验证关键代码
4. 记录实验结果
```

### 5. 查看社区反馈
- GitHub Stars 和 Issues
- Stack Overflow 投票
- Reddit/HN 讨论
```

### 8.2 性能优化

#### 优化 1：减少调用次数

```markdown
## 批量操作 vs 多次调用

### ❌ 不好：多次单独调用
```
"读取文档 A"
"读取文档 B"
"读取文档 C"
"分析 A、B、C 的差异"
```

问题：
- 多次网络请求
- 累计延迟高
- 上下文分散

### ✅ 好：批量读取
```
"依次读取文档 A、B、C，
然后综合分析它们的核心差异，
生成一个对比表格"
```

优势：
- 单次请求
- LLM 可以综合信息
- 生成更好的结果

## 效果对比
| 方式 | 调用次数 | 总耗时 | 结果质量 |
|------|---------|--------|----------|
| 多次调用 | 3-4 次 | 30-60 秒 | ⭐⭐ 分散 |
| 批量调用 | 1 次 | 10-15 秒 | ⭐⭐⭐ 综合 |
```

#### 优化 2：使用缓存

```markdown
## 缓存常用文档

### 策略 1：首次完整读取
第一次：
"读取完整的 FastAPI 官方文档"

### 策略 2：后续引用
后续对话：
"基于我们之前读取的 FastAPI 文档，
请回答..."

### 策略 3：本地缓存
将重要文档保存到本地：
```markdown
# 保存常用文档
docs-cache/
├── fastapi-official.md
├── react-official.md
└── postgresql-reference.md
```

引用本地文档：
"请读取 ./docs-cache/fastapi-official.md，
然后解释依赖注入的工作原理"

## 缓存价值
- 节省时间（无需重新获取）
- 离线可用
- 版本固定
- 快速检索
```

#### 优化 3：精准查询

```markdown
## 优化搜索查询

### ❌ 宽泛查询
```
"Python programming"
"React tutorial"
"Best practices"
```

问题：
- 结果过多
- 信息不相关
- 需要大量筛选

### ✅ 精准查询
```
"Python async/await error handling patterns 2026"
"React Server Components best practices 2026"
"FastAPI JWT authentication production checklist"
```

优势：
- 结果精准
- 信息相关
- 质量更高

## 构建精准查询的公式

**基础公式**：
```
[技术/框架] + [具体主题] + [具体问题] + [年份]
```

**示例**：
1. "FastAPI + dependency injection + testing + 2026"
2. "React + useLayoutEffect + vs useEffect + 2026"
3. "PostgreSQL + query optimization + join + 2026"

**高级技巧**：
- 使用引号精确匹配："error handling"
- 使用排除词：Python -tutorial（排除教程）
- 使用 OR：FastAPI OR Flask
- 使用特定术语："production ready"
```

#### 优化 4：优先级排序

```markdown
## 按优先级使用 MCP 工具

### 高优先级（直接收益）
1. **官方文档（web-reader）**
   - 最准确、最权威
   - 完整的示例代码
   - 及时的更新

2. **最新官方博客（web-reader）**
   - 新特性介绍
   - 最佳实践更新
   - 官方推荐用法

### 中优先级（补充信息）
3. **知名技术博客（web-search）**
   - 实战经验分享
   - 深度技术分析
   - 验证：查看作者背景

4. **GitHub 讨论和 Issues（web-search）**
   - 实际问题反馈
   - 社区解决方案
   - 验证：查看点赞数

### 低优先级（谨慎使用）
5. **个人博客（web-search）**
   - 个人经验和观点
   - 可能不准确
   - 必须：交叉验证

6. **内容农场（避免）**
   - 质量低
   - 可能过时
   - 避免：明显的 SEO 内容
```

---

## 九、工具生态

MCP 拥有丰富的工具生态系统。本节介绍官方工具、社区工具以及如何创建自定义工具。

### 9.1 官方工具

以下是 MCP 官方维护的核心工具：

| 工具名称 | 功能描述 | 典型用途 |
|---------|---------|---------|
| **web-reader** | 读取和解析网页 | 学习文档、API 参考、技术规格 |
| **web-search** | 网络搜索 | 发现最佳实践、查找解决方案 |
| **filesystem** | 文件系统操作 | 读写项目文件、分析代码 |
| **git** | Git 版本控制 | 查看历史、代码审查 |
| **database** | 数据库操作 | 查询数据、验证 SQL |

**官方工具的优势**：
- ✅ 稳定可靠
- ✅ 持续维护
- ✅ 完整文档
- ✅ 社区支持

### 9.2 社区工具

MCP 社区贡献了大量工具，涵盖各种领域：

#### 开发工具

```yaml
API 集成:
  - GitHub API: 操作仓库、Issues、PR
  - GitLab API: GitLab 集成
  - Stripe API: 支付集成
  - Slack API: 团队协作
  - Jira API: 项目管理

CI/CD:
  - Docker: 容器操作
  - Kubernetes: K8s 集成
  - GitHub Actions: CI/CD 工作流
  - Jenkins: 构建自动化
```

#### 数据工具

```yaml
数据处理:
  - CSV/Excel: 表格操作
  - JSON/XML: 数据格式转换
  - Pandas: 数据分析
  - Plotly: 数据可视化

数据库:
  - PostgreSQL: Pg 操作
  - MongoDB: 文档数据库
  - Redis: 缓存操作
  - Elasticsearch: 搜索引擎
```

#### 监控和日志

```yaml
监控:
  - Prometheus: 指标监控
  - Grafana: 可视化
  - Datadog: APM 监控
  - Sentry: 错误追踪

日志:
  - ELK Stack: 日志分析
  - CloudWatch: AWS 日志
  - Splunk: 企业日志
```

**社区工具资源**：
- MCP 工具目录：[待添加具体 URL]
- GitHub 搜索：`tag:mcp-server`
- 社区论坛：[待添加具体 URL]

### 9.3 创建自定义工具

创建自定义 MCP 工具可以扩展 LLM 的能力，满足特定需求。

#### 步骤 1：设计工具接口

```yaml
# 工具设计规范
name: "my-custom-tool"
description: "工具功能的简短描述"
version: "1.0.0"

# 参数定义
parameters:
  param1:
    type: string
    required: true
    description: 参数1的说明

  param2:
    type: integer
    required: false
    default: 10
    description: 参数2的说明

# 输出定义
returns:
  type: object
  description: 返回结果说明
```

**设计原则**：
1. **单一职责**：一个工具做一件事
2. **清晰的命名**：使用描述性名称
3. **合理的参数**：必需和可选参数明确
4. **错误处理**：定义可能的错误情况

#### 步骤 2：实现工具逻辑

```python
# custom_tool.py
from mcp import Server, types
import json

server = Server("my-custom-tool")

@server.call_tool()
async def my_custom_tool(
    param1: str,
    param2: int = 10
) -> list[types.TextContent]:
    """
    自定义工具的实现

    Args:
        param1: 必需参数
        param2: 可选参数，默认为 10

    Returns:
        工具执行结果
    """

    try:
        # 1. 验证输入
        if not param1:
            raise ValueError("param1 不能为空")

        if param2 < 1 or param2 > 100:
            raise ValueError("param2 必须在 1-100 之间")

        # 2. 执行核心逻辑
        result = await perform_operation(param1, param2)

        # 3. 格式化输出
        formatted_result = {
            "status": "success",
            "data": result,
            "metadata": {
                "param1": param1,
                "param2": param2
            }
        }

        # 4. 返回结果
        return [
            types.TextContent(
                type="text",
                text=json.dumps(formatted_result, indent=2)
            )
        ]

    except Exception as e:
        # 错误处理
        error_result = {
            "status": "error",
            "error": str(e),
            "error_type": type(e).__name__
        }

        return [
            types.TextContent(
                type="text",
                text=json.dumps(error_result, indent=2)
            )
        ]

async def perform_operation(param1: str, param2: int) -> dict:
    """
    执行实际的操作逻辑
    """
    # 这里实现具体的业务逻辑
    # 例如：调用外部 API、查询数据库、处理数据等

    return {
        "result": f"处理结果：{param1} x {param2}",
        "items": [f"item_{i}" for i in range(param2)]
    }

# 启动服务器
if __name__ == "__main__":
    server.run()
```

#### 步骤 3：配置和注册

```json
// mcp-config.json
{
  "mcpServers": {
    "my-custom-tool": {
      "command": "python",
      "args": [
        "-m",
        "my_mcp_tools.custom_tool"
      ],
      "env": {
        "API_KEY": "your-api-key",
        "API_ENDPOINT": "https://api.example.com",
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

#### 步骤 4：测试和使用

```markdown
# 测试自定义工具

请使用 my-custom-tool 工具：
- param1: "测试数据"
- param2: 5

然后解析结果并总结。
```

#### 最佳实践

```yaml
开发最佳实践:
  代码质量:
    - 遵循语言规范
    - 编写清晰的文档字符串
    - 添加适当的错误处理
    - 编写单元测试

  性能优化:
    - 实现超时机制
    - 添加缓存（如适用）
    - 优化资源使用
    - 并发处理（如适用）

  安全考虑:
    - 验证所有输入
    - 不暴露敏感信息
    - 实施访问控制
    - 记录审计日志

  文档:
    - 清晰的工具描述
    - 详细的参数说明
    - 返回值格式
    - 使用示例
```

**示例：完整的自定义工具**

```python
# github_repo_analyzer.py
"""
GitHub 仓库分析工具

分析 GitHub 仓库的活跃度、质量等指标
"""

from mcp import Server, types
import httpx
import json
from datetime import datetime, timedelta

server = Server("github-repo-analyzer")

@server.call_tool()
async def analyze_github_repo(
    owner: str,
    repo: str,
    metrics: str = "all"
) -> list[types.TextContent]:
    """
    分析 GitHub 仓库

    Args:
        owner: 仓库所有者
        repo: 仓库名称
        metrics: 要分析的指标（all/activity/quality）

    Returns:
        仓库分析报告
    """

    try:
        # 获取仓库数据
        async with httpx.AsyncClient() as client:
            # 仓库基本信息
            repo_url = f"https://api.github.com/repos/{owner}/{repo}"
            response = await client.get(repo_url)
            response.raise_for_status()
            repo_data = response.json()

            # 获取最近的提交
            commits_url = f"{repo_url}/commits"
            commits_response = await client.get(
                commits_url,
                params={"per_page": 30}
            )
            commits_response.raise_for_status()
            commits_data = commits_response.json()

            # 获取最近的 Issues
            issues_url = f"{repo_url}/issues"
            issues_response = await client.get(
                issues_url,
                params={
                    "state": "all",
                    "per_page": 30,
                    "sort": "updated"
                }
            )
            issues_response.raise_for_status()
            issues_data = issues_response.json()

        # 分析数据
        analysis = analyze_data(repo_data, commits_data, issues_data)

        # 生成报告
        report = generate_report(analysis, metrics)

        return [
            types.TextContent(
                type="text",
                text=json.dumps(report, indent=2, ensure_ascii=False)
            )
        ]

    except Exception as e:
        return [
            types.TextContent(
                type="text",
                text=json.dumps({
                    "status": "error",
                    "error": str(e)
                }, indent=2)
            )
        ]

def analyze_data(repo_data, commits_data, issues_data):
    """分析仓库数据"""

    # 活跃度分析
    recent_commits = commits_data[:30]
    now = datetime.now()

    commits_by_period = {
        "1_day": 0,
        "1_week": 0,
        "1_month": 0
    }

    for commit in recent_commits:
        commit_date = datetime.fromisoformat(
            commit["commit"]["author"]["date"].replace("Z", "+00:00")
        )

        if commit_date > now - timedelta(days=1):
            commits_by_period["1_day"] += 1
        if commit_date > now - timedelta(weeks=1):
            commits_by_period["1_week"] += 1
        if commit_date > now - timedelta(days=30):
            commits_by_period["1_month"] += 1

    # 质量指标
    open_issues = [i for i in issues_data if i["state"] == "open"]
    closed_issues = [i for i in issues_data if i["state"] == "closed"]

    return {
        "activity": commits_by_period,
        "quality": {
            "open_issues": len(open_issues),
            "closed_issues": len(closed_issues),
            "stars": repo_data["stargazers_count"],
            "forks": repo_data["forks_count"]
        },
        "metadata": {
            "name": repo_data["name"],
            "description": repo_data["description"],
            "language": repo_data["language"],
            "updated_at": repo_data["updated_at"]
        }
    }

def generate_report(analysis, metrics):
    """生成分析报告"""

    report = {
        "repository": analysis["metadata"],
        "summary": {}
    }

    if metrics in ["all", "activity"]:
        report["activity"] = analysis["activity"]
        report["summary"]["activity_level"] = calculate_activity_level(
            analysis["activity"]
        )

    if metrics in ["all", "quality"]:
        report["quality"] = analysis["quality"]
        report["summary"]["quality_score"] = calculate_quality_score(
            analysis["quality"]
        )

    return report

def calculate_activity_level(activity):
    """计算活跃度等级"""
    if activity["1_day"] >= 5:
        return "非常活跃"
    elif activity["1_week"] >= 10:
        return "活跃"
    elif activity["1_month"] >= 20:
        return "中等活跃"
    else:
        return "不太活跃"

def calculate_quality_score(quality):
    """计算质量分数"""
    score = 0

    # Stars
    if quality["stars"] > 10000:
        score += 5
    elif quality["stars"] > 1000:
        score += 3
    elif quality["stars"] > 100:
        score += 1

    # Forks
    if quality["forks"] > 1000:
        score += 5
    elif quality["forks"] > 100:
        score += 3
    elif quality["forks"] > 10:
        score += 1

    # Issue ratio
    total = quality["open_issues"] + quality["closed_issues"]
    if total > 0:
        ratio = quality["closed_issues"] / total
        if ratio > 0.8:
            score += 5
        elif ratio > 0.6:
            score += 3
        elif ratio > 0.4:
            score += 1

    return f"{score}/15"

if __name__ == "__main__":
    server.run()
```

---

## 十、总结

### 10.1 核心要点

通过本指南，我们深入探讨了 MCP 工具的使用方法和最佳实践。以下是核心要点回顾：

#### MCP 工具扩展 LLM 能力

```yaml
突破限制:
  时效性:
    - web-search: 访问最新信息
    - web-reader: 读取最新文档

  上下文:
    - filesystem: 理解项目结构
    - git: 查看历史和变更

  执行:
    - 运行代码和测试
    - 调用外部 API
    - 操作数据库
```

#### 两大核心工具

**web-reader**：
- ✅ 读取和解析网页内容
- ✅ 支持 Markdown 格式输出
- ✅ 适合学习文档、API 参考
- ✅ 信息准确、权威

**web-search**：
- ✅ 搜索最新信息
- ✅ 发现最佳实践
- ✅ 找到解决方案
- ✅ 了解社区反馈

#### 组合使用更强大

```markdown
研究工作流：
1. web-search: 广泛搜索，发现资源
2. web-reader: 深入阅读权威文档
3. web-search: 查找实际示例
4. 实践：动手验证
5. web-search: 解决遇到的问题

价值：
- 系统化学习
- 深度理解
- 实际应用
```

### 10.2 最佳实践总结

#### 使用原则

```markdown
✅ 推荐做法：

1. **明确使用目的**
   - 知道要解决什么问题
   - 选择合适的工具
   - 制定清晰的查询策略

2. **验证信息准确性**
   - 交叉参考多个来源
   - 优先信任官方文档
   - 实验验证关键信息

3. **交叉参考多个来源**
   - 官方文档 + 社区实践
   - 多个来源的对比验证
   - 综合不同观点

4. **记录信息来源**
   - 注明参考的 URL
   - 记录查询日期
   - 标记信息可信度

5. **优化调用成本**
   - 批量读取相关内容
   - 缓存常用文档
   - 使用精准查询
```

#### 避免的陷阱

```markdown
❌ 常见错误：

1. **过度依赖工具**
   - 不要盲目信任所有结果
   - 保留技术判断力
   - 理解而非复制

2. **忽视信息时效性**
   - 检查文档日期
   - 搜索时加上年份
   - 优先使用最新信息

3. **单一来源依赖**
   - 不要只读一篇文章
   - 多个来源对比
   - 验证关键信息

4. **低效的使用方式**
   - 避免重复调用
   - 批量处理相关任务
   - 优先直接 URL 而非搜索

5. **忽视安全和隐私**
   - 不暴露敏感信息
   - 检查 URL 安全性
   - 遵守网站条款
```

### 10.3 下一步

恭喜您完成了 MCP 工具使用指南的学习！以下是继续提升的建议：

#### 立即实践

```markdown
1. **在实际项目中使用**
   - 下次遇到问题时，使用 web-search 搜索解决方案
   - 学习新技术时，使用 web-reader 阅读官方文档
   - 将 MCP 工具集成到日常工作流

2. **构建个人知识库**
   - 使用 MCP 工具研究核心技术栈
   - 提取关键信息并整理成笔记
   - 定期更新知识库

3. **分享经验**
   - 与团队分享使用 MCP 工具的心得
   - 创建常用的查询模板
   - 维护团队资源列表
```

#### 深入学习

```markdown
1. **阅读下一章**
   - 05-workflows.md：学习完整的工作流案例
   - 了解端到端的 LLM 编程实践

2. **探索更多 MCP 工具**
   - 查看官方工具目录
   - 发现社区贡献的工具
   - 尝试创建自定义工具

3. **研究高级主题**
   - Agentic 工作流
   - 多模型策略
   - 工具链集成
```

#### 持续改进

```markdown
1. **建立使用习惯**
   - 遇到问题时，优先使用 MCP 工具
   - 定期使用 web-search 跟踪技术趋势
   - 维护常用文档列表

2. **优化工作流**
   - 记录有效的查询模式
   - 总结最佳实践
   - 创建个人模板

3. **关注生态发展**
   - MCP 协议的更新
   - 新工具的发布
   - 社区最佳实践
```

---

## 快速参考

### web-reader 快速命令

```markdown
# 基本用法
"使用 web-reader 读取 [URL]"

# 指定格式
"使用 web-reader 读取 [URL]，返回 Markdown 格式"

# 批量读取
"依次读取 [URL1]、[URL2]、[URL3]，然后综合分析"

# 聚焦部分
"读取 [URL]，聚焦于'[特定主题]'章节"
```

### web-search 快速命令

```markdown
# 基本用法
"搜索 [查询词]"

# 精准搜索
"搜索 [技术] [具体主题] [年份]"

# 限定域名
"搜索 [查询]，仅查看 example.com"

# 问题解决
"搜索 [错误信息] solution"
```

### 组合使用模式

```markdown
# 研究模式
1. web-search: "[主题] overview"
2. web-reader: [官方文档 URL]
3. web-search: "[主题] examples"
4. 综合总结

# 问题解决模式
1. web-search: "[错误] solution"
2. web-reader: [相关文档]
3. web-search: "[错误] fix example"
4. 生成解决方案
```

---

**恭喜！您已完成 MCP 工具使用指南的学习。**

现在您已经掌握了：
- ✅ MCP 工具的核心功能
- ✅ web-reader 和 web-search 的使用方法
- ✅ 实际应用场景和工作流
- ✅ 最佳实践和优化技巧
- ✅ 如何创建自定义工具

**下一步**：阅读 **05-workflows.md**，学习完整的 LLM 编程工作流案例！

---

**资源链接**：

- MCP 官方文档：[待添加]
- MCP 工具目录：[待添加]
- 社区论坛：[待添加]
- 示例项目：[待添加]
