# 规格驱动开发（SpecDD）：LLM 编程的系统化方法论

## 目录

- [一、引言](#一引言)
  - [1.1 什么是 SpecDD](#11-什么是-specdd)
  - [1.2 为什么需要 SpecDD](#12-为什么需要-specdd)
  - [1.3 SpecDD 的历史和发展](#13-specdd-的历史和发展)
- [二、SpecDD 核心原则](#二specdd-核心原则)
  - [2.1 规格优先（Spec First）](#21-规格优先spec-first)
  - [2.2 渐进式细化（Progressive Refinement）](#22-渐进式细化progressive-refinement)
  - [2.3 可追踪性（Traceability）](#23-可追踪性traceability)
  - [2.4 变更管理（Change Management）](#24-变更管理change-management)
- [三、OpenSpec 的 SpecDD 方法论](#三openspec-的-specdd-方法论)
  - [3.1 OpenSpec 核心概念](#31-openspec-核心概念)
  - [3.2 OpenSpec 工作流](#32-openspec-工作流)
  - [3.3 OpenSpec 的核心哲学](#33-openspec-的核心哲学)
- [四、Spec Kit 的 SpecDD 实现](#四spec-kit-的-specdd-实现)
  - [4.1 Spec Kit 概述](#41-spec-kit-概述)
  - [4.2 Spec Kit 的核心模板](#42-spec-kit-的核心模板)
  - [4.3 Spec Kit 的 7 步工作流](#43-spec-kit-的-7-步工作流)
  - [4.4 Spec Kit 的关键概念](#44-spec-kit-的关键概念)
- [五、SpecDD 在 LLM 编程中的应用](#五specdd-在-llm-编程中的应用)
  - [5.1 SpecDD 与 LLM 的结合点](#51-specdd-与-llm-的结合点)
  - [5.2 实践工作流](#52-实践工作流)
  - [5.3 最佳实践](#53-最佳实践)
  - [5.4 常见陷阱和解决方案](#54-常见陷阱和解决方案)
- [六、案例研究](#六案例研究)
  - [6.1 案例 1：用户认证系统](#61-案例-1用户认证系统)
  - [6.2 案例 2：API 性能优化](#62-案例-2api-性能优化)
  - [6.3 案例 3：添加新功能到遗留系统](#63-案例-3添加新功能到遗留系统)
- [七、工具和资源](#七工具和资源)
- [八、总结](#八总结)

---

## 一、引言

### 1.1 什么是 SpecDD

**SpecDD**（Specification Driven Development，规格驱动开发）是一种以规格文档为核心的软件开发方法论。在 SpecDD 中，规格（Specification）不仅仅是文档，更是**单一真相来源**（Single Source of Truth），指导整个开发过程。

#### 核心理念

1. **规格作为单一真相来源**：所有实现细节、测试用例、文档都源于规格
2. **变更通过规格管理**：任何功能变更首先反映在规格的更新上
3. **可追踪性**：从需求到代码再到测试的完整链路追踪

#### 与 LLM 的关系

在 LLM 辅助编程中，SpecDD 发挥着至关重要的作用：

```
┌─────────────┐
│ 规格文档    │  ← 提供清晰的上下文和需求定义
│ (spec.md)   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ LLM 代码生成│  ← 基于规格生成符合预期的代码
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 验证和迭代  │  ← 检查代码是否满足规格要求
└─────────────┘
```

**关键优势**：
- LLM 有明确的指导，避免产生不符合需求的代码
- 需求变更通过规格更新传递，保持一致性
- 可验证的实现过程，减少返工

### 1.2 为什么需要 SpecDD

#### 问题：直接让 LLM 生成代码的挑战

在没有 SpecDD 的情况下，直接使用 LLM 生成代码面临以下问题：

| 挑战 | 表现 | 后果 |
|------|------|------|
| **需求模糊** | "帮我写一个用户登录功能" | 生成代码不符合具体业务需求 |
| **反复修改** | "不对，我要的是..." | 大量时间浪费在迭代上 |
| **难以追踪** | 不知道代码实现了哪些需求 | 维护和审计困难 |
| **测试缺失** | 只生成代码，没有测试 | 质量无法保证 |
| **上下文丢失** | 聊天历史过长，LLM 忘记前期需求 | 不一致性 |

#### 解决方案：SpecDD 的优势

```
传统方式（无 SpecDD）:
需求描述 → LLM 生成代码 → 反复修改 → 最终妥协

SpecDD 方式:
需求 → 规格文档 → 审查批准 → LLM 生成代码 → 验证 → 完成
         ↑                    ↑
    明确需求            明确指导
```

**具体优势**：

1. **明确的需求定义**
   - 使用结构化模板（用户故事、功能需求、验收标准）
   - 避免歧义和误解
   - 早期发现需求冲突

2. **可追踪的实现过程**
   - 每个需求都有 ID（如 FR-001）
   - 代码可以追溯到具体需求
   - 测试覆盖所有需求

3. **减少返工和迭代**
   - 在编码前明确需求
   - 减少后期变更
   - 提高开发效率

### 1.3 SpecDD 的历史和发展

#### 传统规格驱动开发

SpecDD 的思想可以追溯到传统的软件工程方法：

- **瀑布模型**（1970s）：强调前期规划，但缺乏灵活性
- **RUP**（Rational Unified Process）：强调用例驱动的开发
- **敏捷宣言**（2001）：强调可工作的软件胜过详尽的文档，导致规格被弱化

#### AI 时代的 SpecDD

随着 AI 工具的兴起，SpecDD 获得了新的生命力：

1. **OpenSpec**（Fission-AI，2024）
   - 强调规格作为单一真相来源
   - 引入 Delta Spec 概念
   - 提供轻量级、灵活的工作流

2. **Spec Kit**（GitHub，2024）
   - 提供可执行的规格（executable specifications）
   - 集成 19+ 种 AI 编程代理
   - 高度结构化的模板和工作流

#### LLM 编程中的 SpecDD

在 LLM 编程领域，SpecDD 成为最佳实践：

- **Claude Code**：推荐先写 spec.md，再让 LLM 生成代码
- **GitHub Copilot Workspace**：内置规格编辑器和任务分解
- **Cursor**：支持规格文件作为代码生成的上下文

**核心思想**：
> "构建前先达成一致（Agree before you build）"
> ——人和 AI 都应该基于同一个规格理解工作内容

---

## 二、SpecDD 核心原则

### 2.1 规格优先（Spec First）

#### 原则说明

**定义**：在编写任何代码前，先创建清晰的规格说明。

**原因**：
- **需求明确**：通过编写规格，早期发现需求的不清楚之处
- **LLM 指导**：为 LLM 提供结构化、明确的上下文
- **便于维护**：规格文档成为后续维护和迭代的基准

#### 实践方法

##### 1. 需求收集阶段

使用用户故事（User Story）格式描述需求：

```markdown
### User Story 1 - 用户账户创建 (Priority: P1)

作为一个新用户，
我想要创建一个账户，
以便我可以使用系统的功能。

**Why this priority**: 账户创建是使用系统的基础功能，阻塞所有其他功能。

**Acceptance Scenarios**:
1. **Given** 用户在注册页面，**When** 提交有效的用户名和密码，**Then** 账户创建成功并跳转到登录页面
2. **Given** 用户在注册页面，**When** 提交已存在的用户名，**Then** 显示错误提示"用户名已存在"
3. **Given** 用户在注册页面，**When** 密码少于 8 个字符，**Then** 显示错误提示"密码至少需要 8 个字符"
```

##### 2. 规格文档创建

使用结构化模板创建规格文档：

```markdown
# Feature Specification: User Authentication

## User Stories & Testing

### User Story 1 - 用户账户创建 (Priority: P1)
[上述用户故事内容]

### User Story 2 - 用户登录 (Priority: P1)
[...]

## Functional Requirements

- **FR-001**: System MUST allow users to create accounts with username and password
- **FR-002**: System MUST prevent duplicate usernames
- **FR-003**: System MUST enforce minimum password length of 8 characters
- **FR-004**: System MUST authenticate users upon login
- **FR-005**: System MUST issue a JWT token upon successful authentication

## Success Criteria

- **SC-001**: User can successfully create account and login within 30 seconds
- **SC-002**: System rejects invalid credentials with clear error message
- **SC-003**: Password requirements are enforced during registration
```

##### 3. 规格审查和批准

在开始编码前，进行规格审查：

```markdown
## Specification Review Checklist

- [ ] 所有用户故事都有明确的验收场景（Given-When-Then）
- [ ] 功能需求使用 RFC 2119 关键字（MUST, SHOULD, MAY）
- [ ] 成功标准可衡量
- [ ] 不清晰的部分已标记 `[NEEDS CLARIFICATION]`
- [ ] 已获得利益相关者的批准
```

#### 在 LLM 编程中的应用

**示例提示**：

```markdown
我有一个完整的规格文档（见下方），请基于此规格生成实现代码。

[粘贴 spec.md 内容]

请确保：
1. 实现所有 P1 优先级的功能需求
2. 遵循技术栈约束（Python 3.11 + FastAPI）
3. 满足验收标准中的所有场景
4. 生成的代码在注释中标注对应的需求 ID（如 # Implements FR-001）
5. 生成对应的测试用例，覆盖所有验收场景
```

**效果对比**：

| 无 SpecDD | 有 SpecDD |
|-----------|-----------|
| "帮我写个用户登录" | "基于 spec.md 实现 FR-004（用户认证）" |
| 需求模糊，反复修改 | 需求明确，一次实现 |
| 代码不可追踪 | 代码标注需求 ID |
| 测试缺失 | 自动生成测试用例 |

### 2.2 渐进式细化（Progressive Refinement）

#### 原则说明

**定义**：从高层需求开始，逐步细化到实现细节。

**原因**：
- **避免过早陷入细节**：先理解整体，再关注局部
- **支持迭代和反馈**：每一步都可以获得反馈并调整
- **降低复杂度**：将大问题分解为小问题

#### 细化层次

##### Level 1：功能规格（Feature Spec）

**重点**：描述"做什么"（What），而非"如何做"（How）

```markdown
# Feature Specification: User Authentication

## Overview
实现用户认证功能，包括注册、登录和密码重置。

## User Stories
[用户故事和验收场景]

## Functional Requirements
[功能需求列表]
```

**何时使用**：项目初期，需求探索阶段

##### Level 2：技术计划（Technical Plan）

**重点**：选择技术栈，设计架构

```markdown
# Implementation Plan: User Authentication

## Technical Context

**Language/Version**: Python 3.11
**Primary Dependencies**: FastAPI, SQLAlchemy, bcrypt
**Storage**: PostgreSQL
**Testing**: pytest

## Architecture Design

### Component Structure
```
auth/
├── models.py          # User model
├── services.py        # Authentication logic
├── api/
│   ├── routes.py      # API endpoints
│   └── schemas.py     # Request/response models
└── utils/
    └── security.py    # JWT token handling
```

### Data Model
```
User:
  - id: UUID (PK)
  - username: String (unique)
  - password_hash: String
  - created_at: DateTime
  - updated_at: DateTime
```
```

**何时使用**：需求明确后，技术选型阶段

##### Level 3：实现任务（Implementation Tasks）

**重点**：具体的编码任务

```markdown
# Implementation Tasks

## Phase 1: Setup
- [ ] T010 [P] [US1] Create database models
- [ ] T011 [P] [US1] Setup database connection

## Phase 2: User Story 1 - Account Creation
- [ ] T020 [US1] Implement registration endpoint
- [ ] T021 [US1] Add password validation
- [ ] T022 [US1] Add duplicate username check

## Phase 3: User Story 2 - Login
- [ ] T030 [US2] Implement login endpoint
- [ ] T031 [US2] Implement JWT token generation
- [ ] T032 [US2] Add password verification
```

**何时使用**：技术方案确定后，编码阶段

#### 在 LLM 编程中的应用

**第一轮：生成高层架构**

```markdown
基于以下功能规格，生成系统的架构设计：

[粘贴 spec.md]

请提供：
1. 系统组件划分
2. 各组件的职责
3. 组件间的交互关系
4. 推荐的技术栈（不涉及具体实现）
```

**第二轮：细化模块设计**

```markdown
基于架构设计，细化 User Authentication 模块的设计：

[粘贴架构设计]

请提供：
1. 模块内部的类和函数
2. 数据模型定义
3. API 接口设计
4. 错误处理策略
```

**第三轮：生成具体代码**

```markdown
基于模块设计，实现 User Authentication 模块：

[粘贴模块设计]

请实现：
1. User model（对应 FR-001）
2. Registration service（对应 FR-002, FR-003）
3. Login service（对应 FR-004, FR-005）
4. 对应的测试用例
```

**渐进式细化的优势**：

```
第一轮：理解全局
├── 第二轮：细化模块
    ├── 第三轮：实现代码
        ├── 验证和反馈
        └── 迭代优化
```

每一步都可以：
- 获得反馈并调整
- 发现问题早期修正
- 避免"大爆炸"式失败

### 2.3 可追踪性（Traceability）

#### 原则说明

**定义**：每个需求都能追溯到代码，每个代码都能追溯到需求。

**原因**：
- **验证完整性**：确保所有需求都已实现
- **便于变更管理**：修改需求时，快速找到受影响的代码
- **支持审计**：满足合规性要求（如医疗、金融领域）

#### 追踪方法

##### 1. 需求 ID 系统

为每个需求分配唯一 ID：

```markdown
## Functional Requirements

### User Story 1 - 用户账户创建

- **FR-001**: System MUST allow users to create accounts with unique username
- **FR-002**: System MUST enforce password minimum length of 8 characters
- **FR-003**: System MUST hash passwords using bcrypt before storage

### User Story 2 - 用户登录

- **FR-004**: System MUST authenticate users with username and password
- **FR-005**: System MUST issue JWT token upon successful authentication
- **FR-006**: System MUST reject invalid credentials with appropriate error message
```

**ID 命名规范**：
- `FR-XXX`：Functional Requirements（功能需求）
- `NFR-XXX`：Non-Functional Requirements（非功能需求，如性能、安全）
- `US-XXX`：User Stories（用户故事）

##### 2. 代码注释关联

在代码中标注需求 ID：

```python
# Implements FR-001, FR-002, FR-003: User account creation
def create_account(username: str, password: str) -> User:
    """
    Create a new user account.

    Args:
        username: Unique username (FR-001)
        password: Password with minimum 8 characters (FR-002)

    Returns:
        User: Created user object

    Raises:
        ValueError: If username exists or password too short
    """
    # FR-003: Hash password using bcrypt
    password_hash = hash_password(password)

    user = User(
        username=username,
        password_hash=password_hash
    )

    db.add(user)
    db.commit()

    return user


# Implements FR-004, FR-005, FR-006: User authentication
def authenticate_user(username: str, password: str) -> Optional[str]:
    """
    Authenticate user and return JWT token.

    Returns:
        JWT token if authentication successful (FR-005)
        None if credentials invalid (FR-006)
    """
    user = db.query(User).filter(User.username == username).first()

    if not user or not verify_password(password, user.password_hash):
        # FR-006: Reject invalid credentials
        return None

    # FR-005: Issue JWT token
    token = generate_jwt_token(user.id)
    return token
```

##### 3. 测试覆盖验证

在测试中标注需求 ID：

```python
# Tests for FR-001, FR-002, FR-003: Account Creation
def test_create_account_success():
    """FR-001: System allows creating account with unique username"""
    user = create_account("testuser", "password123")
    assert user.username == "testuser"


def test_create_account_duplicate_username():
    """FR-001: System prevents duplicate usernames"""
    create_account("testuser", "password123")
    with pytest.raises(ValueError):
        create_account("testuser", "password456")


def test_create_account_short_password():
    """FR-002: System enforces minimum password length"""
    with pytest.raises(ValueError, match="at least 8 characters"):
        create_account("testuser", "short")


def test_password_hashing():
    """FR-003: System hashes passwords using bcrypt"""
    user = create_account("testuser", "password123")
    assert user.password_hash != "password123"
    assert bcrypt.checkpw("password123", user.password_hash)


# Tests for FR-004, FR-005, FR-006: User Authentication
def test_authenticate_success():
    """FR-004, FR-005: System authenticates and issues token"""
    create_account("testuser", "password123")
    token = authenticate_user("testuser", "password123")
    assert token is not None
    assert verify_jwt_token(token) is not None


def test_authenticate_invalid_credentials():
    """FR-006: System rejects invalid credentials"""
    create_account("testuser", "password123")

    # Wrong password
    assert authenticate_user("testuser", "wrongpass") is None

    # Non-existent user
    assert authenticate_user("nobody", "password123") is None
```

##### 4. 需求-代码-测试追踪矩阵

创建追踪矩阵验证覆盖：

| 需求 ID | 需求描述 | 代码位置 | 测试用例 | 状态 |
|---------|----------|----------|----------|------|
| FR-001 | 创建唯一用户名账户 | `auth_service.py:15` | `test_auth.py:10` | ✅ |
| FR-002 | 密码最小长度 8 字符 | `auth_service.py:28` | `test_auth.py:25` | ✅ |
| FR-003 | 使用 bcrypt 哈希密码 | `utils/security.py:10` | `test_auth.py:35` | ✅ |
| FR-004 | 用户认证 | `auth_service.py:50` | `test_auth.py:45` | ✅ |
| FR-005 | 颁发 JWT 令牌 | `utils/security.py:30` | `test_auth.py:50` | ✅ |
| FR-006 | 拒绝无效凭据 | `auth_service.py:65` | `test_auth.py:60` | ✅ |

#### 在 LLM 编程中的应用

**要求 LLM 标注需求 ID**：

```markdown
请实现以下功能需求：

[粘贴需求列表]

要求：
1. 在每个函数/类的文档字符串中标注对应的需求 ID
2. 生成测试文件，测试函数命名格式为 test_<requirement_id>_<description>
3. 生成需求-代码-测试追踪矩阵（Markdown 表格）
4. 确保每个需求都有对应的测试用例
```

**自动化检查脚本**：

```python
# verify_traceability.py
import re

def extract_requirement_ids_from_code(file_path):
    """Extract requirement IDs from code comments"""
    pattern = r'(FR|NFR)-\d{3}'
    with open(file_path) as f:
        content = f.read()
    return set(re.findall(pattern, content))

def verify_coverage(spec_file, code_files, test_files):
    """Verify all requirements are covered"""
    # Extract requirements from spec
    requirements = extract_requirements_from_spec(spec_file)

    # Check code coverage
    code_coverage = set()
    for file in code_files:
        code_coverage.update(extract_requirement_ids_from_code(file))

    # Check test coverage
    test_coverage = set()
    for file in test_files:
        test_coverage.update(extract_requirement_ids_from_code(file))

    # Generate report
    missing = requirements - code_coverage
    untested = code_coverage - test_coverage

    print(f"Requirements: {len(requirements)}")
    print(f"Code coverage: {len(code_coverage)}")
    print(f"Test coverage: {len(test_coverage)}")
    print(f"Missing in code: {missing}")
    print(f"Missing tests: {untested}")

if __name__ == "__main__":
    verify_coverage(
        "specs/auth/spec.md",
        ["src/auth/service.py", "src/auth/models.py"],
        ["tests/test_auth.py"]
    )
```

### 2.4 变更管理（Change Management）

#### 原则说明

**定义**：所有变更通过规格更新进行管理。

**原因**：
- **保持一致性**：代码和规格始终同步
- **避免意外破坏**：变更影响可预测
- **便于回滚**：保留完整的变更历史

#### OpenSpec 的 Delta Spec 概念

**Delta Spec**：只描述变更部分的规格文档。

**优势**：
- 减少规格体积（不必重复未变更的部分）
- 清晰的变更历史
- 易于审查和批准

**Delta 格式**：

```markdown
# Delta Spec: Add Two-Factor Authentication

## ADDED Requirements

### Requirement: Two-Factor Authentication
The system MUST support TOTP-based two-factor authentication.

#### Scenario: 2FA enrollment
- **Given** a user without 2FA enabled
- **When** the user enables 2FA in settings
- **Then** a QR code is displayed for authenticator app setup
- **And** the user must verify a code to complete enrollment

#### Scenario: Login with 2FA
- **Given** a user with 2FA enabled
- **When** the user submits valid username and password
- **Then** the system prompts for TOTP code
- **And** authentication succeeds only with valid TOTP code

## MODIFIED Requirements

### Requirement: Session Expiration
The system MUST expire sessions after 15 minutes of inactivity.
*(Previously: 30 minutes)*

### Requirement: Password Requirements
The system MUST enforce minimum password length of 12 characters.
*(Previously: 8 characters)*

## REMOVED Requirements

### Requirement: Remember Me
*(Deprecated in favor of 2FA. Users should re-authenticate each session.)*
```

**Archive 过程中的 Delta 处理**：

| Delta 部分 | Archive 时的操作 | 含义 |
|-----------|-----------------|------|
| `## ADDED Requirements` | 追加到主规格 | 新行为 |
| `## MODIFIED Requirements` | 替换现有需求 | 变更的行为 |
| `## REMOVED Requirements` | 从主规格中删除 | 废弃的行为 |

#### 在 LLM 编程中的应用

**场景 1：功能增强**

```markdown
当前规格（spec.md）：
[粘贴当前规格]

变更请求：添加双因素认证（2FA）功能

请生成 Delta Spec，包括：
1. ADDED: 2FA 相关的新需求
2. MODIFIED: 需要调整的现有需求（如会话过期时间）
3. REMOVED: 不再兼容的旧功能（如"记住我"）

然后基于此 Delta Spec 生成相应的代码变更。
```

**场景 2：Bug 修复**

```markdown
当前规格（spec.md）：
[粘贴当前规格]

Bug 报告：用户可以通过 SQL 注入绕过密码验证

请生成 Delta Spec：
1. MODIFIED: 修改 FR-004，增加 SQL 注入防护要求
2. ADDED: 添加安全审计需求（NFR-001）

然后生成修复代码和安全测试用例。
```

**场景 3：重构**

```markdown
当前规格（spec.md）：
[粘贴当前规格]

重构目标：将认证逻辑从单体服务拆分为微服务

请生成 Delta Spec：
1. MODIFIED: 更新架构设计（从单体到微服务）
2. ADDED: 添加服务间通信需求（API Gateway, Service Discovery）
3. REMOVED: 删除直接的数据库访问需求（改为通过服务）

确保功能需求（FR-001 到 FR-006）保持不变，仅修改实现方式。
```

**变更管理最佳实践**：

1. **小步快跑**
   - 每个 Delta Spec 聚焦一个功能或修复
   - 避免大而全的变更

2. **审查和批准**
   - Delta Spec 需要审查才能应用
   - 使用 Pull Request 流程

3. **版本控制**
   - 规格文件纳入 Git 管理
   - 每个 Delta Spec 对应一个分支

4. **影响分析**
   - 应用变更前，分析对现有代码的影响
   - 使用依赖关系图追踪影响范围

5. **回滚计划**
   - 每个 Delta Spec 包含回滚步骤
   - 保留旧版本的规格快照

---

## 三、OpenSpec 的 SpecDD 方法论

### 3.1 OpenSpec 核心概念

OpenSpec 是由 Fission-AI 开发的开源 SpecDD 工具，强调规格作为单一真相来源。

#### 3.1.1 规格作为单一真相来源

**概念**：所有实现细节来源于规格，规格是活的文档。

**实现**：

```markdown
openspec/
└── specs/
    ├── auth/
    │   └── spec.md          # 主规格
    ├── payments/
    │   └── spec.md
    └── ui/
        └── spec.md

changes/
├── add-2fa/
│   ├── proposal.md
│   ├── specs/
│   │   └── auth/
│   │       └── spec.md      # Delta Spec
│   └── tasks.md
```

**关键特征**：
- 按领域（domain）组织规格
- 使用 RFC 2119 关键字（MUST, SHALL, SHOULD, MAY）
- 每个需求包含具体场景（scenarios）
- 场景采用 Given/When/Then 结构化格式

**规格格式示例**：

```markdown
# Auth Specification

## Requirements

### Requirement: User Authentication
The system SHALL issue a JWT token upon successful login.

#### Scenario: Valid credentials
- **Given** a user with valid credentials
- **When** the user submits login form
- **Then** a JWT token is returned
- **And** the user is redirected to dashboard

#### Scenario: Invalid credentials
- **Given** a user with invalid credentials
- **When** the user submits login form
- **Then** an error message is displayed
- **And** no token is issued
```

#### 3.1.2 变更作为提议的修改

**概念**：变更通过 Delta Spec 提议，审查后应用。

**流程**：

```
1. 创建 Delta Spec
   │
   ▼
2. 审查和批准
   │
   ▼
3. 应用变更
   │
   ▼
4. 验证结果
   │
   ▼
5. 归档（合并到主规格）
```

**目录结构**：

```
openspec/changes/add-dark-mode/
├── proposal.md       # 为什么和做什么
├── design.md         # 如何实现（技术方法）
├── tasks.md          # 实施检查清单
├── .openspec.yaml    # 变更元数据（可选）
└── specs/            # 增量规格
    └── ui/
        └── spec.md   # 对 ui/spec.md 的变更
```

**工件（Artifacts）的依赖关系**：

```
proposal (根节点)
    │
    ├───► specs (需要: proposal)
    │
    ├───► design (需要: proposal)
    │
    └───► tasks (需要: specs, design)
            │
            └───► implement
```

**关键特点**：
- 每个变更自包含（self-contained）
- 提议、设计、任务、规格在一个地方
- 支持并行工作，不冲突
- 完成后移动到 archive/ 保留历史

#### 3.1.3 Delta Specs

**定义**：描述"相对于当前规格正在变化什么"的规格文档。

**Delta 格式**：

```markdown
# Delta for Auth: Add Two-Factor Authentication

## ADDED Requirements

### Requirement: Two-Factor Authentication
The system MUST support TOTP-based two-factor authentication.

#### Scenario: 2FA enrollment
- **Given** a user without 2FA enabled
- **When** the user enables 2FA in settings
- **Then** a QR code is displayed for authenticator app setup

## MODIFIED Requirements

### Requirement: Session Expiration
The system MUST expire sessions after 15 minutes of inactivity.
*(Previously: 30 minutes)*

## REMOVED Requirements

### Requirement: Remember Me
*(Deprecated in favor of 2FA. Users should re-authenticate each session.)*
```

**Delta 的优势**：

1. **清晰性**：直接显示什么在变化
2. **避免冲突**：多个变更可以触及同一规格文件，只要修改不同的需求
3. **审查效率**：审查者看到变更，而非未变更的上下文
4. **适配现有代码**：大多数工作修改现有行为，Delta 使修改成为一等公民

### 3.2 OpenSpec 工作流

OpenSpec 提供了一系列斜杠命令（slash commands）来管理工作流。

#### 阶段 1：New（/opsx:new）

**目的**：创建新规格

**输入**：高层需求描述

**输出**：
- 规格文档（spec.md）
- 功能分支

**LLM 应用**：
- 辅助需求澄清
- 生成规格结构
- 提出探索性问题

**示例**：

```bash
/opsx:new Add user authentication with JWT tokens
```

**生成的结构**：

```
changes/add-user-auth/
├── proposal.md
├── specs/
│   └── auth/
│       └── spec.md
└── .openspec.yaml
```

#### 阶段 2：Fast Forward（/opsx:ff）

**目的**：更新和细化规格

**输入**：反馈和新需求

**输出**：更新的规格文档

**LLM 应用**：
- 分析变更影响
- 生成 Delta Spec
- 更新相关文档

**示例**：

```bash
/opsx:ff Add 2FA requirement to the auth spec
```

**生成的文件**：

```
changes/add-user-auth/
├── proposal.md
├── design.md          # 新增
├── tasks.md           # 新增
└── specs/
    └── auth/
        └── spec.md    # 更新（Delta Spec）
```

#### 阶段 3：Apply（/opsx:apply）

**目的**：基于规格生成实现

**输入**：批准的规格

**输出**：代码、测试、文档

**LLM 应用**：
- 从规格生成代码
- 生成测试用例
- 更新文档

**示例**：

```bash
/opsx:apply Implement the authentication system
```

**执行过程**：

```
1. 读取规格（specs/auth/spec.md）
2. 检查依赖（proposal.md, design.md）
3. 执行任务（tasks.md）
4. 生成代码和测试
5. 验证实现
```

#### 阶段 4：Archive（/opsx:archive）

**目的**：归档完成的规格

**输入**：完成的实现

**输出**：归档的规格和元数据

**LLM 应用**：
- 生成总结报告
- 提取经验教训
- 更新项目知识库

**示例**：

```bash
/opsx:archive add-user-auth
```

**归档操作**：

```
changes/add-user-auth/
└── specs/
    └── auth/
        └── spec.md    # Delta Spec
                        │
                        ▼ (合并)
                  specs/auth/spec.md  # 主规格（更新）
```

**归档后的结构**：

```
archive/add-user-auth/
├── proposal.md
├── design.md
├── tasks.md
├── implementation.md    # 实施总结
└── lessons-learned.md   # 经验教训
```

### 3.3 OpenSpec 的核心哲学

OpenSpec 强调以下四个核心原则，这些原则指导了工具的设计和使用。

#### 3.3.1 Fluid not rigid（灵活而非僵化）

**含义**：规格应该适应变化，而非僵化的约束。

**实践**：
- 欢迎变更：需求可以随时更新
- 快速迭代：短周期开发，频繁交付
- 持续反馈：每一步都可以获得反馈

**与传统方法对比**：

| 传统方法 | OpenSpec |
|---------|----------|
| 严格的阶段门控 | 可以按任何顺序更新工件 |
| "先规划，再实施，然后完成" | 在构建过程中学习和调整 |
| 变更需要正式的变更请求 | 变更通过 Delta Spec 自然发生 |

**示例**：

```markdown
# 传统瀑布模型
需求 → 设计 → 实施 → 测试 → 部署
（每个阶段有严格的门控，回退困难）

# OpenSpec 的 Fluid 方法
proposal → specs → design → tasks → implement
（随时可以回到任何工件，双向更新）
```

#### 3.3.2 Iterative not waterfall（迭代而非瀑布）

**含义**：通过迭代逐步完善，而非一次性完成。

**实践**：
- 短周期开发：每次迭代聚焦一个功能
- 频繁交付：每个变更都可独立部署
- 持续改进：基于反馈不断优化

**示例**：

```
迭代 1：基础认证（用户名 + 密码）
  ├── proposal.md
  ├── specs/auth/spec.md
  └── implementation/

迭代 2：添加 2FA
  ├── proposal.md
  ├── specs/auth/spec.md (Delta Spec)
  └── implementation/

迭代 3：优化性能
  ├── proposal.md
  ├── specs/auth/spec.md (Delta Spec)
  └── implementation/
```

**优势**：
- 早期获得反馈
- 风险逐步降低
- 价值持续交付

#### 3.3.3 Easy not complex（简单而非复杂）

**含义**：保持工具和流程简单，减少摩擦。

**实践**：
- 最小化模板：只保留必要字段
- 自动化重复任务：减少手动操作
- 秒级初始化：立即可工作

**示例**：

```bash
# 快速开始
/opsx:new Add feature X
# → 秒级创建变更文件夹

# 快速推进
/opsx:ff
# → 一次性创建所有规划文档

# 快速归档
/opsx:archive
# → 一键合并和归档
```

**设计原则**：
- 约定优于配置
- 可选的定制（仅在需要时）
- 清晰的命名约定

#### 3.3.4 Brownfield-first（遗留优先）

**含义**：优先考虑现有代码库的集成，而非仅支持全新项目。

**实践**：
- 理解现有架构：基于增量（delta-based）的方法
- 增量式添加功能：描述对现有行为的修改
- 最小化破坏性变更：保持向后兼容

**示例**：

```markdown
# Greenfield（全新项目）
specs/
└── auth/
    └── spec.md          # 从零开始的规格

# Brownfield（遗留系统）
specs/
└── auth/
    └── spec.md          # 现有规格

changes/add-2fa/
└── specs/
    └── auth/
        └── spec.md      # Delta Spec（仅描述变更）
```

**Delta Spec 的优势**：

```
场景：在现有认证系统中添加 2FA

传统方法：重写整个规格（大量重复）
OpenSpec：只写 Delta Spec（清晰、高效）

## ADDED
- 2FA 相关需求

## MODIFIED
- 会话过期时间（30 → 15 分钟）

## REMOVED
- "记住我"功能
```

---

## 四、Spec Kit 的 SpecDD 实现

### 4.1 Spec Kit 概述

**定位**：GitHub 团队的 SpecDD 工具包

**特点**：
- 可执行的规格：规格直接生成实现
- AI 代理集成：支持 19+ 种 AI 编程工具
- 完整的工作流自动化：从规格到代码

**核心哲学**：

1. **意图驱动开发**（Intent-driven development）
   - 规格定义"what"（做什么）在"how"（如何做）之前
   - 从用户需求和业务价值出发

2. **丰富的规格创建**（Rich specification creation）
   - 使用护栏和组织原则创建详细规格
   - 避免模糊不清的需求

3. **多步细化**（Multi-step refinement）
   - 不依赖一次性的代码生成
   - 通过多个步骤逐步细化需求

4. **依赖 AI 模型能力**（Heavy reliance on AI）
   - 充分利用先进的 AI 模型进行规格解释
   - AI 代理负责从规格生成实现

### 4.2 Spec Kit 的核心模板

Spec Kit 提供了 4 个核心模板文件，每个文件都有特定的用途和结构。

#### 4.2.1 Spec Template（规格模板）

**用途**：定义功能需求和用户故事

**关键组成部分**：

##### 1. 用户故事和测试（User Scenarios & Testing）- **强制性**

每个用户故事包含：

```markdown
### User Story 1 - 用户账户创建 (Priority: P1)

作为一个新用户，
我想要创建一个账户，
以便我可以使用系统的功能。

**Why this priority**: 账户创建是使用系统的基础功能，阻塞所有其他功能。

**Independent Test**: 创建测试用户，尝试注册，验证账户创建成功且可以登录。

**Acceptance Scenarios**:
1. **Given** 用户在注册页面，**When** 提交有效的用户名和密码，**Then** 账户创建成功并跳转到登录页面
2. **Given** 用户在注册页面，**When** 提交已存在的用户名，**Then** 显示错误提示"用户名已存在"
3. **Given** 用户在注册页面，**When** 密码少于 8 个字符，**Then** 显示错误提示"密码至少需要 8 个字符"
```

**关键要素**：
- **Priority**: P1（最高）、P2、P3（最低）
- **Why this priority**: 解释价值和优先级理由
- **Independent Test**: 如何独立测试此故事
- **Acceptance Scenarios**: 使用 Given-When-Then 格式的验收场景

##### 2. 功能需求（Functional Requirements）- **强制性**

```markdown
### Functional Requirements

- **FR-001**: System MUST allow users to create accounts with unique username
- **FR-002**: System MUST enforce minimum password length of 8 characters
- **FR-003**: System MUST hash passwords using bcrypt before storage
- **FR-004**: System MUST authenticate users with username and password
- **FR-005**: System MUST issue JWT token upon successful authentication
- **[NEEDS CLARIFICATION: Password reset mechanism]**: System MUST support password reset
```

**特别标注**：对于未明确的需求，使用 `[NEEDS CLARIFICATION: ...]` 标记

##### 3. 成功标准（Success Criteria）- **强制性**

```markdown
### Success Criteria

### Measurable Outcomes
- **SC-001**: User can successfully create account and login within 30 seconds
- **SC-002**: System rejects invalid credentials with clear error message
- **SC-003**: Password requirements are enforced during registration
- **SC-004**: Authentication fails less than 0.1% of time with valid credentials
```

#### 4.2.2 Plan Template（计划模板）

**用途**：创建技术实现计划

**关键组成部分**：

##### 1. 技术上下文（Technical Context）

**必填字段**：

```markdown
## Technical Context

**Language/Version**: Python 3.11 or NEEDS CLARIFICATION
**Primary Dependencies**: FastAPI, SQLAlchemy, bcrypt
**Storage**: PostgreSQL or NEEDS CLARIFICATION
**Testing**: pytest
**Target Platform**: Linux server or NEEDS CLARIFICATION
**Project Type**: single (single/web/mobile)
**Performance Goals**: < 100ms response time for authentication
**Constraints**: Must comply with OWASP security guidelines
**Scale/Scope**: Support up to 10,000 concurrent users
```

**特点**：使用 `NEEDS CLARIFICATION` 标记未明确的技术决策

##### 2. 宪法检查（Constitution Check）

```markdown
## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Security
- [ ] Password hashing uses bcrypt (Constitution: Security)
- [ ] JWT tokens have expiration (Constitution: Security)
- [ ] SQL injection protection (Constitution: Security)

### Performance
- [ ] Authentication response time < 100ms (Constitution: Performance)
- [ ] Database queries are optimized (Constitution: Performance)

### Code Quality
- [ ] Test coverage > 80% (Constitution: Code Quality)
- [ ] Follow PEP 8 style guide (Constitution: Code Quality)
```

**作用**：确保技术方案符合项目宪法的约束

##### 3. 项目结构（Project Structure）

**文档结构**：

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

#### 4.2.3 Tasks Template（任务模板）

**用途**：生成可执行的任务列表

**关键组成部分**：

##### 1. 任务格式规范

```markdown
## Format: `[ID] [P?] [Story] Description`
```

- **[P]**: 可并行运行（不同文件，无依赖）
- **[Story]**: 所属用户故事（US1、US2、US3）
- 包含精确文件路径

##### 2. 阶段组织（Phase Organization）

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

**示例**：

```markdown
# Implementation Tasks

## Phase 1: Setup

- [ ] T010 [P] [Setup] Create project structure
- [ ] T011 [P] [Setup] Setup Python virtual environment
- [ ] T012 [P] [Setup] Initialize Git repository
- [ ] T013 [Setup] Configure pytest

## Phase 2: Foundational

- [ ] T020 [P] [Foundation] Create database models (User, Session)
- [ ] T021 [P] [Foundation] Setup database connection
- [ ] T022 [P] [Foundation] Implement password hashing utilities
- [ ] T023 [Foundation] Setup JWT token handling

## Phase 3: User Story 1 - Account Creation

**Goal**: Users can create accounts with unique username and password.

**Independent Test**: Manual test through registration endpoint.

### Test Tasks (TDD)
- [ ] T030 [P] [US1] Test account creation success
- [ ] T031 [P] [US1] Test duplicate username rejection
- [ ] T032 [P] [US1] Test password validation

### Implementation Tasks
- [ ] T033 [US1] Implement registration endpoint (depends on T020, T021, T022)
- [ ] T034 [US1] Add username uniqueness check (depends on T033)
- [ ] T035 [US1] Add password validation (depends on T033)

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently.

## Phase 4: User Story 2 - Login

**Goal**: Users can login with username and password and receive JWT token.

**Independent Test**: Manual test through login endpoint.

### Test Tasks (TDD)
- [ ] T040 [P] [US2] Test login success
- [ ] T041 [P] [US2] Test invalid credentials rejection
- [ ] T042 [P] [US2] Test JWT token generation

### Implementation Tasks
- [ ] T043 [US2] Implement login endpoint (depends on T020, T021, T023)
- [ ] T044 [US2] Add password verification (depends on T043)
- [ ] T045 [US2] Add JWT token generation (depends on T043)

**Checkpoint**: At this point, User Story 2 should be fully functional and testable independently.

## Final Phase: Polish

- [ ] T100 [Polish] Add API documentation (OpenAPI/Swagger)
- [ ] T101 [Polish] Add logging and monitoring
- [ ] T102 [Polish] Security audit and hardening
- [ ] T103 [Polish] Performance testing and optimization
```

### 4.3 Spec Kit 的 7 步工作流

Spec Kit 提供了清晰的 7 步工作流，从建立项目原则到最终实现。

#### STEP 1: Constitution（建立项目原则）

**命令**：`/speckit.constitution`

**输出**：`.specify/memory/constitution.md`

**目的**：定义项目治理原则和开发指南

**LLM 应用**：询问项目价值观、编码标准、质量要求

**示例**：

```markdown
# Project Constitution

## Values
- Code quality over speed
- Test coverage > 80%
- User experience consistency
- Security by default

## Technical Constraints
- Use TypeScript for type safety
- Follow ESLint rules
- No external dependencies without review
- Prefer built-in Node.js APIs over third-party libraries

## Quality Gates
- All PRs must pass CI
- Code review required
- Performance budget: < 3s load time
- Security scan required

## Development Guidelines
- Write tests before implementation (TDD)
- Keep functions small and focused
- Use meaningful variable names
- Document complex logic
```

**为什么需要 Constitution？**
- 为所有后续技术决策提供指导
- 避免每次都重新讨论基本原则
- 确保团队一致性

#### STEP 2: Specify（创建功能规格）

**命令**：`/speckit.specify`

**输入**：功能描述

**输出**：`specs/###-feature-name/spec.md`

**LLM 应用**：
- 澄清用户需求
- 生成用户故事
- 定义功能需求

**示例**：

```markdown
/speckit.specify Build a user authentication system with registration, login, and password reset features
```

**生成的 spec.md 包含**：
- 用户故事（P1/P2/P3 优先级）
- 功能需求（使用 MUST/SHOULD/MAY）
- 成功标准
- 验收场景

**重点**：明确描述"what"和"why"，**不要关注技术栈**

#### STEP 3: Clarify（澄清规格）- **关键步骤**

**命令**：`/speckit.clarify`

**时机**：在 Plan 之前

**目的**：结构化地澄清不明确的部分

**LLM 应用**：
- 序列化提问
- 基于覆盖率的澄清
- 生成审查清单

**为什么 Clarify 很重要？**

```
没有 Clarify：
spec.md → plan.md → implementation → 发现需求模糊 → 返工（成本高）

有 Clarify：
spec.md → clarify → 完善的 spec.md → plan.md → implementation（一次成功）
```

**示例输出**：

```markdown
# Clarification Report

## Questions to Resolve

### 1. Password Reset Mechanism
**Status**: [NEEDS CLARIFICATION: Password reset mechanism]

**Questions**:
- Should password reset use email or SMS?
- Should reset links expire? If so, after how long?
- Should old passwords be reused?

**Recommendation**:
- Use email-based reset
- Reset links expire after 1 hour
- Prevent reuse of last 5 passwords

### 2. Session Management
**Status**: [NEEDS CLARIFICATION: Session expiration]

**Questions**:
- Should sessions expire after inactivity? If so, after how long?
- Should "remember me" feature be implemented?

**Recommendation**:
- Sessions expire after 30 minutes of inactivity
- Implement "remember me" with 7-day expiration

## Review Checklist

- [ ] All user stories have clear acceptance scenarios
- [ ] All functional requirements are unambiguous
- [ ] Success criteria are measurable
- [ ] No [NEEDS CLARIFICATION] tags remaining
```

**关键态度**：不要将第一次尝试视为最终版本

#### STEP 4: Plan（生成技术计划）

**命令**：`/speckit.plan`

**输入**：技术栈选择

**输出**：
- `plan.md`
- `research.md`
- `data-model.md`
- `quickstart.md`
- `contracts/`

**LLM 应用**：
- 选择技术栈
- 设计架构
- 生成数据模型

**示例**：

```markdown
/speckit.plan Use Python with FastAPI, PostgreSQL for database, bcrypt for password hashing, and JWT for tokens
```

**生成的文件包含**：
- 技术上下文（Language/Version, Dependencies 等）
- 宪法检查（验证符合 Constitution）
- 项目结构（根据项目类型选择）
- 数据模型定义
- API 契约（contracts/）

#### STEP 5: Validate（验证计划）

**命令**：手动审查

**目的**：避免遗漏和过度设计

**检查项**：
- 技术决策合理性
- 组件必要性
- 依赖关系正确性

**示例检查清单**：

```markdown
# Plan Validation Checklist

## Technical Decisions
- [ ] Is Python 3.11 appropriate for the requirements?
- [ ] Is FastAPI the best choice for the API framework?
- [ ] Is PostgreSQL necessary or would SQLite suffice?
- [ ] Are all dependencies justified?

## Component Necessity
- [ ] Is each component in the architecture necessary?
- [ ] Are there any over-engineered solutions?
- [ ] Can the design be simplified?

## Dependencies
- [ ] Are dependencies correctly identified?
- [ ] Are there circular dependencies?
- [ ] Is the phase sequencing logical?

## Constitution Compliance
- [ ] Does the plan comply with security guidelines?
- [ ] Does the plan meet performance goals?
- [ ] Does the plan follow quality standards?
```

**关键提示**：检查是否有过度设计的组件（AI 可能过度热衷）

#### STEP 6: Tasks（生成任务分解）

**命令**：`/speckit.tasks`

**输出**：`tasks.md`

**LLM 应用**：
- 按用户故事分解任务
- 标记并行任务 `[P]`
- 管理依赖关系

**生成的 tasks.md 包含**：
- Phase 1: Setup
- Phase 2: Foundational
- Phase 3+: User Stories（按优先级）
- Final Phase: Polish

**关键特性**：
- 每个用户故事独立可测试
- 检查点（Checkpoint）验证
- 明确的依赖关系

#### STEP 7: Implement（执行实现）

**命令**：`/speckit.implement`

**过程**：
- 验证前置条件
- 按顺序执行任务
- 遵循 TDD 方法

**LLM 应用**：
- 生成代码实现
- 生成测试代码
- 处理错误和修复

**执行流程**：

```
1. 验证前置条件
   ├── constitution.md exists?
   ├── spec.md approved?
   ├── plan.md validated?
   └── tasks.md ready?

2. 执行任务
   ├── Phase 1: Setup
   ├── Phase 2: Foundational
   ├── Phase 3+: User Stories
   └── Final Phase: Polish

3. 遵循 TDD
   ├── Write test first
   ├── Run test (fail)
   ├── Write implementation
   └── Run test (pass)

4. 处理错误
   ├── If test fails: fix code
   ├── If error occurs: debug
   └── If dependency issue: resolve
```

### 4.4 Spec Kit 的关键概念

Spec Kit 引入了一些独特的概念，这些概念在 SpecDD 实践中非常重要。

#### 4.4.1 宪法（Constitution）

**定义**：项目治理原则文档

**位置**：`.specify/memory/constitution.md`

**作用**：
- 指导所有技术决策
- 定义代码标准
- 设置质量门禁

**示例**：

```markdown
# Project Constitution

## Values
- Code quality over speed
- Test coverage > 80%
- User experience consistency
- Security by default

## Technical Constraints
- Use Python 3.11+ for type hints
- Follow PEP 8 style guide
- No external dependencies without security review
- Prefer async/await for I/O operations

## Quality Gates
- All PRs must pass CI (pytest + mypy + black)
- Code review required from at least one team member
- Performance budget: API responses < 200ms (p95)
- Security scan required for external dependencies

## Development Guidelines
- Write tests before implementation (TDD)
- Keep functions under 50 lines
- Use type hints for all public functions
- Document complex algorithms with examples
- Error messages must be actionable

## Architecture Principles
- Prefer composition over inheritance
- Separate business logic from API layer
- Use dependency injection for testability
- Minimize external service coupling
```

**为什么需要 Constitution？**
- 避免在每个功能中重新讨论基本原则
- 为 AI 提供明确的约束和指导
- 确保团队一致性
- 作为 Constitution Check 的基准

#### 4.4.2 用户故事优先级

**P1**：最高优先级，MVP 必需
- 阻塞其他功能
- 必须在第一次发布中完成
- 示例：用户注册、登录

**P2**：中等优先级，重要但非阻塞
- 提升用户体验
- 可在第二次发布中完成
- 示例：密码重置、个人资料编辑

**P3**：最低优先级，Nice-to-have
- 增值功能
- 可在后续迭代中完成
- 示例：主题切换、高级搜索

**优先级决策矩阵**：

| 影响 | 紧急 | 优先级 |
|------|------|--------|
| 阻塞其他功能 | 是 | P1 |
| 核心用户体验 | 是 | P1 |
| 提升体验 | 是 | P2 |
| 增值功能 | 否 | P3 |

#### 4.4.3 独立测试（Independent Test）

**概念**：每个用户故事必须可独立测试

**目的**：
- 验证增量交付
- 支持并行开发
- 降低集成风险

**示例**：

```markdown
### User Story 1 - 账户创建 (Priority: P1)

**Independent Test**:
1. 启动应用
2. 访问 /register 端点
3. 提交有效的用户名和密码
4. 验证返回 201 Created
5. 尝试使用相同用户名再次注册
6. 验证返回 409 Conflict

**Expected Outcome**: 用户可以创建账户，系统拒绝重复用户名
```

**为什么独立测试很重要？**

```
没有独立测试：
US1 + US2 + US3 → 一起测试 → 发现问题 → 难以定位哪个故事有问题

有独立测试：
US1 → 独立测试 ✅
US2 → 独立测试 ✅
US3 → 独立测试 ❌ → 问题定位在 US3
```

#### 4.4.4 澄清阶段（Clarify Phase）

**重要性**：减少下游返工

**方法**：
- 使用 `/speckit.clarify` 命令
- 结构化提问
- 基于覆盖率的澄清

**示例**：

```markdown
# Clarification Report

## Coverage Analysis

### User Stories
- [x] User Story 1 - Account Creation (P1)
  - [x] Acceptance scenarios defined
  - [x] Independent test method defined
  - [ ] Password complexity rules [NEEDS CLARIFICATION]

- [x] User Story 2 - Login (P1)
  - [x] Acceptance scenarios defined
  - [x] Independent test method defined
  - [ ] Session expiration policy [NEEDS CLARIFICATION]

### Functional Requirements
- [x] FR-001 to FR-005 defined
- [ ] FR-006 password reset [NEEDS CLARIFICATION]

## Questions

### 1. Password Complexity Rules
**Current**: [NEEDS CLARIFICATION: Password complexity rules]

**Options**:
- A: Minimum 8 characters, no other requirements
- B: Minimum 8 characters + uppercase + lowercase + number + special
- C: Minimum 12 characters, entropy-based check

**Recommendation**: Option B (balanced security and usability)

### 2. Session Expiration Policy
**Current**: [NEEDS CLARIFICATION: Session expiration policy]

**Options**:
- A: No expiration (remember me by default)
- B: Expire after 30 minutes of inactivity
- C: Expire after 24 hours regardless of activity

**Recommendation**: Option B (security best practice)

## Action Items

1. [ ] Stakeholder approves password complexity rules (Option B)
2. [ ] Stakeholder approves session expiration policy (Option B)
3. [ ] Update spec.md with approved requirements
4. [ ] Remove [NEEDS CLARIFICATION] tags
```

**态度**：不要将第一次尝试视为最终版本

**成本对比**：

```
澄清阶段（Plan 前）:
时间: 1-2 小时
成本: 低
影响: 零代码返工

不澄清（Implement 后发现）:
时间: 数天到数周
成本: 高（代码重写、测试重做）
影响: 延期、团队士气下降
```

---

## 五、SpecDD 在 LLM 编程中的应用

### 5.1 SpecDD 与 LLM 的结合点

#### 5.1.1 规格作为 LLM 输入

**优势**：
- 明确的上下文：LLM 知道要做什么
- 结构化的需求：LLM 可以系统化处理
- 可验证的输出：可以检查代码是否满足规格

**实践**：

```markdown
# 提示模板

你是一个资深的 [语言] 开发者。
请基于以下规格实现功能：

[粘贴 spec.md]

## 要求

1. 实现所有 P1 优先级的功能需求
2. 遵循以下技术栈：
   - Language: [语言/版本]
   - Framework: [框架]
   - Database: [数据库]

3. 确保测试覆盖所有验收场景

4. 在代码注释中标注对应的需求 ID（如 # Implements FR-001）

5. 遵循以下代码标准：
   - [代码标准 1]
   - [代码标准 2]

## 输出

请提供：
1. 实现代码（标注需求 ID）
2. 测试代码（覆盖所有验收场景）
3. 简要的实现说明
```

**效果对比**：

| 无 SpecDD | 有 SpecDD |
|-----------|-----------|
| "帮我写个用户登录" | "基于 spec.md 实现 FR-004 到 FR-006" |
| LLM 猜测需求 | LLM 知道确切需求 |
| 反复修改 | 一次实现 |
| 测试缺失 | 测试完整 |

#### 5.1.2 LLM 辅助规格创建

**头脑风暴**：探索需求

```markdown
我想要构建一个用户认证系统。

请帮我探索以下方面：
1. 需要哪些用户故事？
2. 每个故事的验收场景是什么？
3. 可能遗漏哪些需求？
4. 有哪些安全考虑？
```

**结构化**：组织需求

```markdown
以下是我收集的需求（杂乱列表）：

[杂乱的需求列表]

请将其组织成：
1. 用户故事（按优先级 P1/P2/P3）
2. 功能需求（使用 FR-XXX ID）
3. 验收场景（Given-When-Then 格式）
4. 成功标准
```

**澄清**：提问和细化

```markdown
这是我的规格初稿：

[初稿]

请分析并：
1. 找出所有 [NEEDS CLARIFICATION] 的部分
2. 为每个不清晰的部分生成问题
3. 提供推荐答案
4. 生成审查清单
```

**审查**：检查完整性

```markdown
请审查以下规格：

[规格文档]

检查：
1. 所有用户故事是否有清晰的验收场景？
2. 功能需求是否使用 MUST/SHOULD/MAY 关键字？
3. 成功标准是否可衡量？
4. 是否有遗漏的需求？
5. 是否有冲突的需求？
```

#### 5.1.3 LLM 生成 Delta Spec

**场景**：功能变更请求

```markdown
当前规格：
[粘贴当前 spec.md]

变更请求：
[描述变更]

请生成 Delta Spec，包括：
1. **ADDED**: 新增的需求
2. **MODIFIED**: 修改的现有需求（说明之前的内容）
3. **REMOVED**: 移除的需求（说明原因）
```

**示例**：

```markdown
# 输入

当前规格：
- FR-001: 用户可以创建账户
- FR-002: 密码至少 8 个字符
- FR-003: 用户可以登录
- FR-004: 密码会话 30 分钟过期

变更请求：添加双因素认证（2FA）

# 输出（Delta Spec）

## ADDED Requirements

- **FR-005**: System MUST support TOTP-based two-factor authentication
- **FR-006**: System MUST generate QR code for 2FA setup
- **FR-007**: System MUST require 2FA code for login

#### Scenario: 2FA enrollment
- **Given** a user without 2FA enabled
- **When** the user enables 2FA in settings
- **Then** a QR code is displayed
- **And** the user must verify a code to complete enrollment

## MODIFIED Requirements

### Requirement: Session Expiration
- **FR-004**: System MUST expire sessions after 15 minutes of inactivity.
*(Previously: 30 minutes)*

**Reason**: 2FA provides additional security, shorter session timeout is acceptable.

## REMOVED Requirements

### Requirement: Remember Me
*(Deprecated in favor of 2FA. Users should re-authenticate each session for better security.)*
```

### 5.2 实践工作流

#### 工作流 1：新功能开发

```
1. Constitution（如需要）
   └── /speckit.constitution

2. Specify：创建功能规格
   └── /speckit.specify Build a user authentication system

3. Clarify：澄清不明确部分（关键！）
   └── /speckit.clarify

4. Plan：生成技术计划
   └── /speckit.plan Use Python with FastAPI...

5. Validate：人工审查
   └── 检查 plan.md 和 data-model.md

6. Tasks：分解任务
   └── /speckit.tasks

7. Implement：LLM 生成代码
   └── /speckit.implement

8. Test：运行测试
   └── pytest

9. Review：代码审查
   └── 检查代码质量和需求覆盖

10. Deploy：部署
    └── 部署到测试环境
```

#### 工作流 2：Bug 修复

```
1. 创建 Bug 规格
   └── 描述 Bug 表现和根因

2. 分析根因
   └── 使用 LLM 分析代码和日志

3. 生成修复计划
   └── /speckit.plan Fix approach: [描述修复方法]

4. 生成 Delta Spec
   └── 标记 MODIFIED requirements（修复的需求）

5. LLM 生成修复代码
   └── "基于 Delta Spec 生成修复代码"

6. 测试验证
   └── 运行测试 + 回归测试

7. 代码审查
   └── 确认修复有效且无副作用
```

#### 工作流 3：代码重构

```
1. 创建重构规格（Delta Spec）
   └── 描述重构目标（性能、可维护性等）

2. 分析影响范围
   └── 使用 LLM 识别受影响的模块

3. 生成重构计划
   └── /speckit.plan Refactoring strategy: [描述策略]

4. LLM 生成重构代码
   └── "基于计划重构，确保功能需求不变"

5. 测试验证
   └── 运行测试确保无回归

6. 性能对比
   └── 比较重构前后的性能指标
```

### 5.3 最佳实践

#### 5.3.1 规格编写最佳实践

- ✅ 使用结构化模板
- ✅ 明确优先级（P1/P2/P3）
- ✅ 定义验收标准（Given-When-Then）
- ✅ 标记不明确部分 `[NEEDS CLARIFICATION]`
- ✅ 包含独立测试方法
- ✅ 使用 RFC 2119 关键字（MUST, SHOULD, MAY）

#### 5.3.2 与 LLM 交互最佳实践

- ✅ 提供完整的规格上下文
- ✅ 明确技术约束
- ✅ 要求代码关联需求 ID
- ✅ 请求测试用例
- ✅ 迭代和反馈

**示例提示**：

```markdown
请基于以下规格生成代码：

[完整规格]

## 技术约束
- Language: Python 3.11
- Framework: FastAPI
- Database: PostgreSQL

## 代码要求
1. 在函数文档字符串中标注需求 ID（如 # Implements FR-001）
2. 生成对应的测试用例
3. 遵循 PEP 8 代码风格
4. 添加类型提示

## 测试要求
1. 使用 pytest
2. 覆盖所有验收场景
3. 测试函数命名：test_<requirement_id>_<description>
```

#### 5.3.3 变更管理最佳实践

- ✅ 使用 Delta Spec
- ✅ 审查和批准流程
- ✅ 版本控制
- ✅ 影响分析
- ✅ 回滚计划

### 5.4 常见陷阱和解决方案

#### 陷阱 1：规格过于详细

**问题**：陷入细节，灵活性降低

**表现**：
- 规格文档包含实现细节
- LLM 失去创造性空间
- 难以适应变化

**解决方案**：
- 从高层开始
- 渐进式细化
- 保持规格 Fluid（OpenSpec 哲学）

```markdown
# ❌ 过于详细的规格

## FR-001: User Registration
System MUST create account with:
- Function: create_account(username, password)
- SQL: INSERT INTO users (username, password_hash) VALUES (?, ?)
- Validation: username regex ^[a-zA-Z0-9_]{3,20}$
- Hash: bcrypt with 12 rounds

# ✅ 适当的抽象级别

## FR-001: User Registration
System MUST allow users to create accounts with unique username and secure password.

#### Scenario: Successful registration
- **Given** a user with valid username and password
- **When** the user submits registration form
- **Then** account is created
- **And** user can login with credentials
```

#### 陷阱 2：忽略澄清阶段

**问题**：需求模糊，反复修改

**表现**：
- 直接从 Specify 跳到 Plan
- 实现时发现需求不清晰
- 大量返工

**解决方案**：
- 重视 Clarify 步骤
- 结构化提问
- 生成审查清单

```markdown
# ❌ 跳过 Clarify

/speckit.specify Build authentication system
/speckit.plan Use FastAPI...
# → 实现时发现密码重置机制不明确 → 返工

# ✅ 重视 Clarify

/speckit.specify Build authentication system
/speckit.clarify
# → 发现 5 个需要澄清的问题
# → 利益相关者回答
# → 更新规格
/speckit.plan Use FastAPI...
# → 实现顺利，无返工
```

#### 陷阱 3：规格与代码不同步

**问题**：规格过时，失去真相来源地位

**表现**：
- 代码变更后未更新规格
- 规格描述与实际行为不一致
- 团队失去对规格的信任

**解决方案**：
- 代码变更从规格开始
- 自动化同步工具
- 定期审查

```markdown
# ❌ 规格与代码不同步

spec.md: FR-001 密码至少 8 个字符
代码: 密码至少 12 个字符（修改后未更新规格）
# → 团队困惑：到底哪个是正确的？

# ✅ 保持同步

1. 变更请求：密码要求改为 12 个字符
2. 更新 Delta Spec: MODIFIED FR-001
3. 审查和批准
4. 应用代码变更
5. 验证一致性
```

#### 陷阱 4：过度依赖 LLM

**问题**：缺少人工审查

**表现**：
- 完全接受 LLM 生成的代码
- 未进行代码审查
- 引入安全和质量问题

**解决方案**：
- 关键决策人工参与
- 代码审查必不可少
- 保持技术判断力

```markdown
# ❌ 过度依赖 LLM

1. LLM 生成代码
2. 直接部署
3. 生产环境出问题

# ✅ 人工审查

1. LLM 生成代码
2. 人工代码审查
   - 安全性检查
   - 性能评估
   - 代码质量
3. 测试验证
4. 部署
```

---

## 六、案例研究

### 6.1 案例 1：用户认证系统

#### 场景

实现完整的用户认证系统，包括注册、登录和密码重置。

#### SpecDD 应用

**Step 1: Specify**

```markdown
# Feature Specification: User Authentication

## User Stories

### User Story 1 - 账户创建 (Priority: P1)
作为一个新用户，我想要创建账户，以便使用系统功能。

**Acceptance Scenarios**:
1. **Given** 有效用户名和密码，**When** 提交注册，**Then** 创建成功
2. **Given** 重复用户名，**When** 提交注册，**Then** 显示错误
3. **Given** 短密码（< 8 字符），**When** 提交注册，**Then** 显示错误

### User Story 2 - 用户登录 (Priority: P1)
作为一个注册用户，我想要登录，以便访问我的账户。

**Acceptance Scenarios**:
1. **Given** 有效凭据，**When** 提交登录，**Then** 返回 JWT token
2. **Given** 无效凭据，**When** 提交登录，**Then** 显示错误

### User Story 3 - 密码重置 (Priority: P2)
作为一个用户，我想要重置密码，以便恢复账户访问。

**Acceptance Scenarios**:
1. **Given** 注册邮箱，**When** 请求重置，**Then** 发送重置邮件
2. **Given** 有效重置链接，**When** 设置新密码，**Then** 密码更新成功

## Functional Requirements

- **FR-001**: System MUST allow users to create accounts with unique username
- **FR-002**: System MUST enforce minimum password length of 8 characters
- **FR-003**: System MUST hash passwords using bcrypt
- **FR-004**: System MUST authenticate users with username and password
- **FR-005**: System MUST issue JWT token upon successful login
- **FR-006**: System MUST support password reset via email
```

**Step 2: Plan**

```markdown
# Implementation Plan

## Technical Context

**Language/Version**: Python 3.11
**Primary Dependencies**: FastAPI, SQLAlchemy, bcrypt, PyJWT
**Storage**: PostgreSQL
**Testing**: pytest

## Data Model

```python
class User(Base):
    id: UUID (PK)
    username: String (unique)
    password_hash: String
    email: String
    created_at: DateTime
    updated_at: DateTime

class PasswordReset(Base):
    id: UUID (PK)
    user_id: UUID (FK)
    token: String (unique)
    expires_at: DateTime
    used: Boolean
```

## Architecture

```
auth/
├── models.py          # User, PasswordReset
├── services.py        # AuthService
├── api/
│   ├── routes.py      # /register, /login, /reset
│   └── schemas.py     # Request/Response models
└── utils/
    └── security.py    # JWT, password hashing
```
```

**Step 3: Tasks**

```markdown
# Implementation Tasks

## Phase 1: Setup
- [ ] T010 [P] Create project structure
- [ ] T011 [P] Setup database connection

## Phase 2: Foundational
- [ ] T020 [P] Create User model
- [ ] T021 [P] Create PasswordReset model
- [ ] T022 [P] Implement password hashing utilities
- [ ] T023 [P] Setup JWT token handling

## Phase 3: User Story 1 - Account Creation
- [ ] T030 [P] Test account creation success
- [ ] T031 [P] Test duplicate username rejection
- [ ] T032 [P] Test password validation
- [ ] T033 [US1] Implement registration endpoint
- [ ] T034 [US1] Add username uniqueness check
- [ ] T035 [US1] Add password validation

**Checkpoint**: User can successfully create account and login

## Phase 4: User Story 2 - Login
- [ ] T040 [P] Test login success
- [ ] T041 [P] Test invalid credentials
- [ ] T042 [P] Test JWT token generation
- [ ] T043 [US2] Implement login endpoint
- [ ] T044 [US2] Add password verification
- [ ] T045 [US2] Add JWT token generation

**Checkpoint**: User can login and receive JWT token

## Phase 5: User Story 3 - Password Reset
- [ ] T050 [P] Test password reset request
- [ ] T051 [P] Test password reset completion
- [ ] T052 [US3] Implement password reset request
- [ ] T053 [US3] Implement password reset completion

**Checkpoint**: User can reset password via email
```

**Step 4: Implement**

使用 LLM 基于规格和任务生成代码：

```python
# Implements FR-001, FR-002, FR-003: User account creation
def create_account(username: str, password: str, email: str) -> User:
    """
    Create a new user account.

    Args:
        username: Unique username (FR-001)
        password: Password with minimum 8 characters (FR-002)
        email: User email address

    Returns:
        User: Created user object

    Raises:
        ValueError: If username exists or password too short
    """
    # Validate password length (FR-002)
    if len(password) < 8:
        raise ValueError("Password must be at least 8 characters")

    # Check username uniqueness (FR-001)
    if db.query(User).filter(User.username == username).first():
        raise ValueError("Username already exists")

    # Hash password using bcrypt (FR-003)
    password_hash = hash_password(password)

    user = User(
        username=username,
        password_hash=password_hash,
        email=email
    )

    db.add(user)
    db.commit()

    return user


# Tests for FR-001, FR-002, FR-003
def test_create_account_success():
    """FR-001: System allows creating account with unique username"""
    user = create_account("testuser", "password123", "test@example.com")
    assert user.username == "testuser"

def test_create_account_duplicate_username():
    """FR-001: System prevents duplicate usernames"""
    create_account("testuser", "password123", "test1@example.com")
    with pytest.raises(ValueError, match="already exists"):
        create_account("testuser", "password456", "test2@example.com")

def test_create_account_short_password():
    """FR-002: System enforces minimum password length"""
    with pytest.raises(ValueError, match="at least 8 characters"):
        create_account("testuser", "short", "test@example.com")
```

#### 结果

✅ **清晰的可追踪实现**
- 每个需求都有对应代码（标注需求 ID）
- 测试覆盖所有验收场景
- 文档完整且与代码同步
- 易于维护和扩展

---

### 6.2 案例 2：API 性能优化

#### 场景

优化慢速 API 端点，响应时间从 500ms 降到 < 100ms。

#### SpecDD 应用

**Delta Spec**：

```markdown
# Delta Spec: API Performance Optimization

## MODIFIED Requirements

### Requirement: API Response Time
- **NFR-001**: System MUST respond to authentication requests within 100ms (p95).
*(Previously: 500ms)*

## ADDED Requirements

### Requirement: Caching
- **NFR-002**: System MUST cache frequently accessed data (user sessions, tokens).

### Requirement: Database Optimization
- **NFR-003**: System MUST use database indexes for username lookups.

## MODIFIED Requirements

### Requirement: Password Verification
- **FR-004**: System MUST use bcrypt with 10 rounds (previously: 12) for faster hashing.
*(Trade-off: Slightly reduced security for significant performance gain)*
```

**实施**：

1. **性能分析**：使用 LLM 分析代码找出瓶颈
2. **优化方案**：数据库索引、缓存、算法优化
3. **实施变更**：基于 Delta Spec 生成优化代码
4. **性能测试**：对比优化前后的性能指标

#### 结果

✅ **性能提升 5x**
- 响应时间从 500ms 降到 80ms
- Delta Spec 清晰记录变更
- 性能测试验证改进

---

### 6.3 案例 3：添加新功能到遗留系统

#### 场景

在现有的遗留系统中添加新功能，最小化破坏性变更。

#### SpecDD 应用

**Brownfield-first 方法**：

```markdown
# Delta Spec: Add OAuth Authentication to Legacy System

## ADDED Requirements

### Requirement: OAuth Support
- **FR-007**: System MUST support OAuth 2.0 authentication (Google, GitHub).

### Requirement: Account Linking
- **FR-008**: System MUST allow linking OAuth accounts to existing accounts.

## MODIFIED Requirements

### Requirement: User Model
- **FR-001**: System MUST extend User model to support OAuth identities.
*(Extension: Add oauth_identities field)*

### Requirement: Authentication Method
- **FR-004**: System MUST authenticate via username/password OR OAuth.
*(Extension: Support both methods)*

## Architecture

### Existing System
```
auth/
├── models.py          # User model (username/password)
├── services.py        # AuthService
└── api/
    └── routes.py      # /register, /login
```

### New Components (Minimal Change)
```
auth/
├── models.py          # User model (EXTENDED: oauth_identities)
├── services.py        # AuthService (EXTENDED: OAuth support)
├── oauth/             # NEW: OAuth module
│   ├── providers.py   # OAuth provider handlers
│   └── services.py    # OAuth service
└── api/
    ├── routes.py      # EXTENDED: /oauth/login, /oauth/callback
    └── schemas.py     # EXTENDED: OAuth request/response
```

### Migration Strategy
1. Add oauth_identities field to User table (non-breaking)
2. Add new OAuth endpoints (non-breaking)
3. Extend AuthService to support both methods (non-breaking)
4. Existing username/password login continues to work (no breaking changes)
```

#### 结果

✅ **无破坏性集成**
- 现有功能继续工作
- 新功能通过新端点添加
- Delta Spec 清晰记录扩展
- 数据库迁移向后兼容

---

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

### 7.4 学习资源

- **OpenSpec 文档**：https://github.com/Fission-AI/OpenSpec/tree/main/docs
- **Spec Kit 文档**：https://github.com/github/spec-kit/tree/main/docs
- **SpecDD 最佳实践**：本文档（02-specdd-methodology.md）

---

## 八、总结

### 8.1 核心要点

#### SpecDD 的三大原则

1. **规格优先（Spec First）**
   - 在编写任何代码前，先创建清晰的规格说明
   - 规格是单一真相来源

2. **渐进式细化（Progressive Refinement）**
   - 从高层需求开始，逐步细化到实现细节
   - 支持迭代和反馈

3. **可追踪性（Traceability）**
   - 每个需求都能追溯到代码，每个代码都能追溯到需求
   - 完整的需求-代码-测试链路

#### OpenSpec 的贡献

1. **Delta Spec 概念**
   - 只描述变更部分
   - 清晰的变更历史
   - 易于审查和批准

2. **四阶段工作流**
   - New → Fast Forward → Apply → Archive
   - 灵活而非僵化
   - 支持迭代开发

3. **核心哲学**
   - Fluid not rigid（灵活而非僵化）
   - Iterative not waterfall（迭代而非瀑布）
   - Easy not complex（简单而非复杂）
   - Brownfield-first（遗留优先）

#### Spec Kit 的实践

1. **结构化模板**
   - Spec Template（用户故事、功能需求、成功标准）
   - Plan Template（技术上下文、宪法检查）
   - Tasks Template（按用户故事分阶段）

2. **7 步工作流**
   - Constitution → Specify → **Clarify** → Plan → Validate → Tasks → Implement
   - 澄清阶段（Clarify）是关键

3. **宪法文件概念**
   - 项目治理原则
   - 指导所有技术决策
   - 作为 Constitution Check 的基准

#### 在 LLM 编程中的应用

1. **规格指导代码生成**
   - 为 LLM 提供明确的上下文
   - 减少反复修改

2. **LLM 辅助规格创建**
   - 头脑风暴、结构化、澄清、审查

3. **Delta Spec 管理变更**
   - 清晰的变更历史
   - 易于审查和批准

4. **可追踪的实现过程**
   - 需求 ID 系统
   - 代码注释关联
   - 测试覆盖验证

### 8.2 关键成功因素

- ✅ 明确的规格文档
- ✅ 渐进式细化方法
- ✅ 持续澄清和反馈
- ✅ 严格的需求追踪
- ✅ 适当的工具支持
- ✅ 人工审查和验证
- ✅ 保持规格与代码同步

### 8.3 下一步

1. **阅读后续文档**
   - **03-best-practices.md**：学习 LLM 编程的具体最佳实践
   - **04-mcp-tools.md**：掌握 MCP 工具的使用方法
   - **05-workflows.md**：实践端到端的工作流案例

2. **实践 SpecDD 工作流**
   - 从简单项目开始
   - 使用 Spec Kit 的模板
   - 遵循 7 步工作流
   - 重视 Clarify 阶段

3. **探索工具**
   - 安装和配置 OpenSpec
   - 安装和配置 Spec Kit
   - 集成到你的开发环境

### 8.4 术语表

| 术语 | 英文 | 定义 |
|------|------|------|
| **SpecDD** | Specification Driven Development | 规格驱动开发 |
| **Delta Spec** | Delta Specification | 描述变更部分的规格文档 |
| **Constitution** | Constitution | 项目治理原则文档 |
| **Clarify Phase** | Clarification Phase | 规格澄清阶段 |
| **Traceability** | Traceability | 需求-代码-测试的可追溯性 |
| **RFC 2119** | RFC 2119 | 定义 MUST, SHOULD, MAY 等关键字的规范 |
| **TDD** | Test-Driven Development | 测试驱动开发 |
| **Brownfield** | Brownfield Development | 遗留系统开发 |
| **Greenfield** | Greenfield Development | 全新项目开发 |
| **MVP** | Minimum Viable Product | 最小可行产品 |

---

**文档版本**: 1.0
**最后更新**: 2026-01-29
**作者**: Claude (Auto-Claude Agent)
**基于**: OpenSpec 和 Spec Kit 的研究成果

---

**相关文档**：
- [01-introduction.md](./01-introduction.md) - LLM 编程概述
- [03-best-practices.md](./03-best-practices.md) - LLM 编程最佳实践
- [04-mcp-tools.md](./04-mcp-tools.md) - MCP 工具使用指南
- [05-workflows.md](./05-workflows.md) - 实际工作流示例
