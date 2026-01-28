# 02-specdd-methodology.md 大纲

## 文档标题
规格驱动开发（SpecDD）：LLM 编程的系统化方法论

## 一、引言

### 1.1 什么是 SpecDD
- **全称**：Specification Driven Development（规格驱动开发）
- **核心理念**：规格（Specification）是单一真相来源
- **与 LLM 的关系**：规格指导 LLM 生成符合需求的代码

### 1.2 为什么需要 SpecDD
- **问题**：直接让 LLM 生成代码的挑战
  - 需求模糊导致反复修改
  - 生成代码不符合预期
  - 难以追踪和验证

- **解决方案**：SpecDD 的优势
  - 明确的需求定义
  - 可追踪的实现过程
  - 减少返工和迭代

### 1.3 SpecDD 的历史和发展
- **传统规格驱动开发**
- **AI 时代的 SpecDD**：OpenSpec、Spec Kit
- **LLM 编程中的 SpecDD**：最佳实践整合

## 二、SpecDD 核心原则

### 2.1 规格优先（Spec First）

#### 原则说明
- **定义**：在编写任何代码前，先创建清晰的规格说明
- **原因**：
  - 需求明确，减少歧义
  - LLM 有清晰的指导
  - 便于后续维护和迭代

#### 实践方法
1. **需求收集阶段**
   - 用户故事编写
   - 功能需求定义
   - 验收标准确定

2. **规格文档创建**
   - 使用结构化模板
   - 明确技术约束
   - 定义成功标准

3. **规格审查和批准**
   - 利益相关者审查
   - 技术可行性验证
   - 正式批准流程

#### 在 LLM 编程中的应用
```markdown
示例提示：
"我有一个规格文档（见 spec.md），请基于此规格生成实现代码。
请确保：
1. 实现所有 P1 优先级的功能需求
2. 遵循技术栈约束
3. 满足验收标准"
```

### 2.2 渐进式细化（Progressive Refinement）

#### 原则说明
- **定义**：从高层需求开始，逐步细化到实现细节
- **原因**：
  - 避免一开始就陷入细节
  - 支持迭代和反馈
  - 降低复杂度

#### 细化层次
1. **Level 1：功能规格（Feature Spec）**
   - 用户故事和场景
   - 功能需求列表
   - 成功标准

2. **Level 2：技术计划（Technical Plan）**
   - 技术栈选择
   - 架构设计
   - 数据模型

3. **Level 3：实现任务（Implementation Tasks）**
   - 任务分解
   - 依赖关系
   - 实施顺序

#### 在 LLM 编程中的应用
- **第一轮**：生成高层架构
- **第二轮**：细化模块设计
- **第三轮**：生成具体代码

### 2.3 可追踪性（Traceability）

#### 原则说明
- **定义**：每个需求都能追溯到代码，每个代码都能追溯到需求
- **原因**：
  - 验证完整性
  - 便于变更管理
  - 支持审计

#### 追踪方法
1. **需求 ID 系统**
   ```markdown
   - **FR-001**：用户可以创建账户
   - **FR-002**：用户可以登录
   ```

2. **代码注释关联**
   ```python
   # Implements FR-001: User account creation
   def create_account(username, password):
       ...
   ```

3. **测试覆盖验证**
   ```python
   # Test for FR-001
   def test_create_account():
       ...
   ```

#### 在 LLM 编程中的应用
- 要求 LLM 在生成的代码中标注需求 ID
- 自动化检查测试覆盖所有需求
- 生成需求-代码-测试追踪矩阵

### 2.4 变更管理（Change Management）

#### 原则说明
- **定义**：所有变更通过规格更新进行管理
- **原因**：
  - 保持一致性
  - 避免意外破坏
  - 便于回滚

#### OpenSpec 的 Delta Spec 概念
- **Delta Spec**：只描述变更部分
- **优势**：
  - 减少规格体积
  - 清晰的变更历史
  - 易于审查和批准

#### 在 LLM 编程中的应用
```markdown
变更请求：
**Delta Spec**：
+ 新增需求 FR-005：用户可以删除账户
- 移除需求 FR-003：强制邮箱验证
~ 修改需求 FR-001：增加用户名长度限制（4-20字符）

请基于此 Delta Spec 生成相应的代码变更。
```

## 三、OpenSpec 的 SpecDD 方法论

### 3.1 OpenSpec 核心概念

#### 3.1.1 规格作为单一真相来源
- **概念**：所有实现细节来源于规格
- **实现**：
  - 规格文档是活的文档
  - 代码变更从规格变更开始
  - 自动化工具同步规格和代码

#### 3.1.2 变更作为提议的修改（Changes as Proposed Modifications）
- **概念**：变更通过 Delta Spec 提议
- **流程**：
  1. 创建 Delta Spec
  2. 审查和批准
  3. 应用变更
  4. 验证结果

#### 3.1.3 Delta Specs
- **定义**：只描述变更部分的规格
- **格式**：
  ```markdown
  ## Delta Spec: [CHANGE-DESCRIPTION]

  ### Added
  - [新增内容]

  ### Modified
  - [修改内容]

  ### Removed
  - [移除内容]
  ```

### 3.2 OpenSpec 工作流

#### 阶段 1：New（/opsx:new）
- **目的**：创建新规格
- **输入**：高层需求描述
- **输出**：
  - 规格文档（spec.md）
  - 功能分支
- **LLM 应用**：
  - 辅助需求澄清
  - 生成规格结构
  - 提出探索性问题

#### 阶段 2：Fast Forward（/opsx:ff）
- **目的**：更新和细化规格
- **输入**：反馈和新需求
- **输出**：更新的规格文档
- **LLM 应用**：
  - 分析变更影响
  - 生成 Delta Spec
  - 更新相关文档

#### 阶段 3：Apply（/opsx:apply）
- **目的**：基于规格生成实现
- **输入**：批准的规格
- **输出**：代码、测试、文档
- **LLM 应用**：
  - 从规格生成代码
  - 生成测试用例
  - 更新文档

#### 阶段 4：Archive（/opsx:archive）
- **目的**：归档完成的规格
- **输入**：完成的实现
- **输出**：归档的规格和元数据
- **LLM 应用**：
  - 生成总结报告
  - 提取经验教训
  - 更新项目知识库

### 3.3 OpenSpec 的核心哲学

#### 3.3.1 Fluid not rigid（灵活而非僵化）
- **含义**：规格应该适应变化
- **实践**：
  - 欢迎变更
  - 快速迭代
  - 持续反馈

#### 3.3.2 Iterative not waterfall（迭代而非瀑布）
- **含义**：通过迭代逐步完善
- **实践**：
  - 短周期开发
  - 频繁交付
  - 持续改进

#### 3.3.3 Easy not complex（简单而非复杂）
- **含义**：保持工具和流程简单
- **实践**：
  - 最小化模板
  - 自动化重复任务
  - 减少摩擦

#### 3.3.4 Brownfield-first（遗留优先）
- **含义**：优先考虑现有代码库的集成
- **实践**：
  - 理解现有架构
  - 增量式添加功能
  - 最小化破坏性变更

## 四、Spec Kit 的 SpecDD 实现

### 4.1 Spec Kit 概述
- **定位**：GitHub 团队的 SpecDD 工具包
- **特点**：
  - 可执行的规格
  - AI 代理集成
  - 完整的工作流自动化

### 4.2 Spec Kit 的核心模板

#### 4.2.1 Spec Template（规格模板）
- **用户故事**：
  ```markdown
  ### User Story 1 - [Title] (Priority: P1)
  [Description]
  **Why this priority**: [Value justification]
  **Independent Test**: [Test method]
  **Acceptance Scenarios**:
  1. Given [state], When [action], Then [outcome]
  ```

- **功能需求**：
  ```markdown
  ### Functional Requirements
  - **FR-001**: System MUST [capability]
  - **FR-002**: System MUST [capability]
  - **[NEEDS CLARIFICATION: ...]**: Mark unclear items
  ```

- **成功标准**：
  ```markdown
  ### Success Criteria
  - **SC-001**: [Measurable metric]
  - **SC-002**: [Measurable metric]
  ```

#### 4.2.2 Plan Template（计划模板）
- **技术上下文**：
  ```markdown
  **Language/Version**: [e.g., Python 3.11 or NEEDS CLARIFICATION]
  **Primary Dependencies**: [e.g., FastAPI or NEEDS CLARIFICATION]
  **Storage**: [if applicable]
  **Testing**: [e.g., pytest]
  **Target Platform**: [e.g., Linux server]
  ```

- **宪法检查（Constitution Check）**：
  ```markdown
  ## Constitution Check
  *GATE: Must pass before Phase 0 research*
  [Gates determined based on constitution file]
  ```

#### 4.2.3 Tasks Template（任务模板）
- **任务格式**：
  ```markdown
  ## Format: [ID] [P?] [Story] Description
  - [ ] T010 [P] [US1] Create Entity1 model
  - [ ] T011 [P] [US1] Create Entity2 model
  - [ ] T012 [US1] Implement Service (depends on T010, T011)
  ```

- **阶段组织**：
  - Phase 1: Setup（基础设施）
  - Phase 2: Foundational（核心基础）
  - Phase 3+: User Stories（按优先级）
  - Final Phase: Polish（完善和优化）

### 4.3 Spec Kit 的 7 步工作流

#### STEP 1: Constitution（建立项目原则）
- **命令**：`/speckit.constitution`
- **输出**：`.specify/memory/constitution.md`
- **目的**：定义项目治理原则和开发指南
- **LLM 应用**：询问项目价值观、编码标准、质量要求

#### STEP 2: Specify（创建功能规格）
- **命令**：`/speckit.specify`
- **输入**：功能描述
- **输出**：`specs/###-feature-name/spec.md`
- **LLM 应用**：
  - 澄清用户需求
  - 生成用户故事
  - 定义功能需求

#### STEP 3: Clarify（澄清规格）- **关键步骤**
- **命令**：`/speckit.clarify`
- **时机**：在 Plan 之前
- **目的**：结构化地澄清不明确的部分
- **LLM 应用**：
  - 序列化提问
  - 基于覆盖率的澄清
  - 生成审查清单

#### STEP 4: Plan（生成技术计划）
- **命令**：`/speckit.plan`
- **输入**：技术栈选择
- **输出**：
  - `plan.md`
  - `research.md`
  - `data-model.md`
  - `quickstart.md`
  - `contracts/`
- **LLM 应用**：
  - 选择技术栈
  - 设计架构
  - 生成数据模型

#### STEP 5: Validate（验证计划）
- **命令**：手动审查
- **目的**：避免遗漏和过度设计
- **检查项**：
  - 技术决策合理性
  - 组件必要性
  - 依赖关系正确性

#### STEP 6: Tasks（生成任务分解）
- **命令**：`/speckit.tasks`
- **输出**：`tasks.md`
- **LLM 应用**：
  - 按用户故事分解任务
  - 标记并行任务 `[P]`
  - 管理依赖关系

#### STEP 7: Implement（执行实现）
- **命令**：`/speckit.implement`
- **过程**：
  - 验证前置条件
  - 按顺序执行任务
  - 遵循 TDD 方法
- **LLM 应用**：
  - 生成代码实现
  - 生成测试代码
  - 处理错误和修复

### 4.4 Spec Kit 的关键概念

#### 4.4.1 宪法（Constitution）
- **定义**：项目治理原则文档
- **位置**：`.specify/memory/constitution.md`
- **作用**：
  - 指导所有技术决策
  - 定义代码标准
  - 设置质量门禁
- **示例**：
  ```markdown
  # Project Constitution

  ## Values
  - Code quality over speed
  - Test coverage > 80%
  - User experience consistency

  ## Technical Constraints
  - Use TypeScript for type safety
  - Follow ESLint rules
  - No external dependencies without review

  ## Quality Gates
  - All PRs must pass CI
  - Code review required
  - Performance budget: < 3s load time
  ```

#### 4.4.2 用户故事优先级
- **P1**：最高优先级，MVP 必需
- **P2**：中等优先级，重要但非阻塞
- **P3**：最低优先级， Nice-to-have

#### 4.4.3 独立测试（Independent Test）
- **概念**：每个用户故事必须可独立测试
- **目的**：
  - 验证增量交付
  - 支持并行开发
  - 降低集成风险

#### 4.4.4 澄清阶段（Clarify Phase）
- **重要性**：减少下游返工
- **方法**：
  - 使用 `/speckit.clarify` 命令
  - 结构化提问
  - 基于覆盖率的澄清
- **态度**：不要将第一次尝试视为最终版本

## 五、SpecDD 在 LLM 编程中的应用

### 5.1 SpecDD 与 LLM 的结合点

#### 5.1.1 规格作为 LLM 输入
- **优势**：
  - 明确的上下文
  - 结构化的需求
  - 可验证的输出
- **实践**：
  ```markdown
  提示模板：
  "你是 [角色]。
  请基于以下规格实现功能：
  [粘贴 spec.md]

  要求：
  1. 实现所有 P1 需求
  2. 遵循 [技术栈]
  3. 确保测试覆盖"
  ```

#### 5.1.2 LLM 辅助规格创建
- **头脑风暴**：探索需求
- **结构化**：组织需求
- **澄清**：提问和细化
- **审查**：检查完整性

#### 5.1.3 LLM 生成 Delta Spec
- **场景**：功能变更请求
- **方法**：
  ```markdown
  "当前规格：[粘贴当前 spec.md]
  变更请求：[描述变更]

  请生成 Delta Spec，包括：
  - Added: 新增内容
  - Modified: 修改内容
  - Removed: 移除内容"
  ```

### 5.2 实践工作流

#### 工作流 1：新功能开发
```
1. Constitution（如需要）
2. Specify：创建功能规格
3. Clarify：澄清不明确部分
4. Plan：生成技术计划
5. Validate：人工审查
6. Tasks：分解任务
7. Implement：LLM 生成代码
8. Test：运行测试
9. Review：代码审查
10. Deploy：部署
```

#### 工作流 2：Bug 修复
```
1. 创建 Bug 规格
2. 分析根因
3. 生成修复计划
4. LLM 生成修复代码
5. 测试验证
6. 代码审查
```

#### 工作流 3：代码重构
```
1. 创建重构规格（Delta Spec）
2. 分析影响范围
3. 生成重构计划
4. LLM 生成重构代码
5. 测试验证
6. 性能对比
```

### 5.3 最佳实践

#### 5.3.1 规格编写最佳实践
- ✅ 使用结构化模板
- ✅ 明确优先级（P1/P2/P3）
- ✅ 定义验收标准
- ✅ 标记不明确部分 `[NEEDS CLARIFICATION]`
- ✅ 包含独立测试方法

#### 5.3.2 与 LLM 交互最佳实践
- ✅ 提供完整的规格上下文
- ✅ 明确技术约束
- ✅ 要求代码关联需求 ID
- ✅ 请求测试用例
- ✅ 迭代和反馈

#### 5.3.3 变更管理最佳实践
- ✅ 使用 Delta Spec
- ✅ 审查和批准流程
- ✅ 版本控制
- ✅ 影响分析
- ✅ 回滚计划

### 5.4 常见陷阱和解决方案

#### 陷阱 1：规格过于详细
- **问题**：陷入细节，灵活性降低
- **解决**：
  - 从高层开始
  - 渐进式细化
  - 保持规格 Fluid

#### 陷阱 2：忽略澄清阶段
- **问题**：需求模糊，反复修改
- **解决**：
  - 重视 Clarify 步骤
  - 结构化提问
  - 生成审查清单

#### 陷阱 3：规格与代码不同步
- **问题**：规格过时，失去真相来源地位
- **解决**：
  - 代码变更从规格开始
  - 自动化同步工具
  - 定期审查

#### 陷阱 4：过度依赖 LLM
- **问题**：缺少人工审查
- **解决**：
  - 关键决策人工参与
  - 代码审查必不可少
  - 保持技术判断力

## 六、案例研究

### 6.1 案例 1：用户认证系统
- **场景**：实现完整的用户认证
- **SpecDD 应用**：
  - Specify: 定义用户故事和需求
  - Clarify: 澄清安全要求
  - Plan: 选择 JWT + bcrypt
  - Tasks: 按模块分解
  - Implement: LLM 生成代码
- **结果**：清晰的可追踪实现

### 6.2 案例 2：API 性能优化
- **场景**：优化慢速 API
- **SpecDD 应用**：
  - Delta Spec: 定义优化目标
  - Plan: 分析瓶颈，选择方案
  - Implement: LLM 生成优化代码
  - Validate: 性能测试对比
- **结果**：性能提升 3x

### 6.3 案例 3：添加新功能到遗留系统
- **场景**：Brownfield 开发
- **SpecDD 应用**：
  - 理解现有架构
  - Delta Spec: 最小化变更
  - Plan: 集成策略
  - Implement: 增量式添加
- **结果**：无破坏性集成

## 七、工具和资源

### 7.1 OpenSpec
- **GitHub**: https://github.com/Fission-AI/OpenSpec
- **核心工具**：
  - `/opsx:new` - 创建新规格
  - `/opsx:ff` - 更新规格
  - `/opsx:apply` - 应用规格
  - `/opsx:archive` - 归档规格

### 7.2 Spec Kit
- **GitHub**: https://github.com/github/spec-kit
- **核心命令**：
  - `/speckit.constitution` - 建立原则
  - `/speckit.specify` - 定义规格
  - `/speckit.clarify` - 澄清规格
  - `/speckit.plan` - 生成计划
  - `/speckit.tasks` - 分解任务
  - `/speckit.implement` - 执行实现

### 7.3 模板资源
- **Spec Template**：功能规格模板
- **Plan Template**：技术计划模板
- **Tasks Template**：任务分解模板
- **Constitution Template**：项目宪法模板

## 八、总结

### 8.1 核心要点
1. **SpecDD 的三大原则**：
   - 规格优先（Spec First）
   - 渐进式细化（Progressive Refinement）
   - 可追踪性（Traceability）

2. **OpenSpec 的贡献**：
   - Delta Spec 概念
   - 四阶段工作流
   - 核心哲学（Fluid, Iterative, Easy, Brownfield-first）

3. **Spec Kit 的实践**：
   - 结构化模板
   - 7 步工作流
   - 宪法文件概念
   - 澄清阶段重要性

4. **在 LLM 编程中的应用**：
   - 规格指导代码生成
   - LLM 辅助规格创建
   - Delta Spec 管理变更
   - 可追踪的实现过程

### 8.2 关键成功因素
- ✅ 明确的规格文档
- ✅ 渐进式细化方法
- ✅ 持续澄清和反馈
- ✅ 严格的需求追踪
- ✅ 适当的工具支持

### 8.3 下一步
- 阅读 **03-best-practices.md**：学习 LLM 编程的具体最佳实践
- 实践 SpecDD 工作流：从简单项目开始
- 探索工具：OpenSpec 和 Spec Kit

---

**术语表**：
- **SpecDD**: Specification Driven Development（规格驱动开发）
- **Delta Spec**: 描述变更部分的规格文档
- **Constitution**: 项目治理原则文档
- **Clarify Phase**: 规格澄清阶段
- **Traceability**: 需求-代码-测试的可追溯性
