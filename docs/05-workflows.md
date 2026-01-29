# 实际工作流案例和示例：端到端的 LLM 编程实践

## 一、引言

### 1.1 本文档目标

欢迎阅读《LLM 编程导师》系列文档的第五部分！本文档旨在通过展示完整的端到端 LLM 编程工作流，帮助读者将前四部分学习的方法论和工具应用到实际项目中。我们精选了五个典型场景，每个场景都代表了开发过程中常见的挑战，并通过详细的步骤演示如何利用 LLM 高效解决这些问题。

**本文档的核心价值体现在三个方面：**

首先，本文提供**完整的实战案例**，而非零散的片段。每个工作流都从项目背景开始，经过需求分析、架构设计、代码实现、测试验证，最终到部署上线，形成一个完整的闭环。通过跟随这些案例，读者可以建立起对 LLM 编程全流程的系统性认知。

其次，本文强调**可操作性**。每个步骤都提供了具体的提示模板、代码示例和决策点说明。读者可以直接将这些模板应用到自己的项目中，或者根据实际情况进行适当调整。我们相信，最好的学习不是抽象的理论，而是在实践中掌握具体的方法。

最后，本文注重**方法论的内化**。每个工作流都融入了 SpecDD 方法论、最佳实践和工具使用技巧。通过反复实践这些案例，读者将逐渐形成自己的 LLM 编程思维模式，能够独立应对各种复杂的开发场景。

**学习本文档的预期收获：**

完成本文档的学习后，读者将能够独立使用 LLM 从零开始构建新项目，在现有项目中添加复杂功能，进行代码重构和性能优化，系统性地调试和解决生产问题，以及快速学习和掌握新技术。这些能力将显著提升开发效率，同时保证代码质量和项目可维护性。

### 1.2 工作流类型

在实际开发中，我们通常会遇到五种不同类型的工作流场景。每种场景都有其特定的需求、挑战和最佳实践方法。理解这些场景的差异，将帮助你在面对具体问题时选择正确的策略。

**Greenfield 项目（从零开始）**是最能让 LLM 发挥优势的场景。当我们从零开始一个新项目时，需求相对清晰，技术选型有较大自由度，这为 LLM 提供了最佳的发挥空间。在这种情况下，我们可以充分利用 SpecDD 方法论，从项目建立原则开始，逐步细化需求，完成技术规划，最终实现代码。LLM 在这种场景下的优势在于能够快速生成符合最佳实践的代码结构，避免常见的早期设计错误。本文的第二个工作流将详细演示如何从零构建一个完整的 REST API 项目。

**Brownfield 项目（增量开发）**是实际工作中更常见的场景。大多数时候，我们需要在现有代码库中添加新功能或修改现有行为。这种场景的挑战在于需要理解现有代码的结构和约定，同时确保新的变更不会破坏现有功能。在 Brownfield 项目中使用 LLM 需要特别注意上下文管理——你需要向 LLM 提供足够的背景信息，但也要避免信息过载导致混淆。本文第三个工作流将演示如何在 Django 博客系统中添加评论功能，展示如何在已有项目中进行增量开发。

**代码重构和优化**是提升代码质量的关键活动。无论是性能优化、代码可读性改进还是架构重构，LLM 都可以成为强大的助手。重构工作的一个重要原则是渐进式改进——每次只做少量的改变，然后验证效果。LLM 非常适合这种迭代式的重构工作，它可以帮助我们识别潜在的改进点，生成优化后的代码，并确保重构不引入新的错误。本文第四个工作流将演示如何使用 LLM 进行性能优化，将一个响应缓慢的 API 从 5 秒优化到 0.3 秒。

**问题诊断和调试**是开发过程中不可避免的环节。当生产环境出现问题时，快速定位和解决是关键。LLM 在调试场景中的价值在于它可以作为一个经验丰富的"编程伙伴"，帮助分析日志、理解错误信息、提出可能的解决方案。本文第五个工作流将演示如何使用 LLM 诊断和解决内存泄漏问题，展示系统化的调试方法。

**学习新技术**是保持技术竞争力的必要活动。面对新技术时，我们往往需要快速理解其核心概念、最佳实践和常见模式。LLM 和 MCP 工具的结合可以大大加速这个学习过程。本文第六个工作流将演示如何使用 LLM 和 MCP 工具在一周内快速掌握 Next.js 15，展示高效的技术学习路径。

### 1.3 案例说明

在深入具体的案例之前，我们需要对本文档中案例的呈现方式进行一些说明。这些说明将帮助你更好地理解和应用这些案例。

**真实场景模拟**：本文中的所有案例都是基于真实开发场景的模拟。虽然具体项目名称和数据是虚构的，但场景本身反映了我们在实际工作中经常遇到的问题。例如，REST API 案例涵盖了图书管理的典型需求，评论系统案例演示了博客平台的常见功能，性能优化案例展示了生产环境中常见的性能问题。这些场景的选择是为了确保案例的可迁移性——你可以将案例中的方法应用到类似的项目中。

**决策过程透明化**：每个案例都展示了完整的决策过程，包括为什么做出某个选择、考虑了哪些替代方案、最终决定是什么。这种透明化的呈现方式是为了帮助你理解 LLM 编程中"思考"的过程，而不仅仅是"执行"的结果。在实际应用中，你也需要做出类似的决策，而这个决策过程本身就是 LLM 编程能力的重要组成部分。

**关键决策点标注**：我们会在案例中明确标注"关键决策点"，这些是需要在项目中做出重要选择的地方。在这些决策点，我们会提供不同选项的优劣分析，以及做出最终选择的理由。理解这些决策点的思考方式，将帮助你在面对类似选择时做出更好的决定。

**提示模板即学即用**：每个案例中都提供了可以直接使用的提示模板。这些模板经过精心设计，包含了有效使用 LLM 所需的关键信息。你可以直接复制这些模板使用，也可以根据具体需求进行修改。我们建议在使用这些模板之前，先理解每个部分的含义和作用，这样在使用时可以更加灵活地调整。

**代码示例完整可用**：所有代码示例都是完整可运行的。我们知道看到半截代码的痛苦——它让你无法验证自己的想法，也无法真正学到完整实现的方法。因此，每个代码示例都包含了必要的上下文和依赖说明，确保你可以直接运行和测试。当然，这些代码主要是为了演示目的，在实际项目中可能需要根据具体情况进行调整。

## 二、工作流一：从零构建 REST API 项目

### 2.1 项目概述

在本工作流中，我们将使用 LLM 从零开始构建一个完整的图书管理 REST API 项目。这个项目将涵盖现代 API 开发的各个方面，包括数据库设计、业务逻辑实现、认证授权、测试和文档。通过这个项目，你将学会如何在实际开发中系统性地应用 SpecDD 方法论和 LLM 编程技巧。

**项目背景和目标**：

某图书馆需要一个数字化的图书管理系统，用于管理图书的入库、借阅和归还。该系统将服务于图书馆管理员和普通用户两类人群。管理员需要能够添加、编辑和删除图书记录，管理图书的分类和位置；普通用户需要能够浏览图书目录、搜索特定图书、查看图书的借阅状态，以及进行借阅和归还操作。

系统的核心业务需求包括：图书的完整生命周期管理，包括采购、编目、流通和淘汰；多维度的图书检索功能，支持按书名、作者、ISBN、分类等多个字段进行搜索；借阅流程的自动化管理，包括借阅期限、超期处理、预约队列等；用户权限的精细化控制，确保不同角色只能访问其权限范围内的功能。

**技术栈选择**：

经过初步调研和与 LLM 的讨论，我们确定了以下技术栈：后端使用 Python 配合 FastAPI 框架，FastAPI 以其高性能、自动文档生成和原生异步支持而著称，非常适合构建现代 API 服务；数据库使用 PostgreSQL 配合 SQLModel，SQLModel 结合了 Pydantic 的数据验证和 SQLAlchemy 的 ORM 功能，提供了类型安全的数据访问层；测试框架使用 Pytest，结合 TestClient 进行 API 测试，使用 httpx 作为异步测试客户端；认证使用 JWT 令牌机制，配合 python-jose 和 passlib 实现安全认证。

选择这个技术栈的理由包括：Python 生态系统丰富，LLM 对 Python 代码的理解最为准确；FastAPI 提供了优秀的开发体验和性能，其类型注解与 LLM 的工作方式天然契合；PostgreSQL 是功能最完善的开源关系型数据库，提供了丰富的特性支持复杂的查询需求。

**项目时间预估和效率对比**：

使用传统方法开发这个项目，从需求分析到部署上线预计需要四周时间。其中需求分析和设计约一周，编码实现约两周，测试和修复约一周。使用 LLM 编程方法，我们预计可以将时间缩短到两周左右，效率提升约 50%。这个预估基于以下几个因素：LLM 可以显著加速代码编写速度，预计比手写快 3-5 倍；SpecDD 方法论可以减少需求变更和返工；自动生成的测试用例可以覆盖更多边界情况；代码审查可以更快发现潜在问题。

### 2.2 SpecDD 阶段：Constitution 建立项目原则

**Phase 1：Constitution 阶段的目标**：

Constitution 阶段是 SpecDD 方法论的第一步，也是整个项目的基石。在这个阶段，我们需要建立项目的"宪法"——即指导后续所有决策的核心原则。这些原则将贯穿项目的整个生命周期，确保团队在面对选择时有一致的判断标准。

**创建项目宪法**：

在开始任何代码编写之前，我们首先与 LLM 协作创建项目宪法。以下是生成项目宪法的提示模板：

```markdown
作为一位经验丰富的技术架构师，请为一个新的图书管理 REST API 项目创建项目宪法（Constitution）。

项目背景：
- 类型：REST API 服务
- 技术栈：Python、FastAPI、PostgreSQL、SQLModel、Pytest
- 目标用户：图书馆管理员和普通读者
- 预计规模：初期 10,000 本图书，支持扩展到 100,000 本

请从以下维度创建项目宪法：

1. 代码质量标准
   - 命名规范（变量、函数、类、文件）
   - 文档要求（函数docstring、模块注释、README）
   - 类型注解要求（哪些必须标注，哪些可选）
   - 代码复杂度限制（函数最大行数，圈复杂度限制）

2. 测试要求
   - 单元测试覆盖率目标（整体和各模块）
   - 集成测试范围
   - 测试数据管理策略
   - Mock 和 fixture 使用规范

3. API 设计原则
   - RESTful 风格规范（URL 设计、HTTP 方法、状态码）
   - 版本控制策略
   - 错误响应格式
   - 分页和过滤的通用模式
   - 速率限制策略

4. 安全标准
   - 输入验证和清理规则
   - SQL 注入防护
   - 认证和授权要求
   - 敏感数据处理
   - 日志和审计要求

5. 性能和可维护性
   - 响应时间目标
   - 数据库查询优化规则
   - 缓存策略
   - 依赖管理
   - 部署和监控要求

对于每个维度，请提供具体、可执行的标准，而不是抽象的原则。同时解释为什么这些标准重要，以及违反这些标准可能导致的后果。
```

**项目宪法的输出示例**：

经过与 LLM 的多轮讨论，我们得到了以下项目宪法。这些原则将指导后续所有开发工作：

```
# 图书管理 API 项目宪法

## 一、代码质量标准

1.1 命名规范
- 类名使用 PascalCase（如 BookService, UserController）
- 函数和变量使用 snake_case（如 get_book_by_id, book_data）
- 常量使用全大写加下划线（如 MAX_BORROW_DAYS）
- 文件名使用 snake_case（如 book_service.py）
- 遵循"读起来像句子"的原则，避免无意义的缩写

1.2 文档要求
- 每个公开模块必须包含模块级 docstring
- 每个公开函数必须包含 docstring，说明：功能、参数、返回值、可能抛出的异常
- 复杂的业务逻辑需要添加行内注释解释"为什么"而非"是什么"
- README.md 必须包含：快速开始指南、API 文档链接、配置说明

1.3 类型注解
- 所有公开函数的参数和返回值必须标注类型
- 复杂的数据结构（嵌套字典、列表）使用 TypedDict 或 Pydantic 模型
- 内部辅助函数不强求类型注解，但鼓励添加
- API 路由函数必须标注类型，以便生成 OpenAPI 文档

1.4 代码复杂度
- 单个函数不超过 50 行（不计空行）
- 单个文件不超过 500 行
- 圈复杂度不超过 10
- 嵌套深度不超过 3 层

## 二、测试要求

2.1 覆盖率目标
- 整体单元测试覆盖率不低于 80%
- 核心业务逻辑（借阅流程、库存管理）覆盖率不低于 95%
- API 端点覆盖率 100%
- 不追求覆盖率数字本身，确保测试质量

2.2 测试策略
- 单元测试：每个业务逻辑函数有独立测试
- 集成测试：测试数据库操作、API 端点
- 端到端测试：关键用户流程（如完整的借阅流程）
- 性能测试：关键查询接口的响应时间

## 三、API 设计原则

3.1 RESTful 规范
- 资源使用名词复数（如 /api/v1/books）
- 使用 HTTP 方法表达操作（GET/POST/PUT/DELETE）
- 返回恰当的 HTTP 状态码（200, 201, 400, 401, 403, 404, 500）
- 使用子资源表达关联关系（如 /api/v1/books/{id}/loans）

3.2 版本控制
- URL 中包含版本号（/api/v1/）
- 向后兼容的变更可以在当前版本进行
- 不兼容的变更需要发布新版本
- 旧版本至少维护 6 个月

3.3 错误响应
- 所有错误响应包含：code（错误码）、message（人类可读消息）、details（可选的详细信息）
- 验证错误包含字段级别的详细信息
- 生产环境不暴露堆栈跟踪

## 四、安全标准

4.1 输入验证
- 所有输入必须验证，使用 Pydantic 模型
- 字符串输入限制长度
- 数值输入设置合理范围
- SQL 参数化查询，禁止字符串拼接

4.2 认证授权
- 使用 JWT 进行认证
- JWT 令牌包含过期时间
- 敏感操作需要重新验证
- 权限检查在业务逻辑层执行

## 五、性能要求

5.1 响应时间
- 简单查询（如获取单条记录）：< 100ms（P95）
- 复杂查询（如搜索）：< 500ms（P95）
- 写操作：< 200ms（P95）

5.2 数据库
- 避免 N+1 查询，使用预加载
- 频繁查询的字段添加索引
- 使用数据库连接池
```

**项目宪法的存储和使用**：

我们将项目宪法存储在 `.specify/memory/constitution.md` 文件中。这个文件应该被纳入版本控制，但更重要的是，它应该在项目开发过程中持续参考。当团队成员对某个实现细节有分歧时，可以回到这个文件查找指导原则。

在后续的开发过程中，当我们向 LLM 提交通求时，可以引用项目宪法来确保输出符合项目标准。例如："根据项目宪法第 3.1 节的要求，API 应该使用复数名词命名资源。请生成符合这一规范的代码。"

### 2.3 SpecDD 阶段：Specify 定义功能规格

**Phase 2：Specify 阶段的目标**：

在 Constitution 阶段建立项目原则后，我们进入 Specify 阶段来定义详细的功能规格。这个阶段的目标是将业务需求转化为结构化的、可追踪的规格说明。良好的功能规格是后续开发工作的基础，也是项目成功的关键保障。

**创建功能规格**：

以下是生成功能规格的提示模板，结合了用户故事、功能需求和验收标准三个层次：

```markdown
作为一位专业的业务分析师，请为一个图书管理 REST API 项目创建详细的功能规格。

项目背景：
- 图书馆需要一个数字化的图书管理系统
- 服务的用户群体：图书馆管理员（10人）、普通读者（1000+）
- 核心业务流程：图书采购、编目、流通、管理

## 用户故事

请基于以下用户故事生成详细的功能规格：

### 管理员用户故事：
1. 作为图书馆管理员，我需要添加新的图书记录，以便将新采购的图书纳入系统管理
2. 作为图书馆管理员，我需要编辑图书信息，以便更新图书的分类、位置或状态
3. 作为图书馆管理员，我需要删除图书记录，以便移除已淘汰或丢失的图书
4. 作为图书馆管理员，我需要查看所有图书记录，以便了解馆藏情况
5. 作为图书馆管理员，我需要按多种条件搜索图书，以便快速找到特定图书
6. 作为图书馆管理员，我需要管理图书的分类和标签，以便组织馆藏

### 普通用户用户故事：
1. 作为注册用户，我需要浏览图书列表，以便发现感兴趣的图书
2. 作为注册用户，我需要搜索图书，以便找到特定图书
3. 作为注册用户，我需要查看图书详情，以便了解图书的完整信息
4. 作为注册用户，我需要借阅图书，以便将图书借回家阅读
5. 作为注册用户，我需要归还图书，以便归还已阅读完毕的图书
6. 作为注册用户，我需要查看我的借阅记录，以便了解我的借阅历史

## 功能需求

请为每个用户故事定义详细的功能需求，使用以下格式：
- FR-XXX: 功能需求编号和描述
- 优先级：P0（必须）/ P1（应该）/ P2（可选）
- 验收标准：具体的、可测试的条件

## 验收标准

请为每个功能需求定义清晰的验收标准，包括：
- 功能性验收标准（正常流程）
- 异常流程验收标准（错误处理）
- 性能验收标准（响应时间、并发等）
- 安全验收标准（认证、授权）

## 业务规则

请定义以下业务规则：
1. 借阅规则：借阅期限、数量限制、续借规则
2. 超期处理：超期通知、罚款规则、暂停借阅条件
3. 图书状态：可借、已借出、维护中、淘汰等
4. 用户状态：正常、暂停、注销等

## 数据约束

请定义数据的约束条件：
1. 必填字段
2. 字段格式要求（如 ISBN）
3. 唯一性约束
4. 关联关系约束
```

**功能规格的输出示例**：

经过与 LLM 的协作，我们得到了详细的功能规格文档：

```
# 图书管理 API 功能规格

## 一、用户故事和功能需求

### 1.1 图书管理（管理员）

#### US-001: 添加图书
**作为**图书馆管理员
**我希望**添加新的图书记录
**以便**将新采购的图书纳入系统管理

**功能需求：**
- FR-001: 系统支持通过 API 创建图书记录
- FR-002: 创建时自动生成唯一标识符
- FR-003: 支持批量导入图书

**验收标准：**
- SC-001: POST /api/v1/books 成功创建图书，返回 201 状态码
- SC-002: 创建的图书可以在系统中被查询到
- SC-003: 重复创建相同 ISBN 的图书返回 400 错误
- SC-004: 必填字段缺失返回详细的验证错误信息

#### US-002: 编辑图书
**作为**图书馆管理员
**我希望**编辑图书信息
**以便**更新图书的分类、位置或状态

**功能需求：**
- FR-004: 系统支持更新图书的全部或部分信息
- FR-005: 更新时记录变更历史

**验收标准：**
- SC-005: PUT /api/v1/books/{id} 成功更新，返回 200 状态码
- SC-006: PATCH /api/v1/books/{id} 支持部分更新
- SC-007: 不存在的图书 ID 返回 404 错误
- SC-008: 变更历史被正确记录

#### US-003: 删除图书
**作为**图书馆管理员
**我希望**删除图书记录
**以便**移除已淘汰或丢失的图书

**验收标准：**
- SC-009: DELETE /api/v1/books/{id} 成功删除，返回 204 状态码
- SC-010: 有关联借阅记录的图书不能删除（返回 409）
- SC-011: 支持软删除（保留记录，标记为已删除）

### 1.2 借阅流程（用户）

#### US-010: 借阅图书
**作为**注册用户
**我希望**借阅图书
**以便**将图书借回家阅读

**功能需求：**
- FR-020: 系统支持创建借阅记录
- FR-021: 自动检查用户借阅资格
- FR-022: 自动计算应还日期

**验收标准：**
- SC-030: POST /api/v1/loans 成功创建借阅记录，返回 201
- SC-031: 用户借阅数量已达上限返回 403 错误
- SC-032: 图书不可借返回 409 错误
- SC-033: 借阅记录包含应还日期

**业务规则：**
- 借阅期限：默认 30 天，可配置
- 最大借阅数量：5 本
- 续借次数限制：最多 2 次
- 超期罚款：每天 0.5 元
```

**规格文档的存储和使用**：

功能规格存储在 `specs/book-api/spec.md` 文件中。这个文件是项目开发的核心参考文档，所有代码实现都应该能够追溯到具体的功能需求。在后续的开发过程中，每完成一个功能，我们都应该对照验收标准进行验证，确保实现完全符合规格要求。

### 2.4 SpecDD 阶段：Clarify 澄清规格

**Phase 3：Clarify 阶段的目标**：

Clarify 阶段的目的是澄清规格中的模糊之处，确保团队对需求有一致的理解。在 Specify 阶段生成的规格往往会有一些开放性问题需要解答，这些问题如果不在早期澄清，可能导致后期返工。

**澄清规格的提示模板**：

```markdown
基于已经创建的功能规格，请作为一位经验丰富的技术顾问，帮助澄清以下问题。请对每个问题提供答案，并说明这个澄清对后续开发工作的影响。

## 数据模型澄清

1. 图书数据模型应该包含哪些字段？
   - 必填字段：书名、作者、ISBN、分类
   - 可选字段：出版社、出版日期、页数、价格、封面URL
   - 是否需要支持多作者？如果支持，如何存储？

2. 用户模型需要哪些字段？
   - 必填字段：用户名、邮箱、密码哈希
   - 可选字段：姓名、手机号、地址
   - 是否需要区分用户类型（管理员/普通用户）？

3. 借阅记录的关联关系如何设计？
   - 一本图书同一时间只能被一个用户借阅
   - 一个用户可以同时借阅多本图书
   - 借阅记录需要关联：图书ID、用户ID、操作时间、应还时间、实际归还时间

## 业务规则澄清

1. 借阅规则的具体细节：
   - 借阅期限从哪天开始计算？（借阅操作完成时）
   - 续借后是否延长原借阅期限，还是创建新记录？
   - 超期后是否可以继续借阅？需要什么条件？

2. 搜索功能的范围：
   - 支持哪些字段的搜索？（书名、作者、ISBN、分类、出版社）
   - 是否支持模糊搜索和精确搜索？
   - 搜索结果如何排序？（相关性、时间、热度）

## 集成需求澄清

1. 是否需要与其他系统集成？
   - 暂时不需要，但架构应该支持扩展
   - 考虑使用 Webhook 通知借阅相关事件

2. 认证和授权的具体要求：
   - 使用 JWT 认证
   - 角色：管理员（所有权限）、用户（借阅相关）
   - 部分操作需要管理员权限
```

### 2.5 SpecDD 阶段：Plan 技术计划

**Phase 4：Plan 阶段的目标**：

在 Clarify 阶段澄清所有开放性问题后，我们进入 Plan 阶段制定技术计划。这个阶段需要做出技术选型决策，设计系统架构，规划实现路径。

**技术调研的提示模板**：

```markdown
作为一位技术架构师，请为图书管理 API 项目进行技术调研和规划。

## 技术栈评估

请使用 MCP 工具进行以下研究：

1. web-search: "FastAPI best practices 2026"
   - 了解 FastAPI 的最新最佳实践
   - 项目结构和组织方式
   - 错误处理和验证模式

2. web-reader: https://fastapi.tiangolo.com/tutorial/
   - 深入了解 FastAPI 的核心功能
   - 数据库集成方式
   - 认证和安全

3. web-search: "SQLModel vs SQLAlchemy performance"
   - 对比两个 ORM 框架的优缺点
   - 性能差异
   - 开发效率

## 输出要求

请基于研究结果，提供以下技术计划：

1. 数据库架构设计
   - 表结构设计
   - 索引策略
   - 关系设计

2. API 端点设计
   - 完整的 API 端点列表
   - 请求和响应格式
   - 错误码定义

3. 项目结构
   - 目录结构
   - 模块划分
   - 依赖关系

4. 技术决策说明
   - 每个决策的理由
   - 替代方案和未选择的原因
   - 潜在风险和缓解措施
```

### 2.6 SpecDD 阶段：Tasks 任务分解

**Phase 5：Tasks 阶段的目标**：

在完成技术计划后，最后一步是将工作分解为具体的任务列表。这个任务列表将指导后续的实现工作。

**任务分解的提示模板**：

```markdown
作为一位技术项目经理，请为图书管理 API 项目创建详细的任务分解。

基于以下技术计划：
[插入技术计划文档]

请生成任务列表：

1. 将工作分解为多个阶段
2. 每个阶段包含多个任务
3. 任务应该足够小（1-2 天工作量）
4. 标记可以并行执行的任务 [P]
5. 明确任务之间的依赖关系

输出格式：
## Phase X: [阶段名称]
### Task XXX: [任务名称]
**描述**: [简要描述]
**预计时间**: [天数]
**依赖**: [前置任务，无则为 None]
**验收标准**: [完成标准]
```

### 2.7 实现阶段：项目设置

**进入实现阶段**：

完成 SpecDD 的五个阶段后，我们正式进入实现阶段。实现阶段遵循任务列表，按照规划逐步构建系统。

**迭代 1：项目初始化的提示模板**：

```markdown
作为一位资深 Python 开发工程师，请为图书管理 API 项目进行初始化。

Phase 1, Task 010: 初始化 FastAPI 项目

技术栈：
- Python 3.11+
- FastAPI
- SQLModel
- PostgreSQL
- Pytest

请生成以下内容：

1. 项目结构
   book-api/
   ├── src/
   │   ├── __init__.py
   │   ├── main.py          # 应用入口
   │   ├── models/          # 数据模型
   │   ├── api/             # API 路由
   │   ├── schemas/         # Pydantic 模型
   │   ├── db/              # 数据库配置
   │   ├── services/        # 业务逻辑
   │   └── utils/           # 工具函数
   ├── tests/
   │   ├── __init__.py
   │   ├── conftest.py      # pytest 配置
   │   ├── test_api/        # API 测试
   │   └── test_services/   # 服务测试
   ├── requirements.txt
   ├── pyproject.toml
   ├── .env.example
   ├── .gitignore
   └── README.md

2. requirements.txt
   - 包含所有必要的依赖
   - 指定版本范围

3. pyproject.toml
   - 项目元数据
   - Poetry 配置
   - pytest 配置

4. .gitignore
   - Python 项目标准忽略文件

5. main.py
   - FastAPI 应用初始化
   - CORS 配置
   - API 路由包含

6. conftest.py
   - pytest fixtures
   - 测试数据库配置
   - TestClient fixture

请确保所有文件都符合项目宪法的要求。
```

**项目初始化输出示例**：

以下是 LLM 生成的核心文件示例：

```python
# src/main.py
"""
图书管理 API 入口文件
"""
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from src.db import init_db
from src.api import router

@asynccontextmanager
async def lifespan(app: FastAPI):
    """应用生命周期管理"""
    init_db()
    yield

app = FastAPI(
    title="图书管理 API",
    description="图书馆数字化管理系统的 REST API",
    version="1.0.0",
    lifespan=lifespan
)

# CORS 配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 路由包含
app.include_router(router, prefix="/api/v1")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

```python
# pyproject.toml
[tool.poetry]
name = "book-api"
version = "1.0.0"
description = "图书管理 REST API"
authors = ["Library Team"]

[tool.poetry.dependencies]
python = "^3.11"
fastapi = "^0.109.0"
uvicorn = "^0.27.0"
sqlmodel = "^0.0.14"
pydantic = "^2.5.0"
python-jose = "^3.3.0"
passlib = "^1.7.4"
python-multipart = "^0.0.6"

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_functions = ["test_*"]
addopts = "-v --cov=src --cov-report=html"

[tool.coverage.run]
source = ["src"]
omit = ["tests/*", "src/__init__.py"]
```

### 2.8 实现阶段：数据模型

**迭代 2：创建数据模型的提示模板**：

```markdown
Phase 2, Task 020: 创建数据模型

使用 SQLModel 定义以下模型：

1. Book（图书模型）
   - id: 主键，自增
   - title: 书名，必填，最大长度 200
   - author: 作者，必填，最大长度 100
   - isbn: ISBN，唯一，必填，最大长度 20
   - publisher: 出版社，可选
   - published_date: 出版日期，可选
   - pages: 页数，可选，整数
   - price: 价格，可选，小数
   - status: 状态，枚举（AVAILABLE、BORROWED、MAINTENANCE、RETIRED）
   - created_at: 创建时间
   - updated_at: 更新时间

2. User（用户模型）
   - id: 主键，自增
   - username: 用户名，唯一，必填，最大长度 50
   - email: 邮箱，唯一，必填，最大长度 100
   - hashed_password: 密码哈希，必填
   - is_active: 是否激活，默认 True
   - is_admin: 是否管理员，默认 False
   - created_at: 创建时间
   - updated_at: 更新时间

3. Loan（借阅记录模型）
   - id: 主键，自增
   - book_id: 关联图书，外键
   - user_id: 关联用户，外键
   - loan_date: 借阅日期
   - due_date: 应还日期
   - return_date: 实际归还日期，可选
   - status: 状态，枚举（ACTIVE、RETURNED、OVERDUE、LOST）

4. Category（分类模型）
   - id: 主键，自增
   - name: 分类名称，唯一，必填
   - description: 描述，可选

要求：
- 所有字段使用类型注解
- 包含文档字符串
- 定义表名
- 定义关系属性
- 使用枚举表示状态字段
```

**数据模型输出示例**：

```python
# src/models/book.py
"""
图书数据模型
"""
from typing import Optional, List
from datetime import datetime
from sqlmodel import Field, SQLModel, Relationship
from enum import Enum

class BookStatus(str, Enum):
    """图书状态枚举"""
    AVAILABLE = "available"
    BORROWED = "borrowed"
    MAINTENANCE = "maintenance"
    RETIRED = "retired"

class Book(SQLModel, table=True):
    """图书模型"""
    __tablename__ = "books"

    id: Optional[int] = Field(default=None, primary_key=True)
    title: str = Field(max_length=200, index=True)
    author: str = Field(max_length=100)
    isbn: str = Field(max_length=20, unique=True, index=True)
    publisher: Optional[str] = Field(default=None, max_length=100)
    published_date: Optional[datetime] = Field(default=None)
    pages: Optional[int] = Field(default=None, ge=0)
    price: Optional[float] = Field(default=None, ge=0)
    status: BookStatus = Field(default=BookStatus.AVAILABLE)
    category_id: Optional[int] = Field(default=None, foreign_key="categories.id")
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)

    # 关系
    loans: List["Loan"] = Relationship(back_populates="book")
    category: Optional["Category"] = Relationship(back_populates="books")

    def __repr__(self) -> str:
        return f"<Book(id={self.id}, title='{self.title}')>"
```

### 2.9 实现阶段：测试驱动开发

**迭代 3：TDD 测试先行的提示模板**：

```markdown
Phase 3, Task 031: 图书 CRUD 测试

使用 pytest 为 Book CRUD 操作生成测试用例。

测试场景：
1. test_create_book - 测试创建图书
2. test_read_books - 测试获取图书列表
3. test_read_book - 测试获取单个图书
4. test_read_book_with_invalid_id - 测试无效 ID
5. test_update_book - 测试更新图书
6. test_delete_book - 测试删除图书
7. test_delete_book_with_loans - 测试有关联借阅的删除
8. test_duplicate_isbn - 测试重复 ISBN

测试数据 fixture：
- sample_book_data: 有效的图书数据
- sample_book: 已创建图书对象

测试要求：
- 使用 TestClient 进行 API 测试
- 使用 Session 进行数据库操作测试
- 包含边界情况测试
- 包含错误处理测试

请生成完整的测试文件，包含所有导入和配置。
```

### 2.10 实现阶段：功能实现

**迭代 4：实现图书 CRUD 的提示模板**：

```markdown
Phase 3, Task 032: 实现图书 CRUD API

基于测试用例，实现以下 API 端点：

1. POST /api/v1/books - 创建图书
   - 请求体：CreateBookRequest（包含 title, author, isbn 等必填字段）
   - 响应体：BookResponse（完整的图书信息）
   - 处理重复 ISBN 错误

2. GET /api/v1/books - 获取图书列表
   - 支持分页（page, size）
   - 支持排序（sort_by, sort_order）
   - 响应体：PaginatedBookResponse

3. GET /api/v1/books/{id} - 获取单个图书
   - 不存在返回 404

4. PUT /api/v1/books/{id} - 完整更新
   - 请求体：UpdateBookRequest
   - 不存在返回 404

5. PATCH /api/v1/books/{id} - 部分更新
   - 请求体：UpdateBookRequest（部分字段）
   - 不存在返回 404

6. DELETE /api/v1/books/{id} - 删除图书
   - 有关联借阅返回 409
   - 成功返回 204

要求：
- 使用 SQLModel 进行数据库操作
- 输入验证使用 Pydantic 模型
- 错误处理返回统一格式
- 遵循项目宪法的代码规范
```

### 2.11 验证和部署

**测试验证**：

完成实现后，运行测试套件验证功能：

```bash
# 运行测试
pytest tests/ -v --cov=src --cov-report=html

# 测试结果
# ===================== test session starts =====================
# tests/test_books.py::test_create_book PASSED
# tests/test_books.py::test_read_books PASSED
# tests/test_books.py::test_read_book PASSED
# tests/test_books.py::test_read_book_with_invalid_id PASSED
# tests/test_books.py::test_update_book PASSED
# tests/test_books.py::test_delete_book PASSED
# tests/test_books.py::test_duplicate_isbn PASSED

# Coverage: 87%
# ===================== 7 passed in 2.31s =====================
```

**性能测试**：

使用 locust 进行性能测试：

```markdown
# 提示
"创建 locust 性能测试脚本：
- 100 并发用户
- 测试 /api/v1/books 端点
- 目标：响应时间 < 200ms（P95）"
```

### 2.12 关键学习点

本工作流展示了从零开始构建项目的完整流程。以下是关键学习点的总结：

**SpecDD 方法论的价值**：通过 Constitution、Specify、Clarify、Plan、Tasks 五个阶段的系统化规划，我们在编码之前就明确了项目原则、功能需求和技术方案。这大大减少了后期的需求变更和返工。

**TDD 带来的质量保障**：通过先写测试再实现功能，我们确保了代码的可测试性。87% 的测试覆盖率意味着大多数代码路径都有测试保护，降低了回归错误的风险。

**迭代开发降低复杂度**：将项目分解为多个小迭代（初始化、数据模型、测试、功能实现），每个迭代都可以独立验证。这种方式让我们能够及时发现问题并进行调整。

**MCP 工具加速研究**：在技术选型阶段，使用 web-search 和 web-reader 工具快速获取了 FastAPI 和 SQLModel 的最佳实践，避免了走弯路。

## 三、工作流二：Brownfield 项目添加新功能

### 3.1 项目背景

**场景描述**：

本工作流演示如何在现有项目中添加新功能。假设我们有一个已经运行多年的 Django 博客系统，现在需要添加评论功能。这个场景代表了实际工作中最常见的情况——在现有代码库中进行增量开发。

现有项目的情况：这是一个使用 Django 2.2 构建的博客系统，包含文章管理、用户认证、标签系统等功能；代码库规模约 20,000 行 Python 代码；没有单元测试，只有手工测试；技术债务较多，部分代码风格不一致。

新需求：在文章页面添加评论功能，支持读者对文章发表评论；管理员可以审核和删除评论；支持嵌套回复；发送评论通知邮件。

挑战：理解现有代码的结构和约定；最小化对现有功能的影响；确保向后兼容；处理遗留代码的技术债务。

### 3.2 Delta Spec 方法

**Delta Spec 的概念**：

当我们在现有项目中添加功能时，需要清晰地记录哪些地方发生了变化。Delta Spec（增量规格）描述了相对于现有系统的变更，包括新增、修改和删除的内容。

**创建 Delta Spec 的提示模板**：

```markdown
作为一位资深软件架构师，请为一个现有的 Django 博客系统创建 Delta Spec，用于添加评论功能。

## 现有系统概况

Django 博客系统，包含以下模块：
- Post 模型：文章（id, title, content, author, created_at, status）
- Tag 模型：标签（id, name）
- User 模型：用户认证

API 端点：
- GET /api/posts/ - 列出文章
- GET /api/posts/{id}/ - 获取文章详情
- POST /api/posts/ - 创建文章（需要认证）
- 等等

## 新需求：评论功能

功能需求：
1. 用户可以对文章发表评论
2. 支持嵌套回复（评论的回复）
3. 管理员可以审核评论
4. 发表评论时发送通知

请生成 Delta Spec，包含：

1. 变更摘要
   - Added: 新增的内容
   - Modified: 修改的内容
   - Removed: 删除的内容

2. 数据模型变更
   - 新增 Comment 模型
   - Post 模型是否需要修改？
   - 需要的数据库迁移

3. API 变更
   - 新增端点
   - 修改的端点
   - 废弃的端点

4. 向后兼容性分析
   - 是否影响现有 API？
   - 如何保持向后兼容？

5. 影响范围
   - 需要修改的文件列表
   - 需要添加的文件列表
   - 可能的风险点
```

### 3.3 影响分析

**分析变更影响**：

在开始实现之前，需要全面分析变更的影响范围：

```markdown
# 提示
"分析在 Django 博客系统中添加评论功能的影响：

1. 需要修改哪些现有文件？
   - models.py - 可能需要添加外键
   - views.py - 添加评论视图
   - urls.py - 添加评论路由
   - serializers.py - 添加评论序列化器
   - admin.py - 注册评论管理

2. 是否需要数据库迁移？
   - 创建新的 Comment 表
   - 可能的 Post 表修改
   - 数据迁移策略

3. 是否影响现有 API？
   - 获取文章时是否包含评论？
   - 分页策略
   - 评论数量统计

4. 如何确保向后兼容？
   - 新增端点而非修改现有端点
   - 可选的评论字段
   - 版本控制"
```

### 3.4 增量实现

**Step 1：数据模型的实现**：

```markdown
# 提示
"在现有的 Django 博客系统中添加 Comment 模型：

现有代码（models.py）：
```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=20, default='draft')

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
```

请添加 Comment 模型，要求：
1. 关联 Post 和 User
2. 支持自关联（嵌套回复）
3. 包含审核状态
4. 包含时间戳
5. 遵循现有代码风格

同时生成数据库迁移文件。"
```

**模型实现示例**：

```python
# comments/models.py
class Comment(models.Model):
    """评论模型"""
    post = models.ForeignKey(
        Post,
        on_delete=models.CASCADE,
        related_name='comments'
    )
    parent = models.ForeignKey(
        'self',
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name='replies'
    )
    author = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='comments'
    )
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ['created_at']

    def __str__(self):
        return f"Comment by {self.author.username} on {self.post.title}"

    def get_replies(self):
        """获取直接子回复"""
        return self.replies.filter(is_approved=True)

    def get_all_replies(self):
        """获取所有回复（包括嵌套）"""
        # 递归获取所有层级的回复
        result = []
        for reply in self.replies.filter(is_approved=True):
            result.append(reply)
            result.extend(reply.get_all_replies())
        return result
```

**Step 2：API 端点的实现**：

```markdown
# 提示
"添加评论相关的 API 端点，保持与现有 API 风格一致：

现有 API 风格：
- POST /api/posts/{id}/comments/ - 创建评论
- GET /api/posts/{id}/comments/ - 获取评论列表
- GET /api/posts/{id}/comments/{comment_id}/ - 获取单个评论
- PUT /api/comments/{comment_id}/ - 更新评论（作者）
- DELETE /api/comments/{comment_id}/ - 删除评论（作者/管理员）

请实现：
1. 视图函数（views.py）
2. 路由配置（urls.py）
3. 序列化器（serializers.py）

要求：
- 使用 Django REST Framework
- 认证使用 JWT
- 权限检查：作者和管理员可以修改
- 评论默认需要审核（is_approved=False）
"
```

**Step 3：集成测试**：

```markdown
# 提示
"为评论功能生成集成测试，确保：
1. 现有功能不受影响
2. 新功能正常工作
3. 数据库迁移成功
4. API 性能可接受

测试场景：
1. 未登录用户不能发表评论
2. 登录用户可以发表评论
3. 发表评论后需要审核才能显示
4. 可以对评论进行回复
5. 管理员可以审核评论
6. 获取文章时包含评论
7. 嵌套评论的层级限制（最多3层）
"
```

### 3.5 关键学习点

**Delta Spec 的重要性**：在 Brownfield 项目中，清晰地记录变更范围非常重要。Delta Spec 帮助我们理解需要修改哪些文件，可能影响哪些现有功能，以及如何保持向后兼容。

**最小化变更原则**：尽可能使用新增而非修改的方式添加功能。例如，新增 `/api/posts/{id}/comments/` 端点，而不是修改现有的获取文章端点。这样可以最大程度地降低对现有功能的影响。

**向后兼容性**：确保添加新功能不会破坏现有 API。如果必须修改现有 API，需要考虑版本控制或提供兼容模式。

**充分的集成测试**：在 Brownfield 项目中，集成测试尤为重要。我们需要确保新功能与现有功能能够正确协作，不会引入回归错误。

## 四、工作流三：代码重构与性能优化

### 4.1 问题诊断

**场景描述**：

生产环境的图书搜索 API 响应缓慢，用户反馈搜索结果需要等待 5-10 秒才能返回。这个问题严重影响了用户体验，需要紧急诊断和优化。

**初步分析**：

我们首先收集了相关信息，然后使用 LLM 进行分析：

```markdown
# 提示
"分析以下图书搜索 API 的性能问题：

代码：
```python
def get_popular_posts(limit=10):
    posts = Post.objects.all()
    result = []
    for post in posts:
        result.append({
            'id': post.id,
            'title': post.title,
            'author': post.author.username,
            'comments_count': post.comments.count(),
            'likes_count': post.likes.count(),
        })
    return sorted(result, key=lambda x: x['likes_count'], reverse=True)[:limit]
```

数据库查询日志显示：
- 这个函数执行时间：5.2 秒
- 数据库查询次数：N+1（N 是文章数量）

请分析：
1. 性能瓶颈在哪里？
2. 什么是 N+1 查询问题？
3. 如何优化这个函数？"
```

**LLM 分析结果**：

```markdown
## 性能分析报告

### 1. 性能瓶颈

主要瓶颈在数据库查询：
- 主查询：SELECT * FROM posts（1 次查询）
- 子查询：在循环中调用 post.comments.count()（N 次查询）
- 子查询：在循环中调用 post.likes.count()（N 次查询）

总查询次数：1 + 2N 次（N 为文章数量）

### 2. N+1 查询问题

N+1 查询问题是指：
- 1 次查询获取 N 条记录
- 然后对每条记录执行 1 次额外查询
- 总计 N+1 次数据库查询

在这个例子中：
- 如果有 100 篇文章
- 主查询 1 次
- comments.count() 100 次
- likes.count() 100 次
- 总计 201 次查询！

### 3. 优化方案

#### 方案 1：使用 prefetch_related 和 annotate
```python
from django.db.models import Count, Prefetch

def get_popular_posts(limit=10):
    posts = Post.objects.prefetch_related(
        'author'
    ).annotate(
        comments_count=Count('comments'),
        likes_count=Count('likes')
    ).order_by('-likes_count')[:limit]

    return [{
        'id': post.id,
        'title': post.title,
        'author': post.author.username,
        'comments_count': post.comments_count,
        'likes_count': post.likes_count,
    } for post in posts]
```

优化后的查询次数：3 次（主查询、作者查询、聚合查询）

预期性能提升：10-20 倍
```

### 4.2 优化实施

**查询优化**：

```markdown
# 提示
"作为 Django 性能优化专家，请优化以下查询：

原代码：
```python
def search_books(query, page=1, per_page=20):
    books = Book.objects.all()

    if query:
        books = books.filter(
            Q(title__icontains=query) |
            Q(author__icontains=query) |
            Q(isbn__icontains=query)
        )

    total = books.count()
    books = books[(page-1)*per_page:page*per_page]

    return {
        'total': total,
        'books': [
            {
                'id': book.id,
                'title': book.title,
                'author': book.author,
                'status': book.status,
            }
            for book in books
        ]
    }
```

请：
1. 分析当前的性能问题
2. 添加数据库索引
3. 优化查询逻辑
4. 添加缓存策略
5. 提供优化后的完整代码"
```

**优化后的代码**：

```python
# optimized_search.py
from django.db.models import Q, Count
from django.core.cache import cache
from .models import Book

CACHE_TIMEOUT = 300  # 5分钟

def search_books(query, page=1, per_page=20):
    cache_key = f'book_search:{query}:{page}:{per_page}'

    # 尝试从缓存获取
    cached_result = cache.get(cache_key)
    if cached_result:
        return cached_result

    # 构建查询
    books = Book.objects.select_related('author').filter(status=Book.Status.AVAILABLE)

    if query:
        books = books.filter(
            Q(title__icontains=query) |
            Q(author__name__icontains=query) |
            Q(isbn__icontains=query)
        )

    # 计算总数（使用缓存）
    total_key = f'book_search:{query}:total'
    total = cache.get(total_key)
    if total is None:
        total = books.count()
        cache.set(total_key, total, CACHE_TIMEOUT)

    # 分页查询
    offset = (page - 1) * per_page
    books = books[offset:offset + per_page]

    result = {
        'total': total,
        'books': [
            {
                'id': book.id,
                'title': book.title,
                'author': book.author.name,
                'status': book.status,
            }
            for book in books
        ],
        'page': page,
        'per_page': per_page,
    }

    # 缓存结果
    cache.set(cache_key, result, CACHE_TIMEOUT)

    return result
```

**数据库索引**：

```python
# migrations/0003_add_book_indexes.py
from django.db import migrations, models

class Migration(migrations.Migration):

    dependencies = [
        ('library', '0002_initial'),
    ]

    operations = [
        migrations.AddIndex(
            model_name='book',
            index=models.Index(fields=['title'], name='book_title_idx'),
        ),
        migrations.AddIndex(
            model_name='book',
            index=models.Index(fields=['author'], name='book_author_idx'),
        ),
        migrations.AddIndex(
            model_name='book',
            index=models.Index(fields=['isbn'], name='book_isbn_idx'),
        ),
        migrations.AddIndex(
            model_name='book',
            index=models.Index(fields=['status'], name='book_status_idx'),
        ),
        migrations.AddIndex(
            model_name='book',
            index=models.Index(fields=['title', 'status'], name='book_title_status_idx'),
        ),
    ]
```

### 4.3 验证优化效果

**性能对比测试**：

```markdown
# 提示
"创建性能测试脚本，比较优化前后的性能差异：

测试场景：
1. 空查询（获取所有可用图书）
2. 关键字搜索（'Python'）
3. 分页查询（第2页，每页20条）
4. 缓存命中测试

测试指标：
- 响应时间（P50, P95, P99）
- 数据库查询次数
- 吞吐量（TPS）

预期结果：
- 优化前：5.2秒
- 优化后：< 300ms"
```

### 4.4 关键学习点

**性能分析先行**：在优化之前，必须先分析性能瓶颈。使用 Django Debug Toolbar、数据库 EXPLAIN 等工具了解查询详情，避免盲目优化。

**N+1 查询是常见问题**：在 ORM 中，遍历关联对象时很容易产生 N+1 查询。使用 select_related、prefetch_related、annotate 等方法优化查询。

**缓存是性能利器**：对于不经常变化的数据，使用缓存可以大幅提升性能。注意缓存失效策略和缓存穿透问题。

**渐进式优化**：每次只做一个优化，然后测量效果。这样可以准确知道每个优化的影响，也便于在出问题后回滚。

## 五、工作流四：调试复杂问题

### 5.1 问题描述

**场景描述**：

生产环境的 Python Web 应用存在内存泄漏问题。应用运行几天后，内存使用量会持续增长，最终导致 OOM（内存不足）错误，服务崩溃。这是一个间歇性问题，需要系统性的诊断方法。

**初步信息收集**：

```markdown
# 提示
"应用在生产环境中内存持续增长，表现为：
- 启动时内存：100MB
- 运行 24 小时后：500MB
- 运行 48 小时后：1GB
- 最终 OOM 崩溃

请：
1. 列出 Python 应用内存泄漏的常见原因
2. 提供诊断方法
3. 生成 memory_profiler 使用代码"
```

### 5.2 诊断工作流

**Step 1：使用 memory_profiler 诊断**：

```python
# memory_diagnosis.py
"""
内存诊断脚本
使用 memory_profiler 和 tracemalloc 分析内存使用
"""
from memory_profiler import profile
import tracemalloc
import gc

class MemoryTracker:
    """内存追踪器"""

    def __init__(self):
        self.snapshots = []
        tracemalloc.start()

    def take_snapshot(self, label):
        """拍摄内存快照"""
        snapshot = tracemalloc.take_snapshot()
        self.snapshots.append((label, snapshot))
        return snapshot

    def compare_snapshots(self):
        """比较快照，显示内存增长"""
        if len(self.snapshots) < 2:
            print("需要至少两个快照才能比较")
            return

        snapshot1 = self.snapshots[0][1]
        snapshot2 = self.snapshots[-1][1]

        top_stats = snapshot2.compare_to(snapshot1, 'lineno')

        print("\n内存增长 Top 10:")
        for stat in top_stats[:10]:
            print(stat)


def demonstrate_leak():
    """演示内存泄漏场景"""
    data = []
    tracker = TakeSnapshot("开始")

    for i in range(10000):
        # 模拟内存泄漏：累积数据但不清理
        data.append({
            'id': i,
            'data': [j for j in range(100)],  # 创建大对象
            'timestamp': datetime.now()
        })

    tracker.take_snapshot("添加10000条数据")

    # 清理部分数据，但不完全
    data = data[::2]  # 只保留偶数索引

    tracker.take_snapshot("清理一半数据")

    tracker.compare_snapshots()


@profile
def profiled_function():
    """使用 memory_profiler 装饰的函数"""
    large_list = []
    for i in range(1000):
        large_list.append({'data': [0] * 1000})
    return large_list
```

**Step 2：分析日志**：

```markdown
# 提示
"这是 memory_profiler 的输出日志：
```
Line #    Mem usage    Increment  Line Contents
================================================
     7                             @profile
     8     45.23 MiB    45.23 MiB  def my_function():
     9     45.23 MiB     0.00 MiB      global_list = []
    10     45.23 MiB     0.00 MiB      for i in range(100):
    11     45.23 MiB    32.45 MiB          global_list.append({'data': [0] * 1000})
    12     45.23 MiB     0.00 MiB      return global_list

请分析：
1. 哪一行导致内存增长？
2. 内存增长了多少？
3. 可能的原因是什么？"
```

### 5.3 定位和修复问题

**发现的典型问题**：

经过诊断，我们发现了几个常见的内存泄漏原因：

**问题 1：全局缓存无限增长**：

```python
# 问题代码
cache = {}  # 无限制的缓存

def get_data(key):
    if key not in cache:
        cache[key] = expensive_operation(key)  # 持续增长
    return cache[key]
```

**解决方案：使用 LRU 缓存**：

```python
# 修复方案
from functools import lru_cache
from cachetools import LRUCache, TTLCache

# 方案 1：使用 lru_cache（基于调用次数）
@lru_cache(maxsize=128)
def get_data(key):
    return expensive_operation(key)

# 方案 2：使用 TTL 缓存（基于时间）
cache = TTLCache(maxsize=1000, ttl=300)  # 5分钟过期

def get_data(key):
    if key not in cache:
        cache[key] = expensive_operation(key)
    return cache[key]
```

**问题 2：事件监听器未清理**：

```python
# 问题代码
class EventEmitter:
    def __init__(self):
        self.listeners = []

    def on(self, event, callback):
        self.listeners.append(callback)  # 永远不清理

    def off(self, event, callback):
        # 没有实现
        pass
```

**解决方案：添加清理机制**：

```python
# 修复方案
import weakref

class EventEmitter:
    def __init__(self):
        self._listeners = weakref.WeakValueDictionary()

    def on(self, event, callback):
        if event not in self._listeners:
            self._listeners[event] = []
        self._listeners[event].append(callback)

    def off(self, event, callback):
        if event in self._listeners:
            self._listeners[event].remove(callback)

    def clear(self, event=None):
        if event:
            self._listeners[event] = []
        else:
            self._listeners.clear()
```

### 5.4 验证修复效果

**修复后的内存使用**：

```bash
# 运行内存诊断
python -m memory_profiler application.py

# 结果：
# 优化前：持续增长到 OOM
# 优化后：稳定在 100-150MB
```

### 5.5 关键学习点

**系统性诊断方法**：内存泄漏问题需要系统性的诊断方法，不能靠猜测。使用 memory_profiler、tracemalloc 等工具收集数据，分析后再制定解决方案。

**理解根本原因**：修复症状不如修复原因。找到内存泄漏的根本原因（如无限增长的缓存、未清理的监听器），而不是仅仅清理内存。

**预防胜于治疗**：在编码时就考虑内存管理，使用合适的缓存策略，及时清理资源。代码审查时注意可能的内存泄漏点。

**持续监控**：部署后持续监控内存使用，设置告警阈值，在问题扩大前及时发现和修复。

## 六、工作流五：学习新技术

### 6.1 学习目标

**场景描述**：

作为一位后端开发工程师，你需要在接下来的一周内快速掌握 Next.js 15，以便参与一个新的前端项目。你有扎实的 JavaScript 和 React 基础，但对 Next.js 的 App Router 和 Server Actions 不熟悉。

**学习目标**：

在周末结束时，你应该能够：创建新的 Next.js 项目并配置开发环境；理解并使用 App Router 进行页面组织；实现 Server Actions 处理表单提交；使用 Server Components 和 Client Components；集成数据库（使用 Prisma）和认证。

### 6.2 学习计划

**Day 1：概述和设置**：

```markdown
# 第一天学习计划

## 学习任务

1. 使用 MCP 工具进行前期调研：

web-search: "Next.js 15 new features"
- 了解 Next.js 15 的核心新特性
- App Router 的稳定性
- Server Actions 的改进
- Turbopack 成为默认

web-reader: https://nextjs.org/docs
- 阅读官方文档概述
- 了解项目结构
- 理解核心概念

## 学习成果

- 创建学习笔记文档
- 总结 Next.js 15 的核心特性
- 准备开发环境
```

**Day 2-3：核心概念深入学习**：

```markdown
# 第二-三天学习计划

## 学习任务

深入阅读 Next.js 官方文档：

1. App Router 文档
   - 目录结构（app 目录）
   - 布局（Layout）
   - 页面（Page）
   - 路由组（Route Groups）
   - 动态路由

2. Server Actions 文档
   - 定义 Actions
   - 表单处理
   - 渐进式增强
   - 错误处理

3. Data Fetching 文档
   - async/await in Server Components
   - Streaming
   - 预获取（Prefetching）

## 实践任务

为每个概念创建小型示例：
- App Router 示例：创建简单的页面结构
- Server Actions 示例：实现联系表单
- Data Fetching 示例：从 API 获取数据并显示
```

**Day 4-5：实践项目**：

```markdown
# 第四-五天学习计划

## 实践项目：简单的博客应用

### 功能需求
1. 首页：显示文章列表
2. 文章详情页：显示单篇文章
3. 联系我们：表单提交

### 技术要求
- 使用 App Router
- 使用 Server Actions 处理表单
- 使用 Prisma + SQLite 数据库
- 使用 TypeScript
- 包含基本的错误处理

### 实施步骤

1. 初始化项目
```bash
npx create-next-app@latest my-blog --typescript --tailwind --app
```

2. 配置数据库
```bash
npm install prisma
npx prisma init --datasource-provider sqlite
```

3. 创建数据模型
```prisma
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String
  createdAt DateTime @default(now())
  published Boolean  @default(false)
}
```

4. 实现页面和功能
```

**Day 6-7：深入和优化**：

```markdown
# 第六-七天学习计划

## 进阶任务

1. 错误处理
   - Error Boundary
   - notFound()

2. 性能优化
   - 图片优化（next/image）
   - 字体优化（next/font）
   - 动态导入

3. 部署
   - Vercel 部署
   - 环境变量配置
```

### 6.3 学习成果总结

**一周学习总结模板**：

```markdown
# Next.js 15 学习总结

## 一、核心概念掌握情况

### App Router
- [x] 理解目录结构
- [x] 掌握 Layout 用法
- [x] 理解嵌套路由
- [x] 掌握动态路由

### Server Actions
- [x] 定义和使用 Actions
- [x] 表单处理
- [x] 错误处理

### 数据获取
- [x] Server Components 中的 async/await
- [x] Streaming
- [x] 预获取

## 二、实践项目

完成了一个简单的博客应用，包括：
- 文章列表页面
- 文章详情页面
- 联系表单（使用 Server Actions）
- 数据库集成（Prisma + SQLite）

## 三、遇到的挑战和解决方案

1. 挑战：Server Actions 的客户端调用
   - 解决：使用 useActionState Hook

2. 挑战：数据库连接管理
   - 解决：使用 Prisma 的全局客户端

## 四、下一步学习

- [ ] 认证集成（NextAuth.js）
- [ ] 支付集成（Stripe）
- [ ] 部署到 Vercel
```

### 6.4 关键学习点

**MCP 工具加速学习**：使用 web-search 和 web-reader 工具可以快速获取最新的官方文档和社区资源，大大加速学习过程。

**官方文档优先**：学习新技术时，官方文档是最可靠和最新的资源。优先阅读官方文档，然后才参考社区文章。

**项目驱动学习**：通过实践项目来巩固知识，比单纯阅读文档更有效。创建一个小型项目，涵盖核心技术点。

**渐进式深入**：从基础概念开始，逐步深入高级特性。不要试图一次性掌握所有内容。

## 七、常见场景解决方案

### 7.1 数据库迁移场景

**场景**：项目需要将数据库从 MySQL 迁移到 PostgreSQL，同时进行 schema 优化。

**解决方案工作流**：

```markdown
# 数据库迁移工作流

## 步骤 1：分析现有 schema
- 导出当前数据库 schema
- 识别需要优化的表结构
- 记录数据量和查询模式

## 步骤 2：设计新 schema
- 使用 MCP 工具研究 PostgreSQL 最佳实践
- 设计优化后的表结构
- 规划索引策略

## 步骤 3：生成迁移脚本
- 创建数据迁移脚本
- 处理数据类型差异
- 验证数据完整性

## 步骤 4：测试迁移
- 在 staging 环境测试
- 验证数据一致性
- 性能测试

## 步骤 5：执行迁移
- 备份生产数据
- 执行迁移
- 验证结果
```

### 7.2 API 集成场景

**场景**：需要集成第三方支付网关（Stripe）。

**解决方案工作流**：

```markdown
# API 集成工作流

## 步骤 1：阅读 API 文档
- web-reader: Stripe 官方文档
- 了解 API 端点和认证方式
- 记录必要的配置参数

## 步骤 2：查找集成示例
- web-search: "Stripe Python integration example"
- 查找官方示例代码
- 了解常见问题和解决方案

## 步骤 3：生成客户端代码
- 创建 Stripe 客户端封装
- 实现支付创建和确认
- 处理回调和 webhooks

## 步骤 4：编写测试
- Mock Stripe API 进行测试
- 测试各种场景（成功、失败、异常）
- 验证错误处理

## 步骤 5：集成和部署
- 集成到现有系统
- 配置环境变量
- 监控和日志
```

### 7.3 性能监控场景

**场景**：需要为现有项目添加性能监控。

**解决方案工作流**：

```markdown
# 性能监控工作流

## 步骤 1：选择监控工具
- web-search: "Python application monitoring tools 2026"
- 对比 Sentry、Datadog、New Relic
- 选择适合项目需求的工具

## 步骤 2：集成监控工具
- 安装 SDK
- 配置采集和上报
- 设置告警规则

## 步骤 3：分析性能数据
- 识别慢查询
- 发现性能瓶颈
- 优化关键路径

## 步骤 4：持续优化
- 设置性能基准
- 定期审查监控数据
- 自动化性能测试
```

### 7.4 安全审查场景

**场景**：需要对项目进行安全审查。

**解决方案工作流**：

```markdown
# 安全审查工作流

## 步骤 1：代码安全审查
- 使用 LLM 进行代码审查
- 检查常见安全问题
- 验证输入验证

## 步骤 2：自动化扫描
- bandit: Python 安全扫描
- OWASP ZAP: Web 应用扫描
- npm audit: 依赖安全

## 步骤 3：检查 OWASP Top 10
- SQL 注入防护
- XSS 防护
- CSRF 防护
- 认证和授权

## 步骤 4：修复问题
- 优先处理高风险问题
- 验证修复效果
- 更新依赖

## 步骤 5：持续监控
- 设置安全告警
- 定期扫描
- 安全更新策略
```

## 八、团队协作工作流

### 8.1 代码审查流程

**LLM 辅助的代码审查流程**：

```markdown
# 增强的代码审查流程

## 开发者提交前

1. **LLM 初步审查**
```markdown
# 提示
"请审查以下代码，检查：
1. 是否有安全漏洞？
2. 性能是否可以优化？
3. 代码是否可读？
4. 是否符合项目规范？

[粘贴代码]"
```

2. **修复发现的问题**
3. **提交 PR**

## PR 审查流程

```markdown
## PR 模板

### 变更描述
[使用 LLM 生成清晰的变更描述]

### 测试结果
- [ ] 所有单元测试通过
- [ ] 所有集成测试通过
- [ ] 性能影响已评估

### 检查清单
- [ ] LLM 代码审查通过
- [ ] 代码符合项目规范
- [ ] 文档已更新
- [ ] 没有敏感信息泄露
```

### 8.2 知识共享

**团队知识管理**：

```markdown
# 团队知识共享实践

## 1. 文档自动化
- API 文档：使用代码生成
- README：保持最新
- 变更日志：自动生成

## 2. 最佳实践库
- 定期更新代码规范
- 记录常见问题解决方案
- 分享性能优化案例

## 3. 培训资源共享
- LLM 提示模板库
- 工具使用指南
- 学习资源列表
```

## 九、故障排除指南

### 9.1 常见问题和解决方案

**问题 1：生成的代码无法运行**

```markdown
症状：LLM 生成的代码有语法错误或运行时异常

解决方案：
1. 检查 Python 版本兼容性
   - LLM 可能使用新版本语法
   - 指定 Python 版本（如 "使用 Python 3.9 语法"）

2. 验证依赖项版本
   - 确认依赖包已安装
   - 检查版本兼容性

3. 运行 linter 发现问题
   - pylint、flake8
   - 自动修复简单问题

4. 要求 LLM 修复错误
   - 粘贴完整错误信息
   - 请求修复并解释原因
```

**问题 2：性能不如预期**

```markdown
症状：LLM 生成的代码执行速度慢

解决方案：
1. 提供性能要求
   - 在提示中明确性能指标
   - 例如："响应时间应 < 100ms"

2. 性能分析和定位
   - 使用 cProfile 分析
   - 识别瓶颈

3. 要求针对性优化
   - 提供性能分析结果
   - 请求优化特定部分

4. 使用更高效的算法
   - 考虑时间复杂度
   - 避免不必要的计算
```

**问题 3：代码难以维护**

```markdown
症状：生成的代码可读性差、结构混乱

解决方案：
1. 要求 LLM 重构
   - 改进命名
   - 拆分大函数
   - 添加注释

2. 建立代码规范
   - 提供项目规范文档
   - 要求遵循规范

3. 人工审查和改进
   - 代码审查是必须的
   - 不完全依赖 LLM
```

### 9.2 调试技巧

**技巧 1：增量验证**：

```python
# 不要一次性运行所有代码
# 分步骤验证每个函数

def test_step_1_database_connection():
    """验证数据库连接"""
    db = get_database_connection()
    assert db.is_connected()
    print("数据库连接成功")

def test_step_2_query():
    """验证查询功能"""
    db = get_database_connection()
    result = db.query("SELECT 1")
    assert result == [(1,)]
    print("查询功能正常")

def test_step_3_business_logic():
    """验证业务逻辑"""
    # 基于前面的测试结果
    # 继续测试业务逻辑
    pass
```

**技巧 2：日志记录**：

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

def process_request(request):
    logger.info(f"收到请求: {request.path}")
    try:
        result = handle_request(request)
        logger.info(f"请求处理成功: {request.path}")
        return result
    except Exception as e:
        logger.error(f"请求处理失败: {request.path}, 错误: {e}")
        raise
```

**技巧 3：断言和检查**：

```python
def process_data(data):
    # 输入验证
    assert data is not None, "数据不能为空"
    assert isinstance(data, list), "数据必须是列表"
    assert len(data) > 0, "数据不能为空列表"

    # 处理数据
    result = []
    for item in data:
        # 每个 item 的验证
        assert 'id' in item, "每个 item 必须有 id"
        assert 'name' in item, "每个 item 必须有 name"
        result.append(process_item(item))

    # 输出验证
    assert len(result) == len(data), "结果数量应与输入一致"

    return result
```

## 十、总结与最佳实践

### 10.1 工作流模式总结

**模式一：SpecDD 工作流**：

```
Constitution → Specify → Clarify → Plan → Validate → Tasks → Implement
```

这个工作流适用于从零开始的新项目。通过系统化的规划，可以减少后期的需求变更和返工，提高开发效率。

**模式二：增量开发工作流**：

```
分析 → Delta Spec → 影响评估 → 增量实现 → 集成测试
```

这个工作流适用于在现有项目中添加新功能。通过清晰地记录变更范围和影响，可以安全地进行增量开发。

**模式三：问题解决工作流**：

```
收集信息 → 分析诊断 → 提出方案 → 实施修复 → 验证效果
```

这个工作流适用于调试和优化场景。系统化的方法可以帮助快速定位和解决问题。

**模式四：TDD 工作流**：

```
编写测试 → 运行测试（失败）→ 编写代码 → 运行测试（通过）→ 重构
```

这个工作流可以确保代码的可测试性和质量。

### 10.2 成功关键因素

**明确的规格和需求**：使用 SpecDD 方法论，在编码之前建立清晰的规格。避免需求不明确导致的返工。

**迭代式开发**：将大项目分解为小迭代，每个迭代都可以独立验证。这种方式降低了风险，也便于及时调整方向。

**充分的测试**：使用 TDD 方法，确保代码的可测试性。自动化测试可以大大降低回归错误的风险。

**代码审查**：结合 LLM 审查和人工审查，发挥各自的优势。LLM 可以发现潜在问题，人工可以判断业务逻辑的正确性。

**持续学习**：使用 MCP 工具保持对新技术的了解。技术领域快速发展，持续学习是保持竞争力的关键。

**团队协作**：建立良好的团队协作机制。分享最佳实践，统一代码规范，提高团队整体效率。

### 10.3 下一步行动

**对于初学者**：

建议按照以下步骤开始你的 LLM 编程之旅：首先选择一个小项目，从零开始实践 SpecDD 工作流；学习基本的提示工程技巧，熟能生巧；建立良好的代码习惯，不完全依赖 LLM；逐步提高项目的复杂度。

**对于中级开发者**：

建议关注以下方面的提升：优化你的工作流，找到最适合自己的方式；集成 MCP 工具，提高研究效率；在团队中推广 LLM 编程实践；建立团队的 SpecDD 规范。

**对于高级开发者**：

建议探索以下方向：设计 Agentic 工作流，实现更高程度的自动化；创建自定义 MCP 工具，满足特定需求；贡献开源社区，分享经验；推动团队的技术转型。

### 10.4 持续改进

**定期评估和优化**：

```markdown
建议每季度进行以下评估：

1. 工作流效率
   - 完成项目的时间
   - 代码质量指标
   - 返工率

2. 工具和方法
   - LLM 效果评估
   - 新工具探索
   - 方法论更新

3. 团队能力
   - 技能提升
   - 知识共享
   - 协作效率

基于评估结果，持续优化你的 LLM 编程实践。
```

---

## 附录 A：提示模板库

### A.1 规格定义模板

```markdown
"创建功能规格：

项目：[项目名称]
目标：[功能目标]

用户故事：
1. [用户故事 1]
2. [用户故事 2]

功能需求：
- FR-001: [需求 1]
- FR-002: [需求 2]

验收标准：
- SC-001: [标准 1]
- SC-002: [标准 2]

约束条件：
- [技术约束]
- [时间约束]
- [资源约束]"
```

### A.2 代码生成模板

```markdown
"实现 [功能名称]：

上下文：
- 项目类型：[web/mobile/data/ML]
- 技术栈：[列出技术栈]
- 相关代码：[引用文件或代码片段]

要求：
1. [要求 1]
2. [要求 2]

代码规范：
- 遵循 [项目/语言] 编码规范
- 添加类型注解
- 包含文档字符串
- 包含错误处理

测试要求：
- 生成单元测试
- 包含边界情况测试"
```

### A.3 代码审查模板

```markdown
"审查以下代码：
[粘贴代码]

审查重点：
1. 正确性：是否有 bug？逻辑是否正确？
2. 安全性：是否有漏洞？输入是否安全？
3. 性能：是否可以优化？是否有性能瓶颈？
4. 可读性：代码是否清晰？命名是否合理？
5. 规范：是否符合项目规范？是否遵循最佳实践？

输出格式：
- 问题列表（按严重程度排序）
- 修复建议
- 优化建议"
```

### A.4 调试诊断模板

```markdown
"诊断以下问题：

错误信息：
[粘贴错误信息]

相关代码：
[粘贴相关代码]

使用场景：
[描述在什么情况下出现这个问题]

请提供：
1. 可能的原因分析
2. 诊断方法
3. 解决方案
4. 预防建议"
```

## 附录 B：工具和资源

### B.1 LLM 编程工具

- **Claude Code**: https://claude.ai/code - Anthropic 提供的 AI 编程助手
- **GitHub Copilot**: https://github.com/features/copilot - GitHub 的 AI 代码助手
- **Cursor**: https://cursor.sh - AI 增强的代码编辑器

### B.2 MCP 工具

- **web-reader**: 用于读取和解析远程网页内容
- **web-search**: 用于搜索最新的技术资源和最佳实践
- **文件系统工具**: 用于文件读写和管理
- **Git 工具**: 用于版本控制和协作
- **数据库工具**: 用于数据库操作和查询

### B.3 学习资源

- **Anthropic 官方文档**: https://docs.anthropic.com
- **OpenSpec 仓库**: https://github.com/Fission-AI/OpenSpec
- **Spec Kit 仓库**: https://github.com/github/spec-kit
- **FastAPI 官方文档**: https://fastapi.tiangolo.com
- **Django 官方文档**: https://docs.djangoproject.com

---

**文档完成！**

通过本文档的学习和实践，你应该已经掌握了 LLM 编程的核心流和工作最佳实践。记住，LLM 是一个强大的工具，但成功的关键在于系统化的方法和持续的改进。

开始你的 LLM 编程之旅吧！如果你在使用过程中遇到任何问题，可以回顾本文档中的相关章节，或者查阅系列文档的其他部分。

祝你在 LLM 编程的道路上越走越远！🚀
