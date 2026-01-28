# Spec Kit 研究报告

**研究日期**: 2026-01-28
**研究来源**: https://github.com/github/spec-kit
**研究方法**: web-reader 工具读取 GitHub 仓库文档
**目的**: 研究 Spec Kit 的规格模板和文档结构，理解 GitHub 的规格编写最佳实践

---

## 执行摘要

Spec Kit 是 GitHub 团队开发的一个开源工具包，旨在帮助开发者采用 **Spec-Driven Development (SpecDD)** 方法论。它提供了一套完整的模板、脚本和 AI 代理集成，使开发者能够专注于产品场景和可预测的结果，而不是从头开始编写每一段代码。

**核心发现**:
- Spec Kit 提供了结构化的规格开发工作流
- 包含 4 个核心模板文件（spec、plan、tasks、constitution）
- 支持多种 AI 编程代理（Claude、Gemini、Copilot 等）
- 强调"规格优先"的开发理念
- 提供可执行的规格（executable specifications）

---

## 一、Spec Kit 概述

### 1.1 项目定位

**目标**: 构建高质量软件更快
**方法**: 规格驱动开发（Spec-Driven Development）
**核心理念**: 规格不应只是临时脚手架，而应成为可执行的工作产物，直接生成实现而非仅仅指导实现

### 1.2 核心哲学

Spec Kit 的 SpecDD 方法论强调：

1. **意图驱动开发（Intent-driven development）**
   - 规格定义"what"（做什么）在"how"（如何做）之前
   - 从用户需求和业务价值出发

2. **丰富的规格创建（Rich specification creation）**
   - 使用护栏和组织原则创建详细规格
   - 避免模糊不清的需求

3. **多步细化（Multi-step refinement）**
   - 不依赖一次性的代码生成
   - 通过多个步骤逐步细化需求

4. **依赖 AI 模型能力（Heavy reliance on AI）**
   - 充分利用先进的 AI 模型进行规格解释
   - AI 代理负责从规格生成实现

### 1.3 开发阶段

| 阶段 | 类型 | 重点 | 关键活动 |
|------|------|------|----------|
| **0-to-1 开发** | Greenfield | 从零生成 | 从高层需求开始 → 生成规格 → 规划实现步骤 → 构建生产就绪应用 |
| **创造性探索** | 探索性 | 并行实现 | 探索多种解决方案 → 支持多技术栈 → 实验性 UX 模式 |
| **迭代增强** | Brownfield | 现代化 | 迭代添加功能 → 现代化遗留系统 → 适应流程 |

---

## 二、模板系统分析

### 2.1 核心模板结构

Spec Kit 提供了 4 个核心模板文件：

```
.specify/
├── templates/
│   ├── spec-template.md       # 功能规格模板
│   ├── plan-template.md       # 实现计划模板
│   ├── tasks-template.md      # 任务分解模板
│   └── CLAUDE-template.md     # Claude 配置模板
```

### 2.2 Spec Template（spec-template.md）

**用途**: 定义功能需求和用户故事

**关键组成部分**:

#### 1. 元数据（Metadata）
```markdown
# Feature Specification: [FEATURE NAME]
**Feature Branch**: `[###-feature-name]`
**Created**: [DATE]
**Status**: Draft
**Input**: User description
```

#### 2. 用户场景和测试（User Scenarios & Testing）- **强制性**

每个用户故事包含：
- **Priority**: P1（最高）、P2、P3（最低）
- **Description**: 用户旅程的简洁语言描述
- **Why this priority**: 解释价值和优先级理由
- **Independent Test**: 如何独立测试此故事
- **Acceptance Scenarios**: 使用 Given-When-Then 格式的验收场景

**示例结构**:
```markdown
### User Story 1 - [Brief Title] (Priority: P1)
[Describe this user journey in plain language]
**Why this priority**: [Explain the value]
**Independent Test**: [How to test independently]
**Acceptance Scenarios**:
1. **Given** [initial state], **When** [action], **Then** [expected outcome]
2. **Given** [initial state], **When** [action], **Then** [expected outcome]
```

#### 3. 功能需求（Functional Requirements）- **强制性**

格式：
```markdown
- **FR-001**: System MUST [specific capability]
- **FR-002**: System MUST [specific capability]
```

**特别标注**: 对于未明确的需求，使用 `[NEEDS CLARIFICATION: ...]` 标记

#### 4. 关键实体（Key Entities）- 可选

如果功能涉及数据：
```markdown
- **[Entity 1]**: [What it represents, key attributes]
- **[Entity 2]**: [What it represents, relationships]
```

#### 5. 成功标准（Success Criteria）- **强制性**

可衡量的结果：
```markdown
### Measurable Outcomes
- **SC-001**: [Measurable metric]
- **SC-002**: [Measurable metric]
```

**关键特点**:
- 强制性部分：用户场景、功能需求、成功标准
- 使用 `[NEEDS CLARIFICATION]` 标记不清晰的需求
- 每个用户故事都有优先级（P1/P2/P3）
- 强调独立可测试性（Independent Test）

### 2.3 Plan Template（plan-template.md）

**用途**: 创建技术实现计划

**关键组成部分**:

#### 1. 摘要（Summary）
```markdown
## Summary
[Extract from feature spec: primary requirement + technical approach]
```

#### 2. 技术上下文（Technical Context）

**必填字段**:
```markdown
**Language/Version**: [e.g., Python 3.11 or NEEDS CLARIFICATION]
**Primary Dependencies**: [e.g., FastAPI or NEEDS CLARIFICATION]
**Storage**: [if applicable, e.g., PostgreSQL or N/A]
**Testing**: [e.g., pytest or NEEDS CLARIFICATION]
**Target Platform**: [e.g., Linux server or NEEDS CLARIFICATION]
**Project Type**: [single/web/mobile - determines source structure]
**Performance Goals**: [domain-specific or NEEDS CLARIFICATION]
**Constraints**: [domain-specific or NEEDS CLARIFICATION]
**Scale/Scope**: [domain-specific or NEEDS CLARIFICATION]
```

**特点**: 使用 `NEEDS CLARIFICATION` 标记未明确的技术决策

#### 3. 宪法检查（Constitution Check）

```markdown
## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*
[Gates determined based on constitution file]
```

**作用**: 确保技术方案符合项目宪法的约束

#### 4. 项目结构（Project Structure）

**文档结构**:
```text
specs/[###-feature]/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
└── tasks.md             # Phase 2 output (by /speckit.tasks)
```

**源代码结构** - 三种选项：

**选项 1: 单个项目（默认）**
```text
src/
├── models/
├── services/
├── cli/
└── lib/
tests/
├── contract/
├── integration/
└── unit/
```

**选项 2: Web 应用（当检测到 frontend + backend）**
```text
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/
```

**选项 3: 移动端 + API（当检测到 iOS/Android）**
```text
api/
└── [same as backend above]
ios/ or android/
└── [platform-specific structure]
```

#### 5. 复杂度追踪（Complexity Tracking）

仅在宪法检查有违规时填写：
```markdown
| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
```

**关键特点**:
- 强制性的技术决策字段，未明确的标记为 `NEEDS CLARIFICATION`
- 根据项目类型（single/web/mobile）自动选择结构
- 宪法检查作为门禁（GATE）
- 复杂度追踪要求证明违规的必要性

### 2.4 Tasks Template（tasks-template.md）

**用途**: 生成可执行的任务列表

**关键组成部分**:

#### 1. 任务格式规范

```markdown
## Format: `[ID] [P?] [Story] Description`
```

- **[P]**: 可并行运行（不同文件，无依赖）
- **[Story]**: 所属用户故事（US1、US2、US3）
- 包含精确文件路径

#### 2. 路径约定

```markdown
## Path Conventions
- **Single project**: `src/`, `tests/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` or `android/src/`
```

#### 3. 阶段组织（Phase Organization）

**Phase 1: Setup（共享基础设施）**
- 目的：项目初始化和基本结构
- 无依赖，可立即开始

**Phase 2: Foundational（阻塞性先决条件）**
- 目的：核心基础设施，必须在任何用户故事之前完成
- ⚠️ **关键**: 此阶段完成前，用户故事工作无法开始
- 示例：数据库架构、认证框架、API 路由、基础模型

**Phase 3+: User Stories（按优先级）**
- 每个用户故事一个阶段
- 每个故事包含：
  - 目标（Goal）
  - 独立测试方法（Independent Test）
  - 测试任务（可选，使用 TDD）
  - 实现任务
  - 检查点（Checkpoint）

**Final Phase: Polish & Cross-Cutting Concerns**
- 文档更新
- 代码清理
- 性能优化
- 安全加固

#### 4. 依赖和执行顺序

```markdown
### Phase Dependencies
- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational
- User stories can then proceed in parallel (if staffed)
- Or sequentially in priority order (P1 → P2 → P3)
```

#### 5. 并行机会

```markdown
### Parallel Opportunities
- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel
- Once Foundational completes, all user stories can start in parallel
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
```

#### 6. 实现策略

**MVP First（仅用户故事 1）**
1. 完成 Setup + Foundational
2. 完成用户故事 1（P1）
3. **停止并验证**: 独立测试用户故事 1
4. 部署/演示（如果就绪）

**增量交付**
1. Setup + Foundational → 基础就绪
2. 添加用户故事 1 → 独立测试 → 部署/演示（MVP！）
3. 添加用户故事 2 → 独立测试 → 部署/演示
4. 每个故事独立增加价值而不破坏之前的故事

**并行团队策略**
1. 团队共同完成 Setup + Foundational
2. Foundational 完成后：
   - 开发者 A: 用户故事 1
   - 开发者 B: 用户故事 2
   - 开发者 C: 用户故事 3

**关键特点**:
- 任务按用户故事分组，支持独立实现和测试
- 明确标记并行任务 `[P]`
- 基础阶段（Foundational）是所有用户故事的阻塞依赖
- 支持多种实现策略（MVP First、增量交付、并行团队）
- 检查点（Checkpoint）验证每个故事的独立功能

---

## 三、工作流和命令

### 3.1 Specify CLI

**安装方法**:

#### 持久安装（推荐）
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

#### 一次性使用
```bash
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME>
```

**主要命令**:

| 命令 | 描述 |
|------|------|
| `specify init <name>` | 初始化新项目 |
| `specify check` | 检查已安装工具 |

**`specify init` 参数**:

| 参数 | 类型 | 描述 |
|------|------|------|
| `<project-name>` | 参数 | 项目目录名称 |
| `--ai` | 选项 | AI 助手：claude, gemini, copilot, cursor-agent, qwen 等 |
| `--script` | 选项 | 脚本变体：sh (bash/zsh) 或 ps (PowerShell) |
| `--here` | 标志 | 在当前目录初始化 |
| `--force` | 标志 | 强制合并，跳过确认 |
| `--no-git` | 标志 | 跳过 git 仓库初始化 |
| `--debug` | 标志 | 启用详细调试输出 |

### 3.2 核心斜杠命令（Slash Commands）

**必需命令**（核心工作流）:

| 命令 | 用途 | 何时使用 |
|------|------|----------|
| `/speckit.constitution` | 创建项目治理原则和开发指南 | 最开始，建立项目基础 |
| `/speckit.specify` | 定义要构建什么（需求和用户故事） | 宪法建立后，描述功能 |
| `/speckit.plan` | 创建技术实现计划 | 规格明确后，选择技术栈 |
| `/speckit.tasks` | 生成可执行的任务列表 | 计划验证后，分解任务 |
| `/speckit.implement` | 执行所有任务构建功能 | 任务准备就绪后，实现 |

**可选命令**（质量增强）:

| 命令 | 用途 | 何时使用 |
|------|------|----------|
| `/speckit.clarify` | 澄清规格不明确的部分 | `/speckit.plan` 之前推荐 |
| `/speckit.analyze` | 跨工件一致性和覆盖率分析 | `/speckit.tasks` 之后，`/speckit.implement` 之前 |
| `/speckit.checklist` | 生成质量检查清单（"英语的单元测试"） | 任何阶段验证需求完整性 |

### 3.3 完整工作流程

#### **STEP 1**: 建立项目原则

```bash
/speckit.constitution Create principles focused on code quality, testing standards, user experience consistency, and performance requirements
```

**输出**: `.specify/memory/constitution.md`

#### **STEP 2**: 创建项目规格

```bash
/speckit.specify Build an application that can help me organize my photos...
```

**重点**: 明确描述"what"和"why"，**不要关注技术栈**

**输出**:
- 新分支：`###-feature-name`
- 规格文件：`specs/###-feature-name/spec.md`

#### **STEP 3**: 功能规格澄清（必需，在规划前）

**推荐顺序**:
1. 使用 `/speckit.clarify`（结构化）- 序列化、基于覆盖率的提问
2. 可选：自由形式的细化（如果仍有模糊之处）

**验证**:
```bash
Read the review and acceptance checklist, and check off each item
```

**重要**: 不要将 AI 的第一次尝试视为最终版本

#### **STEP 4**: 生成计划

```bash
/speckit.plan The application uses Vite with minimal number of libraries...
```

**输入**: 技术栈和架构选择

**输出**:
- `specs/###-feature-name/plan.md`
- `specs/###-feature-name/research.md`
- `specs/###-feature-name/data-model.md`
- `specs/###-feature-name/quickstart.md`
- `specs/###-feature-name/contracts/`

#### **STEP 5**: 验证计划

```bash
Now audit the implementation plan and implementation detail files...
```

**目的**: 避免遗漏和过度设计

**提示**: 检查是否有过度设计的组件（AI 可能过度热衷）

#### **STEP 6**: 生成任务分解

```bash
/speckit.tasks
```

**输出**: `specs/###-feature-name/tasks.md`

**特点**:
- 按用户故事组织
- 标记并行任务 `[P]`
- 管理依赖关系
- 支持检查点验证

#### **STEP 7**: 实现

```bash
/speckit.implement
```

**执行**:
- 验证前置条件（constitution, spec, plan, tasks）
- 按正确顺序执行任务
- 遵循 TDD 方法
- 处理错误并提供进度更新

---

## 四、与 OpenSpec 的对比

| 维度 | Spec Kit (GitHub) | OpenSpec (Fission-AI) |
|------|-------------------|----------------------|
| **核心理念** | SpecDD - 规格变为可执行 | SpecDD - 规格作为单一真相来源 |
| **工作流命令** | `/speckit.*` 系列（5个核心命令） | `/opsx:*` 系列（new, ff, apply, archive） |
| **模板数量** | 4个（spec, plan, tasks, CLAUDE） | 多个（spec.md + 文档文件） |
| **用户故事** | 显式结构（P1/P2/P3 + Independent Test） | 隐含在需求中 |
| **任务组织** | 按用户故事分阶段 | 基于任务类型和优先级 |
| **并行支持** | 显式标记 `[P]` | 通过分支和工作流 |
| **技术决策** | plan.md 集中管理 | research.md 和 data-model.md |
| **AI 代理支持** | 19+ 种（Claude, Gemini, Copilot...） | 主要针对 Claude |
| **宪法文件** | `.specify/memory/constitution.md` | 未明确提及 |
| **澄清阶段** | `/speckit.clarify` 专用命令 | 通过迭代和 feedback |

**共同点**:
- 都强调"规格优先"（Spec First）
- 都支持渐进式细化
- 都依赖 AI 能力
- 都提供模板和脚本

**差异点**:
- Spec Kit 更强调**工作流自动化**和**AI 代理集成**
- OpenSpec 更强调**规格作为真相来源**和**变更管理**
- Spec Kit 提供更**结构化的任务分解**（按用户故事）
- OpenSpec 提供更**灵活的分支管理**和**Delta Specs**

---

## 五、最佳实践和模式

### 5.1 规格编写模式

#### 1. 用户故事结构

✅ **推荐做法**:
```markdown
### User Story 1 - [Brief Title] (Priority: P1)
[Describe in plain language]
**Why this priority**: [Clear value justification]
**Independent Test**: [Specific test method]
**Acceptance Scenarios**:
1. **Given** [state], **When** [action], **Then** [outcome]
```

❌ **避免**:
- 模糊的描述
- 缺少优先级
- 没有独立测试方法

#### 2. 需求明确性

✅ **推荐做法**:
```markdown
- **FR-001**: System MUST allow users to create accounts
- **FR-006**: System MUST authenticate via [NEEDS CLARIFICATION: method?]
```

❌ **避免**:
- 未标记不清晰的需求
- 缺少 NEEDS CLARIFICATION 标记

#### 3. 技术决策追踪

✅ **推荐做法**:
```markdown
**Language/Version**: Python 3.11 or NEEDS CLARIFICATION
**Storage**: PostgreSQL or NEEDS CLARIFICATION
```

❌ **避免**:
- 留白不填
- 使用占位符但不标记需要澄清

### 5.2 任务分解模式

#### 1. 并行任务标记

✅ **推荐做法**:
```markdown
- [ ] T010 [P] [US1] Create Entity1 model
- [ ] T011 [P] [US1] Create Entity2 model
```

**原则**: 不同文件、无依赖

#### 2. 依赖关系管理

✅ **推荐做法**:
```markdown
- [ ] T012 [US1] Implement Service (depends on T010, T011)
```

❌ **避免**:
- 隐式依赖
- 未在任务描述中说明依赖

#### 3. 检查点验证

✅ **推荐做法**:
```markdown
**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently
```

### 5.3 工作流最佳实践

#### 1. 澄清优先

**推荐流程**:
1. 创建规格（`/speckit.specify`）
2. **澄清**（`/speckit.clarify`）← 在计划前！
3. 验证清单（Review & Acceptance Checklist）
4. 创建计划（`/speckit.plan`）

#### 2. MVP 优先

**推荐策略**:
1. 完成 Setup + Foundational
2. **仅**完成用户故事 1（P1）
3. 停止并独立验证
4. 部署/演示
5. 然后添加用户故事 2（P2）

#### 3. 避免过度设计

**推荐做法**:
- 在实现前要求 AI 解释每个组件的理由
- 对照宪法检查是否有不必要的复杂性
- 使用 Complexity Tracking 表记录任何违规

---

## 六、关键发现和洞察

### 6.1 结构化方法的价值

Spec Kit 提供了高度结构化的方法：

1. **强制性部分**: spec、plan、tasks 模板都有明确标记为"强制性"的部分
2. **标记系统**: `[NEEDS CLARIFICATION]`、`[P]`、`(Priority: P1/P2/P3)` 等
3. **门禁机制**: Constitution Check、Checkpoint 验证

### 6.2 用户故事为中心

与 OpenSpec 不同，Spec Kit 明确以用户故事为核心：

1. **规格模板**: 每个用户故事都有独立部分
2. **任务模板**: 任务按用户故事分组（Phase 3, 4, 5...）
3. **独立可测试**: 每个故事都有"Independent Test"字段
4. **增量交付**: 每个故事完成后都可独立部署

### 6.3 AI 代理生态系统

Spec Kit 支持 19+ 种 AI 编程代理：

- Claude Code、Gemini CLI、GitHub Copilot
- Cursor、Windsurf、Qwen Code
- 以及许多其他代理

**意义**: SpecDD 方法论不绑定特定 AI 工具

### 6.4 宪法文件的作用

`.specify/memory/constitution.md` 是独特之处：

- **作用**: 项目治理原则和开发指南
- **时机**: 最开始创建（Step 1）
- **影响**: 所有后续阶段的决策依据
- **验证**: Constitution Check 作为门禁

### 6.5 澄清阶段的重要性

Spec Kit 强调 `/speckit.clarify` 命令：

- **时机**: 在 `/speckit.plan` **之前**
- **方法**: 结构化、序列化、基于覆盖率
- **目的**: 减少下游返工
- **态度**: "不要将第一次尝试视为最终版本"

---

## 七、对 LLM 编程导师文档的启示

### 7.1 可借鉴的模板结构

Spec Kit 的模板非常适合中文文档参考：

1. **Spec Template**:
   - 用户故事结构（优先级 + 独立测试）
   - `[NEEDS CLARIFICATION]` 标记系统
   - Given-When-Then 验收场景

2. **Plan Template**:
   - 技术上下文字段（Language/Version, Storage 等）
   - 宪法检查门禁
   - 项目结构选项（single/web/mobile）

3. **Tasks Template**:
   - 按用户故事分阶段组织
   - 并行任务标记 `[P]`
   - 检查点验证机制

### 7.2 工作流设计启示

Spec Kit 的 7 步工作流可作为文档案例：

1. Constitution → 2. Specify → 3. **Clarify** → 4. Plan → 5. Validate → 6. Tasks → 7. Implement

**关键**: 澄清（Clarify）在计划（Plan）之前

### 7.3 最佳实践总结

可在中文文档中强调的实践：

1. **MVP First**: 完成用户故事 1 后立即验证
2. **增量交付**: 每个用户故事独立增加价值
3. **并行机会**: 明确标记 `[P]` 任务
4. **避免过度设计**: 要求 AI 解释每个组件的理由
5. **独立测试**: 每个用户故事都必须可独立测试

### 7.4 术语翻译建议

| 英文 | 中文翻译 | 说明 |
|------|----------|------|
| Spec-Driven Development | 规格驱动开发 | 保留 SpecDD 缩写 |
| Specification | 规格/规格说明 | 避免仅用"规范" |
| User Story | 用户故事 | 通用翻译 |
| Acceptance Scenarios | 验收场景 | Given-When-Then 格式 |
| Independent Test | 独立测试 | 强调独立性 |
| Constitution | 宪法/项目宪法 | 项目治理原则 |
| MVP (Minimum Viable Product) | 最小可行产品 | 保留 MVP |
| Foundational | 基础/基础阶段 | 核心基础设施 |
| Brownfield/Greenfield | 遗留系统/全新项目 | 保留英文术语 |

---

## 八、研究总结

### 8.1 核心价值

Spec Kit 提供了一个**高度结构化、自动化、可执行**的 SpecDD 工具包：

- ✅ **结构化模板**: 强制性字段 + 标记系统
- ✅ **工作流自动化**: CLI + 斜杠命令
- ✅ **AI 代理集成**: 支持 19+ 种工具
- ✅ **用户故事为中心**: 独立可测试和交付
- ✅ **增量交付支持**: MVP First + 检查点

### 8.2 与 OpenSpec 的互补性

- **OpenSpec**: 强调规格作为真相来源、变更管理、灵活性
- **Spec Kit**: 强调工作流自动化、结构化模板、AI 代理集成

**结合使用**: 可以参考 Spec Kit 的模板结构，同时采用 OpenSpec 的变更管理理念

### 8.3 对项目的指导价值

本项目（LLM 编程导师文档）可借鉴：

1. **模板设计**: 使用 Spec Kit 的 spec、plan、tasks 模板结构
2. **工作流说明**: 将 7 步工作流作为实际案例
3. **最佳实践**: 强调 MVP First、增量交付、独立测试
4. **澄清阶段**: 在计划前设置专门的澄清步骤

---

## 附录：快速参考

### A. Spec Kit 核心文件结构

```
.specify/
├── memory/
│   └── constitution.md          # 项目宪法
├── scripts/
│   ├── check-prerequisites.sh
│   ├── create-new-feature.sh
│   └── setup-plan.sh
├── specs/
│   └── ###-feature-name/
│       ├── spec.md              # /speckit.specify 输出
│       ├── plan.md              # /speckit.plan 输出
│       ├── research.md          # /speckit.plan 输出
│       ├── data-model.md        # /speckit.plan 输出
│       ├── quickstart.md        # /speckit.plan 输出
│       ├── contracts/           # /speckit.plan 输出
│       └── tasks.md             # /speckit.tasks 输出
└── templates/
    ├── spec-template.md
    ├── plan-template.md
    └── tasks-template.md
```

### B. 核心命令速查

```bash
# 安装
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 初始化项目
specify init my-project --ai claude

# 工作流命令
/speckit.constitution  # Step 1: 建立项目原则
/speckit.specify       # Step 2: 创建功能规格
/speckit.clarify       # Step 3: 澄清不明确部分（推荐！）
/speckit.plan          # Step 4: 生成技术计划
/speckit.tasks         # Step 6: 生成任务列表
/speckit.implement     # Step 7: 执行实现
```

### C. 标记系统

| 标记 | 含义 | 使用位置 |
|------|------|----------|
| `[NEEDS CLARIFICATION: ...]` | 需要澄清 | spec, plan |
| `[P]` | 可并行运行 | tasks |
| `(Priority: P1/P2/P3)` | 优先级 | user stories |
| `**GATE**` | 门禁检查 | plan |
| `**Checkpoint**` | 检查点验证 | tasks |

---

**研究完成时间**: 2026-01-28
**研究者**: AI Agent（使用 web-reader MCP 工具）
**来源验证**: 所有内容来自 GitHub 官方仓库和模板文件
