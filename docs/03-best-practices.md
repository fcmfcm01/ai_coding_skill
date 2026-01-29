# LLM 编程最佳实践：从提示工程到代码审查

## 一、引言

### 1.1 本文档目标

欢迎阅读《LLM 编程最佳实践》！在前两章中，我们了解了 LLM 编程的概述和 SpecDD 方法论。本章将深入探讨实际应用中的具体技巧和策略，帮助您建立高效的 LLM 编程工作流。

**本文档的核心目标：**

- ✅ **整合最佳实践**：基于 2025-2026 年的最新研究和社区实践
- ✅ **提供可操作建议**：每种技巧都配有具体示例和使用场景
- ✅ **避免常见陷阱**：总结常见的错误模式和解决方案
- ✅ **建立系统性方法**：从提示工程到代码审查的完整工作流

### 1.2 文档范围

本文档涵盖以下关键主题：

1. **提示工程技巧**：从基础模式到高级策略
2. **代码审查方法**：如何有效地审查 LLM 生成的代码
3. **迭代开发流程**：TDD 与 LLM 结合的最佳实践
4. **测试驱动开发**：利用 LLM 提高测试覆盖率
5. **常见问题和解决方案**：识别并避免常见陷阱

### 1.3 基于什么研究

本文档内容基于以下研究和实践来源：

- **专家工作流**：Addy Osmani、Simon Willison 等知名开发者的 2026 年工作流
- **学术研究**：LLMLOOP（五个迭代循环）、TICODER（TDD 与 LLM 结合）
- **社区实践**：457 个 LLMOps 生产案例的分析总结
- **官方指南**：Anthropic、OpenAI、GitHub 等的最佳实践文档
- **MCP 工具研究**：使用 web-reader 和 web-search 进行的前期研究（参见 research/subtask-1-3-llm-best-practices-research.md）

> **提示**：如果您尚未阅读研究文档，建议先查看 `research/subtask-1-3-llm-best-practices-research.md` 以了解本实践的来源和背景。

### 1.4 学习目标

阅读完本文档后，您将能够：

- 🎯 编写高质量的技术提示，获得更准确的代码生成结果
- 🎯 建立系统化的代码审查流程，确保代码质量
- 🎯 将 TDD 方法与 LLM 结合，提高开发效率和代码质量
- 🎯 识别并避免常见的 LLM 编程陷阱
- 🎯 设计适合您项目的迭代开发工作流

## 二、核心原则

### 2.1 避免单体式输出

#### ❌ 错误做法

```markdown
"请为我生成一个完整的电商网站，包括用户认证、
商品管理、购物车、支付集成、订单管理、
库存管理、评论系统、推荐引擎..."
```

这种做法会导致：

- **难以调试**：大量代码同时生成，错误定位困难
- **测试困难**：无法逐步验证功能
- **上下文混乱**：LLM 可能遗漏细节或产生不一致
- **缺乏迭代机会**：无法在早期发现问题并调整方向

#### ✅ 正确做法

```markdown
"让我们从用户认证模块开始。
请生成一个简单的登录功能，包括：

1. 用户名/密码登录
2. 基本的表单验证（非空、长度检查）
3. 会话管理（使用 JWT token）

完成后，我们再添加其他功能。

技术栈：
- 后端: Python + FastAPI
- 数据库: PostgreSQL
- 认证: JWT"
```

这种方法的优势：

- **易于调试**：每一步都可以独立测试
- **快速反馈**：立即发现问题并调整
- **保持聚焦**：LLM 上下文清晰，生成质量更高
- **支持迭代**：根据测试结果逐步改进

#### 为什么小步骤更好

**认知负荷管理**

人类大脑和 LLM 都有认知负荷限制：

```python
# 小步骤示例
# 第 1 步：创建用户模型
class User(BaseModel):
    id: int
    username: str
    email: str
    hashed_password: str

# 第 2 步：添加密码哈希
def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt())

# 第 3 步：创建注册端点
@app.post("/register")
async def register(user: UserCreate):
    # 实现注册逻辑
    pass
```

每个步骤都可以：
- ✅ 独立验证
- ✅ 容易理解
- ✅ 快速修复
- ✅ 逐步构建

**测试驱动的好处**

```python
# 先写测试
def test_user_registration():
    response = client.post("/register", json={
        "username": "alice",
        "email": "alice@example.com",
        "password": "secure123"
    })
    assert response.status_code == 201
    assert "user_id" in response.json()

# 再实现功能（由 LLM 生成）
@app.post("/register")
async def register(user: UserCreate):
    # LLM 生成实现代码
    pass
```

### 2.2 软件工程基础仍然关键

一个常见的误区是：有了 LLM，就可以忽略软件工程基础。事实恰恰相反——**良好的软件工程实践在 LLM 时代更加重要**。

#### 2.2.1 良好的命名约定

清晰的命名让代码更易维护，也让 LLM 更好地理解上下文。

**❌ 不好：模糊的缩写**

```python
def d(u, p):
    return u == "admin" and p == "123"

def get_usr_dat(uid):
    # implementation
    pass
```

**问题**：
- LLM 可能误解函数用途
- 人类开发者难以理解
- 维护成本高

**✅ 好：描述性的命名**

```python
def authenticate_admin(username: str, password: str) -> bool:
    """
    验证管理员凭据

    Args:
        username: 用户名
        password: 明文密码

    Returns:
        验证成功返回 True，否则返回 False
    """
    return username == "admin" and password == "123"

def get_user_data(user_id: int) -> Optional[UserData]:
    """
    根据用户 ID 获取用户数据

    Args:
        user_id: 用户唯一标识符

    Returns:
        用户数据对象，如果未找到则返回 None
    """
    # implementation
    pass
```

**优势**：
- LLM 更容易理解功能意图
- 代码即文档
- 更容易维护和扩展

#### 2.2.2 持续重构

LLM 生成的初始代码可能不够优雅。持续重构是提高代码质量的关键。

**重构工作流**：

```markdown
1. 让 LLM 生成初始代码
   ↓
2. 人工审查识别问题
   ↓
3. 要求 LLM 重构改进
   ↓
4. 测试验证功能不变
   ↓
5. 重复直到满意
```

**示例**：

**初始代码（LLM 生成）**：

```python
def process_data(data):
    result = []
    for i in range(len(data)):
        if data[i]['age'] > 18:
            if data[i]['country'] == 'US':
                result.append({
                    'name': data[i]['name'],
                    'age': data[i]['age']
                })
    return result
```

**重构提示**：

```markdown
"请重构这段代码：

[粘贴初始代码]

改进目标：
1. 使用列表推导式
2. 提高可读性
3. 添加类型注解
4. 保持功能完全相同

请提供：
- 重构后的代码
- 每个改进点的解释"
```

**重构后的代码**：

```python
from typing import List, Dict

def get_adult_users_in_us(users: List[Dict]) -> List[Dict]:
    """
    筛选美国的成年用户

    Args:
        users: 用户列表，每个用户包含 name, age, country 字段

    Returns:
        美国成年用户的列表，只包含 name 和 age 字段
    """
    return [
        {'name': user['name'], 'age': user['age']}
        for user in users
        if user['age'] > 18 and user['country'] == 'US'
    ]
```

**重构检查清单**：

- [ ] 功能是否保持不变？
- [ ] 代码是否更易读？
- [ ] 是否消除了重复？
- [ ] 命名是否更清晰？
- [ ] 类型注解是否完整？
- [ ] 文档字符串是否准确？

#### 2.2.3 完善的文档

文档不仅帮助人类理解代码，也帮助 LLM 更好地生成代码。

**函数文档示例**：

```python
def calculate_price(
    quantity: int,
    unit_price: float,
    discount: float = 0.0
) -> float:
    """
    计算商品总价（含折扣）

    本函数考虑商品数量、单价和折扣率，计算最终价格。
    折扣率应在 0.0（无折扣）到 1.0（100% 折扣）之间。

    Args:
        quantity: 商品数量，必须为正整数
        unit_price: 单价，必须为非负数
        discount: 折扣率，默认为 0.0（无折扣），范围 [0.0, 1.0]

    Returns:
        最终价格，保留两位小数

    Raises:
        ValueError: 如果 quantity <= 0 或 unit_price < 0
        ValueError: 如果 discount 不在 [0.0, 1.0] 范围内

    Examples:
        >>> calculate_price(10, 100)
        1000.0
        >>> calculate_price(10, 100, 0.1)
        900.0
        >>> calculate_price(5, 50, 0.2)
        200.0
    """
    if quantity <= 0:
        raise ValueError("Quantity must be positive")
    if unit_price < 0:
        raise ValueError("Unit price cannot be negative")
    if not 0.0 <= discount <= 1.0:
        raise ValueError("Discount must be between 0.0 and 1.0")

    subtotal = quantity * unit_price
    final_price = subtotal * (1 - discount)

    return round(final_price, 2)
```

**让 LLM 生成文档**：

```markdown
"请为以下函数生成完整的 docstring：

[粘贴代码]

要求：
1. 使用 Google 风格的 docstring
2. 包含 Args、Returns、Raises、Examples 部分
3. 解释函数的业务逻辑
4. 提供实际的使用示例"
```

#### 2.2.4 类型注解

类型注解提高了代码的可维护性，也让 LLM 更准确地理解代码意图。

**基础类型注解**：

```python
from typing import List, Optional, Dict

def find_user(user_id: int) -> Optional[Dict]:
    """根据 ID 查找用户"""
    # implementation
    pass

def get_user_names(users: List[Dict]) -> List[str]:
    """获取用户名列表"""
    return [user['name'] for user in users]
```

**使用 Pydantic 模型**：

```python
from pydantic import BaseModel, EmailStr
from typing import Optional

class UserBase(BaseModel):
    """用户基础模型"""
    username: str
    email: EmailStr
    full_name: Optional[str] = None

class UserCreate(UserBase):
    """用户创建模型"""
    password: str

class UserInDB(UserBase):
    """数据库中的用户模型"""
    id: int
    hashed_password: str
    is_active: bool = True

class User(UserBase):
    """用户响应模型"""
    id: int
    is_active: bool

    class Config:
        orm_mode = True
```

**使用 TypedDict**：

```python
from typing import TypedDict

class Product(TypedDict):
    """商品类型定义"""
    id: int
    name: str
    price: float
    in_stock: bool

def process_product(product: Product) -> float:
    """处理商品并返回价格"""
    return product['price'] if product['in_stock'] else 0.0
```

#### 2.2.5 自动化测试

测试是确保 LLM 生成代码质量的关键防线。

**单元测试示例**：

```python
import pytest
from myapp.pricing import calculate_price

class TestCalculatePrice:
    """价格计算测试套件"""

    def test_no_discount(self):
        """测试无折扣情况"""
        assert calculate_price(10, 100) == 1000.0

    def test_with_discount(self):
        """测试有折扣情况"""
        assert calculate_price(10, 100, 0.1) == 900.0

    def test_zero_quantity(self):
        """测试零数量应抛出异常"""
        with pytest.raises(ValueError):
            calculate_price(0, 100)

    def test_negative_price(self):
        """测试负价格应抛出异常"""
        with pytest.raises(ValueError):
            calculate_price(10, -100)

    def test_invalid_discount(self):
        """测试无效折扣率应抛出异常"""
        with pytest.raises(ValueError):
            calculate_price(10, 100, 1.5)

    @pytest.mark.parametrize("qty,price,discount,expected", [
        (10, 100, 0.0, 1000.0),
        (10, 100, 0.1, 900.0),
        (5, 50, 0.2, 200.0),
        (1, 1000, 0.5, 500.0),
    ])
    def test_various_inputs(self, qty, price, discount, expected):
        """参数化测试多种输入组合"""
        assert calculate_price(qty, price, discount) == expected
```

**让 LLM 生成测试**：

```markdown
"请为以下函数生成全面的单元测试：

[粘贴 calculate_price 函数代码]

要求：
1. 使用 pytest 框架
2. 测试正常情况
3. 测试边界情况（零值、负值）
4. 测试异常情况（无效输入）
5. 使用 parametrize 测试多种输入组合
6. 每个测试有清晰的 docstring"
```

### 2.3 迭代式开发

迭代式开发是 LLM 编程的核心方法论。不要试图一次生成完美的代码，而是通过多次迭代逐步改进。

#### 迭代循环

```
1. 从简单版本开始
   ↓
2. 实现并测试
   ↓
3. 识别改进点
   ↓
4. 增加复杂度
   ↓
5. 重复
```

#### 实践示例：To-Do List 应用

**第 1 轮迭代：核心功能**

```markdown
"创建一个简单的 to-do list 应用，只包含：
1. 添加任务
2. 显示所有任务

使用 Python 和 SQLite。
每个任务有：id、标题、创建时间。"
```

**测试验证**：

```python
def test_add_and_list_tasks():
    # 添加任务
    add_task("Buy groceries")
    add_task("Finish report")

    # 列出任务
    tasks = list_tasks()
    assert len(tasks) == 2
    assert tasks[0]['title'] == "Buy groceries"
```

**第 2 轮迭代：添加删除功能**

```markdown
"当前代码：
[粘贴现有代码]

请添加删除任务的功能：
1. add_delete_task(task_id) 函数
2. 更新数据库 schema（如需要）
3. 保持现有功能不变"
```

**第 3 轮迭代：添加编辑功能**

```markdown
"请添加编辑任务功能：
1. update_task(task_id, new_title)
2. 验证 task_id 存在
3. 处理空标题情况"
```

**第 4 轮迭代：添加优先级**

```markdown
"添加任务优先级功能：
1. 修改 schema 添加 priority 字段（low/medium/high）
2. 添加按优先级排序的 list_tasks()
3. 默认优先级为 'medium'"
```

**第 5 轮迭代：添加搜索和过滤**

```markdown
"添加搜索和过滤功能：
1. search_tasks(keyword) - 标题包含关键词
2. filter_tasks(priority) - 按优先级过滤
3. 优化数据库查询（添加索引）"
```

**迭代的好处**：

- ✅ 每一步都可验证
- ✅ 问题更容易定位
- ✅ 可以根据反馈调整方向
- ✅ 降低风险
- ✅ 持续交付价值

### 2.4 上下文管理

有效的上下文管理是获得高质量 LLM 输出的关键。

#### 提供足够的上下文

**好的上下文示例**：

```markdown
上下文：
- 项目类型：Web 应用（React + Node.js）
- 目标：创建 REST API 用于用户管理
- 数据库：PostgreSQL（使用 Prisma ORM）
- 当前问题：需要实现用户 CRUD 操作
- 现有模型：User 模型已定义（见 prisma/schema.prisma）
- 认证：使用 JWT（已有中间件）

任务：
请设计用户管理 API 的端点：
1. POST /api/users - 创建用户
2. GET /api/users/:id - 获取用户
3. PUT /api/users/:id - 更新用户
4. DELETE /api/users/:id - 删除用户

要求：
- 遵循 RESTful 设计原则
- 包含输入验证
- 返回适当的 HTTP 状态码
- 处理错误情况
```

**不足的上下文示例**：

```markdown
❌ 不好："创建一个用户 API"
```

**问题**：
- LLM 不知道使用什么技术栈
- 不知道需要哪些端点
- 不知道数据模型结构
- 不了解认证要求

#### 避免信息过载

**❌ 不好：粘贴整个项目代码**

```markdown
"这是我的整个项目代码（5000 行）...

[粘贴 5000 行代码]

请帮我添加一个新功能：用户角色管理"
```

**问题**：
- 超出 LLM 上下文窗口
- LLM 可能忽略重要信息
- 浪费 token 和时间

**✅ 好：引用相关文件**

```markdown
"我正在使用项目中的以下文件：

User 模型（见 models/user.ts）：
```typescript
[粘贴 User 模型代码]
```

认证中间件（见 middleware/auth.ts）：
```typescript
[粘贴认证中间件代码]
```

请基于这些添加用户角色管理功能：
1. 扩展 User 模型添加 role 字段
2. 创建角色检查中间件
3. 添加角色管理 API 端点"
```

#### 上下文组织技巧

**技巧 1：使用清晰的标题**

```markdown
## 项目背景
[项目背景信息]

## 当前实现
[现有代码]

## 需求
[具体需求]

## 约束条件
[技术约束]

## 期望输出
[期望的结果]
```

**技巧 2：分阶段提供上下文**

```markdown
# 第 1 步：理解项目结构
"这是我的项目结构：
[项目结构树]

主要文件：
- main.py: FastAPI 应用入口
- models/: 数据库模型
- routes/: API 路由
- services/: 业务逻辑

请确认你理解了项目结构。"

# 第 2 步：提供具体任务
"基于上面的结构，现在添加用户管理功能..."
```

**技巧 3：使用代码引用而非粘贴**

```markdown
"请查看以下文件：
- src/models/user.ts（User 模型定义）
- src/services/auth.service.ts（认证服务）
- src/middleware/auth.ts（认证中间件）

基于这些文件，添加用户角色管理功能。

关键信息：
- User 模型有 id, username, email, password 字段
- 认证使用 JWT
- 需要添加 role 字段（admin/user/moderator）"
```

## 三、提示工程技巧

提示工程（Prompt Engineering）是 LLM 编程的核心技能。好的提示能显著提高代码生成质量。

### 3.1 基础提示模式

#### 模式 1：角色设定

为 LLM 分配一个明确的角色，有助于它理解期望的输出风格和专业水平。

**示例**：

```markdown
你是一个资深的 Python 后端开发者，擅长 FastAPI 和 PostgreSQL。
你有 10 年的 Web 开发经验，熟悉 RESTful API 设计原则和
数据库性能优化。

请帮助我设计一个用户认证系统。
```

**为什么有效**：
- 设定专业水平
- 暗示代码质量期望
- 引导 LLM 使用特定技术栈的最佳实践

**变体**：

```markdown
# 作为安全专家
"你是一个网络安全专家，专注于 OWASP Top 10 漏洞防护。
请审查以下代码的安全问题..."

# 作为性能优化专家
"你是一个数据库性能优化专家。
请分析以下查询的性能瓶颈..."

# 作为技术文档作者
"你是一个技术文档撰写专家。
请为以下 API 生成使用文档..."
```

#### 模式 2：上下文 + 任务

这是最常用且最有效的提示模式。

**模板**：

```markdown
上下文：
- 项目类型: [web/mobile/data/ML/etc]
- 技术栈: [列出具体技术]
- 当前问题: [描述问题]
- 相关代码: [引用或粘贴相关代码]

任务：
[具体要做的事情]

要求：
1. [具体要求 1]
2. [具体要求 2]
3. [具体要求 3]
```

**示例**：

```markdown
上下文：
- 项目类型：数据分析工具
- 技术栈：Python, Pandas, Matplotlib, FastAPI
- 当前问题：需要为销售数据创建可视化端点
- 数据源：PostgreSQL 数据库，表 sales_records
- 现有代码：已实现 /api/sales/data 端点返回 JSON 数据

任务：
创建一个 /api/sales/trend 端点，生成月度销售趋势图。

要求：
1. 查询最近 12 个月的月度销售数据
2. 使用 Matplotlib 生成趋势折线图
3. 返回 PNG 图片（base64 编码）
4. 添加缓存（TTL 1 小时）
5. 处理无数据情况
```

#### 模式 3：分步指导

对于复杂任务，要求 LLM 分步骤完成有助于提高质量和可调试性。

**模板**：

```markdown
请按以下步骤完成 [任务名称]：

**步骤 1: [步骤名称]**
[步骤 1 的详细说明]

在每个步骤后，请：
- 说明你的理解
- 列出你将采取的行动
- 在完成后总结结果

**步骤 2: [步骤名称]**
[步骤 2 的详细说明]

...

**步骤 N: [步骤名称]**
[步骤 N 的详细说明]
```

**示例**：

```markdown
请按以下步骤完成用户认证功能：

**步骤 1: 设计数据模型**
创建 User 表，包含以下字段：
- id (UUID, 主键)
- username (VARCHAR, 唯一)
- email (VARCHAR, 唯一)
- hashed_password (VARCHAR)
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)

请：
1. 说明你对需求的理解
2. 提供完整的 SQL DDL
3. 解释索引选择理由

**步骤 2: 实现注册端点**
创建 POST /api/auth/register 端点：
- 验证输入（username, email, password）
- 哈希密码（使用 bcrypt）
- 插入数据库
- 返回创建的用户（不含密码）

请：
1. 说明你将如何验证输入
2. 提供完整的 FastAPI 端点代码
3. 列出可能的错误情况

**步骤 3: 实现登录端点**
创建 POST /api/auth/login 端点：
- 验证用户凭据
- 生成 JWT token
- 返回 token

请：
1. 说明 token 的 payload 结构
2. 提供完整的端点代码
3. 包含 token 过期策略

**步骤 4: 添加认证中间件**
创建 JWT 验证中间件：
- 验证 token 有效性
- 提取用户信息
- 注入到 request.state

请：
1. 说明验证逻辑
2. 提供中间件代码
3. 展示使用示例
```

**分步指导的优势**：
- ✅ 每一步都可验证
- ✅ 错误更容易定位
- ✅ 可以在步骤之间调整方向
- ✅ 提高代码质量

#### 模式 4：示例驱动

提供具体的输入输出示例有助于 LLM 准确理解需求。

**模板**：

```markdown
这是我期望的输入/输出示例：

**输入：**
```[language]
[示例输入代码]
```

**期望输出：**
```[language]
[示例输出代码]
```

**要求：**
1. [要求 1]
2. [要求 2]

请编写代码实现这个功能。
```

**示例 1：数据处理函数**

```markdown
这是我期望的输入/输出示例：

**输入：**
```python
{
    "users": [
        {"name": "Alice", "age": 30, "country": "US"},
        {"name": "Bob", "age": 25, "country": "UK"},
        {"name": "Charlie", "age": 35, "country": "US"}
    ],
    "filter_country": "US"
}
```

**期望输出：**
```python
{
    "filtered_users": [
        {"name": "Alice", "age": 30},
        {"name": "Charlie", "age": 35}
    ],
    "count": 2
}
```

**要求：**
1. 函数名为 filter_users_by_country
2. 只返回 name 和 age 字段
3. 返回过滤后的用户数量
4. 使用类型注解
5. 添加完整的 docstring

请编写代码实现这个功能。
```

**示例 2：API 响应格式**

```markdown
期望的 API 响应格式：

**成功响应（200 OK）：**
```json
{
    "success": true,
    "data": {
        "user_id": 123,
        "username": "alice",
        "email": "alice@example.com",
        "created_at": "2024-01-15T10:30:00Z"
    }
}
```

**错误响应（400 Bad Request）：**
```json
{
    "success": false,
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Invalid email format",
        "details": {
            "field": "email",
            "value": "invalid-email"
        }
    }
}
```

请创建一个符合此格式的用户注册 API 端点。
```

### 3.2 高级提示技巧

#### 正向框架（Positive Framing）

**原则**：正向指导比负面约束更有效。

**❌ 负面约束（不推荐）**：

```markdown
"不要生成有 bug 的代码
不要使用过时的库
不要硬编码敏感信息
不要写混乱的代码"
```

**问题**：
- LLM 可能误解约束
- 不清楚什么是"好的"
- 可能产生对抗性行为

**✅ 正向指导（推荐）**：

```markdown
"请生成符合以下标准的健壮代码：

**代码质量：**
- 使用最新的稳定库版本（检查 package.json/requirements.txt）
- 遵循 PEP 8 / ESLint 代码风格指南
- 使用描述性的变量和函数名

**安全性：**
- 包含输入验证和清理
- 使用参数化查询防止 SQL 注入
- 敏感信息使用环境变量
- 实施适当的错误处理

**可维护性：**
- 添加必要的注释说明复杂逻辑
- 保持函数单一职责
- 使用类型注解（TypeScript / Python type hints）
- 编写全面的 docstring

**测试性：**
- 代码易于测试
- 避免全局状态
- 使用依赖注入"
```

**效果**：
- ✅ 明确期望
- ✅ 提供具体标准
- ✅ 引导高质量输出

#### 链式思考（Chain of Thought）

要求 LLM 在生成代码前展示推理过程，可以提高代码质量。

**模板**：

```markdown
在编写代码前，请：

1. **分析需求**
   - 列出关键功能点
   - 识别边界条件
   - 标注潜在问题

2. **设计解决方案**
   - 提出 2-3 种可能的方案
   - 分析每种方案的优缺点
   - 推荐最佳方案并说明理由

3. **规划实现**
   - 列出实现步骤
   - 识别需要的外部依赖
   - 标注可能的技术挑战

4. **然后生成代码**
   - 完整实现
   - 添加注释
   - 包含错误处理

请开始分析：
```

**示例**：

```markdown
任务：创建一个 REST API 端点来搜索用户

请按链式思考方式完成：

**步骤 1：分析需求**
请列出：
- 核心功能要求
- 输入参数
- 输出格式
- 边界条件

**步骤 2：设计方案**
请提供 2 种方案：
- 方案 A：[描述]
- 方案 B：[描述]

分析各自的优缺点并推荐一个。

**步骤 3：规划实现**
列出：
- 需要的数据库查询
- 性能优化考虑
- 安全性检查

**步骤 4：实现代码**
生成完整的 FastAPI 端点代码。
```

**LLM 的响应示例**：

```markdown
**步骤 1：分析需求**

核心功能：
- 按用户名或邮箱搜索用户
- 支持模糊匹配
- 分页结果
- 返回用户基本信息

输入参数：
- query: 搜索关键词（必填）
- field: 搜索字段（username/email，默认 both）
- page: 页码（默认 1）
- limit: 每页数量（默认 20，最大 100）

输出格式：
- users: 用户列表
- total: 总数
- page: 当前页
- pages: 总页数

边界条件：
- 空查询应返回 400 错误
- 超出范围的 page 应返回 404
- 无结果应返回空列表（非错误）

**步骤 2：设计方案**

方案 A：使用 SQL LIKE 查询
优点：
- 实现简单
- 数据库原生支持

缺点：
- 大数据集性能差
- LIKE 查询无法使用索引

方案 B：使用全文搜索（PostgreSQL tsvector）
优点：
- 性能优秀
- 支持更复杂的搜索

缺点：
- 需要额外的数据库配置
- 实现复杂度较高

推荐：方案 B（全文搜索），因为：
- 性能优势明显
- 可扩展性强
- PostgreSQL 原生支持

**步骤 3：规划实现**

数据库查询：
- 使用 to_tsvector() 创建全文索引
- 使用 to_tsquery() 进行搜索
- 添加 LIMIT 和 OFFSET 实现分页

性能优化：
- 在 username 和 email 上创建 gin 索引
- 使用 prepared statements 防止 SQL 注入
- 考虑添加查询缓存

安全性：
- 验证输入长度
- 清理特殊字符
- 限制返回数量

**步骤 4：实现代码**

[生成完整代码...]
```

#### 自检和验证

要求 LLM 在生成代码后进行自检，可以发现并修复潜在问题。

**模板**：

```markdown
请在生成代码后，执行以下自检：

**1. 需求符合性检查**
- [ ] 是否实现了所有要求的功能？
- [ ] 是否遵循了指定的技术栈？
- [ ] 是否满足了所有约束条件？

**2. 代码质量检查**
- [ ] 命名是否清晰且一致？
- [ ] 是否有重复代码？
- [ ] 函数是否单一职责？
- [ ] 复杂度是否合理？

**3. 边界情况检查**
- [ ] 是否处理了空值/None？
- [ ] 是否处理了空列表/空字符串？
- [ ] 是否验证了输入范围？
- [ ] 是否处理了并发情况？

**4. 安全性检查**
- [ ] 是否验证了用户输入？
- [ ] 是否防范了 SQL 注入/XSS？
- [ ] 是否保护了敏感信息？
- [ ] 是否使用了安全的认证？

**5. 性能检查**
- [ ] 是否有不必要的循环嵌套？
- [ ] 是否可以使用更高效的算法？
- [ ] 是否需要添加缓存？
- [ ] 数据库查询是否可以优化？

**6. 测试策略**
- [ ] 建议哪些测试用例？
- [ ] 如何测试边界情况？
- [ ] 如何测试错误处理？

如果发现任何问题，请：
1. 列出发现的问题
2. 说明严重程度
3. 提供修复方案
4. 生成改进后的代码
```

**示例响应**：

```markdown
生成的代码：
[代码]

**自检结果：**

✅ 需求符合性：完全符合
⚠️ 代码质量：发现一个可改进点
  - get_user() 函数过长，建议拆分
❌ 边界情况：发现遗漏
  - 未处理 page < 1 的情况
✅ 安全性：通过
⚠️ 性能：发现优化机会
  - N+1 查询问题，建议使用 join
✅ 测试策略：已包含

**发现的问题：**

1. **中等**：边界情况 - page 参数未验证
   - 问题：如果 page < 1，查询会返回错误结果
   - 修复：添加验证 `if page < 1: raise HTTPException(400, "Invalid page")`

2. **低**：性能 - N+1 查询
   - 问题：为每个用户单独查询 posts
   - 修复：使用 joinedload() 一次性加载

**改进后的代码：**
[修复后的代码]
```

### 3.3 特定场景的提示模式

针对常见编程任务，使用专门优化的提示模式。

#### 代码重构

**提示模板**：

```markdown
**代码重构任务**

这段代码存在以下问题：
- [描述问题 1，如性能差]
- [描述问题 2，如可读性差]

**当前代码：**
```[language]
[粘贴代码]
```

**重构目标：**
1. [具体目标 1]
2. [具体目标 2]
3. [具体目标 3]

**要求：**
- 保持功能完全相同
- 提高代码可读性
- 优化性能（如适用）
- 添加必要的注释
- 使用类型注解

**请提供：**
1. 问题分析
2. 重构方案说明
3. 重构后的代码
4. 每个改进点的解释
5. 如果适用，优化前后的性能对比
```

**示例**：

```markdown
**代码重构任务**

这段代码存在性能问题：
- 循环嵌套导致时间复杂度为 O(n²)
- 在大数据集上响应时间过长（>5秒）

**当前代码：**
```python
def find_duplicate_users(users):
    duplicates = []
    for i, user1 in enumerate(users):
        for j, user2 in enumerate(users):
            if i < j and user1['email'] == user2['email']:
                duplicates.append((user1, user2))
    return duplicates
```

**重构目标：**
1. 将时间复杂度降低到 O(n)
2. 提高代码可读性
3. 添加类型注解

**请提供：**
1. 性能问题分析
2. 优化方案
3. 重构后的代码
4. 性能提升估算
```

#### 调试帮助

**提示模板**：

```markdown
**调试任务**

**错误信息：**
```
[粘贴完整的错误堆栈]
```

**相关代码：**
```[language]
[粘贴出错的代码]
```

**上下文信息：**
- 技术栈：[如 Python 3.11, FastAPI 0.104]
- 环境：[开发/生产]
- 复现步骤：[如何触发错误]

**请提供：**
1. 可能的原因分析（列出 2-3 种可能）
2. 诊断步骤（如何验证原因）
3. 修复方案（推荐最佳方案）
4. 预防措施（如何避免类似问题）
5. 改进后的代码
```

**示例**：

```markdown
**调试任务**

**错误信息：**
```
sqlalchemy.exc.IntegrityError: (psycopg2.errors.UniqueViolation)
duplicate key value violates unique constraint "users_email_key"
DETAIL: Key (email)=(alice@example.com) already exists.
```

**相关代码：**
```python
@app.post("/api/users")
async def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(
        username=user.username,
        email=user.email,
        hashed_password=hash_password(user.password)
    )
    db.add(new_user)
    db.commit()
    db.refresh(new_user)
    return new_user
```

**上下文信息：**
- 技术栈：Python 3.11, FastAPI, SQLAlchemy, PostgreSQL
- 环境：开发环境
- 复现步骤：尝试创建已存在邮箱的用户

**请提供：**
1. 根本原因分析
2. 三种可能的解决方案
3. 推荐的最佳实践
4. 改进后的代码（包含错误处理）
5. 如何添加邮箱唯一性验证
```

#### 性能优化

**提示模板**：

```markdown
**性能优化任务**

**问题描述：**
[描述性能问题，如响应慢、内存占用高等]

**性能数据：**
- 当前响应时间：[如 5 秒]
- 期望响应时间：[如 <500ms]
- 数据规模：[如 100万 条记录]

**当前代码：**
```[language]
[粘贴代码]
```

**数据库 schema（如适用）：**
```sql
[粘贴相关的表结构]
```

**请提供：**
1. 性能瓶颈分析
2. 时间/空间复杂度分析
3. 优化方案（列出 2-3 种）
4. 推荐方案及理由
5. 优化后的代码
6. 性能提升估算
7. 需要的数据库变更（索引等）
```

**示例**：

```markdown
**性能优化任务**

**问题描述：**
API 端点 GET /api/posts 响应时间过长
- 当前响应时间：3-5 秒
- 数据规模：posts 表 10万 条，users 表 5万 条
- 期望响应时间：<200ms

**当前代码：**
```python
@app.get("/api/posts")
async def get_posts(db: Session = Depends(get_db)):
    posts = db.query(Post).all()

    result = []
    for post in posts:
        author = db.query(User).filter(User.id == post.author_id).first()
        result.append({
            "id": post.id,
            "title": post.title,
            "content": post.content,
            "author": author.username
        })

    return result
```

**数据库 schema：**
```sql
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200),
    content TEXT,
    author_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_posts_author ON posts(author_id);
```

**请提供：**
1. 识别所有性能瓶颈
2. 分析查询复杂度
3. 提供优化方案
4. 优化后的代码
5. 预期性能提升
```

#### 代码审查

**提示模板**：

```markdown
**代码审查任务**

请审查以下代码：

**代码：**
```[language]
[粘贴代码]
```

**审查重点：**

1. **正确性**
   - 是否有逻辑错误？
   - 是否处理了边界情况？
   - 是否有潜在的 bug？

2. **安全性**
   - 是否存在安全漏洞？
   - 是否验证了用户输入？
   - 是否防范了常见攻击（SQL 注入、XSS 等）？

3. **性能**
   - 是否有性能问题？
   - 是否可以优化算法或查询？
   - 是否有不必要的资源消耗？

4. **可读性**
   - 命名是否清晰？
   - 结构是否合理？
   - 是否需要注释？

5. **最佳实践**
   - 是否符合语言/框架的最佳实践？
   - 是否遵循设计原则（SOLID、DRY 等）？
   - 是否有改进空间？

**请提供：**
1. 总体评价（良好/需改进/需重构）
2. 发现的问题列表（按严重程度排序）
3. 每个问题的详细说明
4. 改进建议
5. 如果需要，改进后的代码
```

**示例**：

```markdown
**代码审查任务**

请审查以下用户认证中间件：

**代码：**
```python
@app.middleware("http")
async def auth_middleware(request: Request, call_next):
    if request.url.path in ["/login", "/register", "/docs"]:
        return await call_next(request)

    token = request.headers.get("Authorization")

    if not token:
        return JSONResponse(
            status_code=401,
            content={"error": "Missing token"}
        )

    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        request.state.user_id = payload["user_id"]
    except:
        return JSONResponse(
            status_code=401,
            content={"error": "Invalid token"}
        )

    return await call_next(request)
```

**审查重点：**
[标准审查清单]

**请提供：**
[完整的审查结果]
```

### 3.4 提示工程的反模式

了解常见的错误模式，避免在自己的提示中重复。

#### 反模式 1：过于宽泛

**❌ 不好**：

```markdown
"帮我写个网站"
"创建一个 API"
"优化这段代码"
```

**问题**：
- LLM 不知道具体需求
- 生成的代码可能不符合预期
- 需要多次返工

**✅ 好**：

```markdown
"创建一个简单的博客网站首页，包括：

**必需组件：**
1. 头部导航栏（Logo、首页、文章、关于）
2. 文章列表区域
   - 文章标题
   - 摘要（150 字）
   - 发布日期
   - 作者名
3. 侧边栏
   - 作者简介
   - 标签云
4. 页脚（版权、链接）

**技术栈：**
- React 18 + TypeScript
- Tailwind CSS 3.4
- 响应式设计（移动优先）

**设计要求：**
- 简洁现代风格
- 良好的可读性
- 流畅的动画效果"
```

#### 反模式 2：缺少约束

**❌ 不好**：

```markdown
"实现一个排序算法"
"创建一个用户认证系统"
```

**问题**：
- 无约束导致过度设计或不足设计
- 可能使用了不适合的技术
- 难以验证是否满足需求

**✅ 好**：

```markdown
"实现一个快速排序算法：

**输入输出：**
- 输入：整数列表
- 输出：升序排列的新列表

**约束条件：**
- 时间复杂度：O(n log n) 平均情况
- 空间复杂度：O(log n)（递归栈）
- 不修改原列表

**要求：**
1. 使用 Python 3.10+
2. 添加类型注解
3. 包含完整的 docstring
4. 处理边界情况（空列表、单元素）
5. 添加至少 5 个测试用例
6. 包含性能注释"
```

#### 反模式 3：一次性生成大量代码

**❌ 不好**：

```markdown
"生成一个完整的电子商务平台，包括：
- 用户认证和授权
- 商品目录和搜索
- 购物车和结账
- 支付集成（Stripe）
- 订单管理
- 库存管理
- 评论和评分
- 推荐系统
- 管理后台
- 数据分析和报表"
```

**问题**：
- 超出 LLM 的上下文能力
- 生成质量难以控制
- 难以测试和调试
- 缺乏灵活性

**✅ 好**：

```markdown
"让我们分阶段构建电子商务平台。

**第 1 阶段：核心功能（MVP）**

让我们从购物车功能开始：

**任务 1.1：创建购物车数据模型**
```python
# 请定义 Cart 和 CartItem 模型
# 使用 SQLAlchemy 和 PostgreSQL
```

**要求：**
- Cart: id, user_id, created_at
- CartItem: id, cart_id, product_id, quantity
- 添加适当的索引

请先完成任务 1.1，然后我们继续下一任务。"
```

## 四、迭代开发和代码审查工作流

### 4.1 LLMLOOP 的五个迭代循环

LLMLOOP 是一个学术研究提出的五个迭代循环框架，用于系统化地改进 LLM 生成的代码。

#### 循环 1：编译错误循环

**目标**：快速修复编译错误，使代码可以运行。

**流程**：

```
1. 生成代码
   ↓
2. 尝试编译/运行
   ↓
3. 检测编译错误
   ↓
4. 生成修复建议
   ↓
5. 应用修复并重新编译
   ↓
6. 重复直到无编译错误
```

**提示模板**：

```markdown
**编译错误修复**

**代码：**
```[language]
[粘贴代码]
```

**错误信息：**
```
[粘贴编译错误]
```

**请提供：**
1. 错误原因分析
2. 修复方案
3. 修复后的完整代码
```

**示例**：

```markdown
**编译错误修复**

**代码：**
```python
from typing import List

def filter_users(users: List[dict], min_age: int) -> List[dict]:
    return [user for user in users if user['age'] > min_age]

result = filter_users([
    {'name': 'Alice', 'age': 30},
    {'name': 'Bob', 'age': 25}
], 18)

print(f"Found {len(result)} users")
```

**错误信息：**
```
TypeError: 'NoneType' object is not iterable
```

**请提供：**
1. 错误原因分析
2. 修复方案
3. 修复后的代码
```

**最佳实践**：
- ✅ 一次修复一个错误
- ✅ 保留错误信息供参考
- ✅ 验证修复不引入新问题
- ❌ 不要忽略警告

#### 循环 2：静态分析循环

**目标**：通过静态分析工具发现并修复代码质量问题。

**流程**：

```
1. 运行 linter（如 pylint, flake8, ESLint）
   ↓
2. 分析 linter 输出
   ↓
3. 识别代码质量问题
   ↓
4. 生成修复建议
   ↓
5. 应用修复
   ↓
6. 重新运行 linter
   ↓
7. 重复直到无严重警告
```

**提示模板**：

```markdown
**静态分析问题修复**

**Linter 报告：**
```
[粘贴 linter 输出]
```

**代码：**
```[language]
[粘贴代码]
```

**请提供：**
1. 问题总结（按严重程度分类）
2. 每个问题的修复建议
3. 修复后的代码
4. 说明哪些警告被忽略及原因
```

**示例**：

```markdown
**静态分析问题修复**

**Linter 报告：**
```
************* Module app
app.py:15:4: C0103: Variable name "d" doesn't conform to snake_case naming style (invalid-name)
app.py:23:0: C0301: Line too long (105/100) (line-too-long)
app.py:30:4: W0612: Unused variable 'temp' (unused-variable)
app.py:45:0: R0913: Too many arguments (6/5) (too-many-arguments)
app.py:52:8: W0622: Using builtin 'id' (shadowing-builtin)
```

**代码：**
```python
[粘贴代码]
```

**请提供：**
1. 按严重程度排序的问题列表
2. 优先修复高优先级问题
3. 修复后的代码
4. 保留的警告及原因
```

**常用 Linter 工具**：

| 语言 | Linter | 命令 |
|------|--------|------|
| Python | pylint | `pylint file.py` |
| Python | flake8 | `flake8 file.py` |
| Python | black | `black --check file.py` |
| JavaScript | ESLint | `eslint file.js` |
| TypeScript | ESLint | `eslint file.ts` |
| Go | golint | `golint file.go` |

#### 循环 3：测试失败循环

**目标**：通过测试失败发现并修复逻辑错误。

**流程**：

```
1. 运行测试套件（pytest, unittest, Jest）
   ↓
2. 识别失败的测试
   ↓
3. 分析失败原因
   ↓
4. 生成修复代码
   ↓
5. 运行测试验证修复
   ↓
6. 重复直到所有测试通过
```

**提示模板**：

```markdown
**测试失败修复**

**失败的测试：**
```
[粘贴测试输出]
```

**测试代码：**
```[language]
[粘贴失败的测试]
```

**被测代码：**
```[language]
[粘贴待修复的代码]
```

**请提供：**
1. 失败原因分析
2. 修复方案（保持现有通过的测试不失败）
3. 修复后的代码
4. 说明为什么这个修复是正确的
```

**示例**：

```markdown
**测试失败修复**

**失败的测试：**
```
FAILED::test_calculate_discount_with_zero_quantity

def test_calculate_discount_with_zero_quantity():
    assert calculate_discount(0, 100, 0.1) == 0

AssertionError: assert 0.0 == 0
```

**测试代码：**
```python
def test_calculate_discount_with_zero_quantity():
    assert calculate_discount(0, 100, 0.1) == 0

def test_calculate_discount_normal_case():
    assert calculate_discount(10, 100, 0.1) == 900
```

**被测代码：**
```python
def calculate_discount(quantity: int, price: float, discount: float) -> float:
    if quantity <= 0 or price <= 0:
        raise ValueError("Quantity and price must be positive")
    return quantity * price * (1 - discount)
```

**请提供：**
1. 为什么测试失败？（测试期望 0，代码抛出异常）
2. 修复方案（处理零数量情况）
3. 修复后的代码
4. 说明行为选择（返回 0 vs 抛出异常）
```

**最佳实践**：
- ✅ 先理解测试的意图
- ✅ 确保修复不破坏其他测试
- ✅ 考虑边界情况
- ✅ 更新文档以反映行为

#### 循环 4：改进循环

**目标**：在测试通过后，持续改进代码质量。

**流程**：

```
1. 评估代码质量
   ↓
2. 识别改进机会
   ↓
3. 制定改进计划
   ↓
4. 实施改进（重构）
   ↓
5. 运行测试确保无回归
   ↓
6. 重复直到满意
```

**提示模板**：

```markdown
**代码改进任务**

**当前代码：**
```[language]
[粘贴代码]
```

**测试状态：** ✅ 所有测试通过

**改进目标：**
- 提高可读性
- 减少代码重复
- 优化性能
- 改善可维护性

**请提供：**
1. 代码质量评估
2. 改进建议列表（优先级排序）
3. 改进后的代码
4. 改进前后的对比
5. 确认测试仍然通过
```

**示例**：

```markdown
**代码改进任务**

**当前代码：**
```python
def get_user_posts(user_id: int, db: Session):
    posts = db.query(Post).filter(Post.author_id == user_id).all()

    result = []
    for post in posts:
        comments_count = db.query(Comment).filter(
            Comment.post_id == post.id
        ).count()

        likes_count = db.query(Like).filter(
            Like.post_id == post.id
        ).count()

        result.append({
            "id": post.id,
            "title": post.title,
            "content": post.content[:200],
            "comments": comments_count,
            "likes": likes_count
        })

    return result
```

**测试状态：** ✅ 所有测试通过

**改进目标：**
- 解决 N+1 查询问题
- 提高代码可读性
- 优化性能

**请提供：**
1. 问题分析（N+1 查询的性能影响）
2. 优化方案（使用 JOIN 或子查询）
3. 优化后的代码
4. 性能提升估算
```

**改进领域**：

1. **可读性改进**
   - 重命名模糊的变量
   - 提取魔法数字为常量
   - 分解长函数
   - 添加注释说明复杂逻辑

2. **可维护性改进**
   - 消除代码重复
   - 应用设计模式
   - 改善错误处理
   - 增强类型注解

3. **性能改进**
   - 优化算法
   - 减少数据库查询
   - 添加缓存
   - 使用懒加载

4. **安全性改进**
   - 加强输入验证
   - 使用参数化查询
   - 实施最小权限原则
   - 加密敏感数据

#### 循环 5：文档循环

**目标**：为代码生成和维护完整的文档。

**流程**：

```
1. 生成代码文档（docstring, 注释）
   ↓
2. 验证文档完整性
   ↓
3. 生成使用示例
   ↓
4. 更新 README 和 API 文档
   ↓
5. 生成架构文档（如需要）
   ↓
6. 重复直到文档完善
```

**提示模板**：

```markdown
**文档生成任务**

**代码：**
```[language]
[粘贴代码]
```

**请生成以下文档：**

1. **函数/类的 docstring**
   - 使用 Google 或 NumPy 风格
   - 包含 Args, Returns, Raises, Examples

2. **使用示例**
   - 展示典型用法
   - 包含边界情况
   - 添加必要注释

3. **类型注解说明**
   - 解释复杂类型
   - 说明泛型约束

4. **注意事项**
   - 已知的限制
   - 性能考虑
   - 线程安全性
```

**示例**：

```markdown
**文档生成任务**

**代码：**
```python
def batch_update_users(user_ids: List[int], updates: Dict[str, Any]) -> Dict[int, bool]:
    results = {}
    for uid in user_ids:
        try:
            user = get_user(uid)
            if user:
                for key, value in updates.items():
                    setattr(user, key, value)
                save_user(user)
                results[uid] = True
            else:
                results[uid] = False
        except Exception as e:
            logger.error(f"Failed to update user {uid}: {e}")
            results[uid] = False
    return results
```

**请生成完整的文档，包括：**
1. 详细的 docstring
2. 使用示例（成功和失败情况）
3. 性能注意事项
4. 错误处理说明
```

**文档类型**：

1. **代码级文档**
   - Docstrings
   - 行内注释
   - 类型注解

2. **API 文档**
   - 端点说明
   - 请求/响应格式
   - 错误码说明

3. **用户指南**
   - 安装说明
   - 快速开始
   - 常见用例

4. **开发者文档**
   - 架构说明
   - 开发指南
   - 贡献指南

### 4.2 代码审查工作流

系统的代码审查流程确保 LLM 生成的代码符合标准。

#### 阶段 1：准备

**明确审查标准**

在开始审查前，定义清晰的评估标准：

```markdown
**代码审查标准**

**功能正确性**
- ✅ 实现了所有需求
- ✅ 处理了边界情况
- ✅ 错误处理完善

**安全性**
- ✅ 输入验证
- ✅ 输出编码
- ✅ 认证和授权
- ✅ 敏感数据保护

**性能**
- ✅ 时间复杂度合理
- ✅ 无明显瓶颈
- ✅ 资源使用高效

**可维护性**
- ✅ 代码结构清晰
- ✅ 命名规范统一
- ✅ 注释充分
- ✅ 易于测试

**测试覆盖**
- ✅ 单元测试完整
- ✅ 边界情况覆盖
- ✅ 异常情况测试

**文档**
- ✅ API 文档完整
- ✅ 代码注释充分
- ✅ 使用示例清晰
```

#### 阶段 2：LLM 辅助审查

使用 LLM 进行初步代码审查，提高效率。

**提示模板**：

```markdown
**代码审查任务**

**代码背景：**
- 功能：[简述功能]
- 文件：[文件路径]
- 相关 PR/Issue：[#编号]

**代码：**
```[language]
[粘贴代码或 diff]
```

**审查重点：**

1. **正确性**：是否有逻辑错误？
2. **安全性**：是否存在安全漏洞？
3. **性能**：是否有性能问题？
4. **可读性**：命名和结构是否清晰？
5. **测试**：是否有足够的测试覆盖？
6. **文档**：文档是否完整？

**请为每个发现的问题提供：**
- 问题编号（#1, #2, ...）
- 问题描述
- 严重程度（🔴 高 / 🟡 中 / 🟢 低）
- 具体位置（行号）
- 修复建议
- 示例代码（如适用）

**最后提供：**
- 总体评价
- 优先修复的问题列表
- 是否建议批准/需修改/需拒绝
```

**示例**：

```markdown
**代码审查任务**

**代码背景：**
- 功能：用户密码重置
- 文件：app/routes/auth.py
- 相关 PR: #123

**代码：**
```python
@app.post("/reset-password")
async def reset_password(request: ResetPasswordRequest, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.email == request.email).first()

    if not user:
        return {"message": "If the email exists, a reset link was sent"}

    token = generate_reset_token()
    user.reset_token = token
    user.reset_token_expiry = datetime.now() + timedelta(hours=1)
    db.commit()

    send_email(user.email, f"Reset token: {token}")

    return {"message": "If the email exists, a reset link was sent"}
```

**请进行全面审查。**
```

**LLM 审查响应示例**：

```markdown
**代码审查报告**

## 发现的问题

### 🔴 #1: 安全漏洞 - Token 可预测性
**严重程度：** 高
**位置：** 第 6 行
**问题：** `generate_reset_token()` 可能生成可预测的 token
**风险：** 攻击者可能猜测 token 并重置他人密码
**修复建议：**
```python
import secrets

def generate_reset_token() -> str:
    return secrets.token_urlsafe(32)
```

### 🔴 #2: 安全漏洞 - Token 明文传输
**严重程度：** 高
**位置：** 第 13 行
**问题：** reset token 通过明文邮件发送
**风险：** 邮件被拦截可能导致账户劫持
**修复建议：**
- 使用加密的临时链接而非 token 本身
- 或设置 token 为一次性使用

### 🟡 #3: 错误处理缺失
**严重程度：** 中
**位置：** 第 10 行
**问题：** 数据库操作可能失败但未处理
**修复建议：**
```python
try:
    db.commit()
except Exception as e:
    logger.error(f"Failed to save reset token: {e}")
    db.rollback()
    raise HTTPException(500, "Failed to process request")
```

### 🟡 #4: 缺少速率限制
**严重程度：** 中
**位置：** 整个端点
**问题：** 无速率限制，可能被滥用
**修复建议：**
- 添加 IP 速率限制（如每分钟 5 次）
- 添加邮箱速率限制（如每小时 3 次）

### 🟢 #5: 日志记录不足
**严重程度：** 低
**位置：** 整个端点
**问题：** 缺少审计日志
**修复建议：**
```python
logger.info(f"Password reset requested for email: {request.email}")
```

## 总体评价

**功能：** 基本功能实现正确 ✅
**安全性：** 存在严重安全问题 🔴
**代码质量：** 结构清晰，但缺少错误处理 🟡
**文档：** 无注释 🟢

**建议：** ❌ 需修改

**优先修复：**
1. 🔴 修复 token 生成问题（#1）
2. 🔴 改进 token 传输方式（#2）
3. 🟡 添加错误处理（#3）
4. 🟡 添加速率限制（#4）
```

#### 阶段 3：讨论和实施

**对每个建议进行讨论**

```markdown
**关于建议 #3：错误处理**

建议原文：
> 添加 try-except 处理数据库提交可能失败的情况

我的考虑：
我考虑过这个方案，但选择了另一个方案：
- 使用 FastAPI 的依赖注入自动处理数据库会话
- 在中间件层面统一处理数据库异常

你觉得这个方案可行吗？还是有潜在问题？
```

**应用接受的改进**

```markdown
"请应用以下改进建议：

**#1: 修复 token 生成**
使用 `secrets.token_urlsafe(32)` 替代当前的 token 生成方法

**#3: 添加错误处理**
为数据库操作添加 try-except 块

**#5: 添加日志记录**
在关键操作点添加日志

请生成改进后的完整代码。"
```

### 4.3 TDD 与 LLM 结合

测试驱动开发（TDD）与 LLM 结合，可以显著提高代码质量和开发效率。

#### TICODER 工作流

TICODER 是一个将 TDD 与 LLM 结合的研究工作流。

**步骤 1：编写测试用例**

**提示模板**：

```markdown
**测试生成任务**

**功能描述：**
[描述要实现的功能]

**要求：**
- 生成全面的测试用例
- 覆盖正常情况
- 覆盖边界情况
- 覆盖异常情况
- 使用 [测试框架：pytest/Jest/etc]

**请生成：**
1. 测试类/测试套件结构
2. 测试用例列表
3. 每个测试的详细实现
4. 测试数据和 fixtures
```

**示例**：

```markdown
**测试生成任务**

**功能描述：**
创建一个 User 类，用于管理用户账户：
- 属性：id, username, email, password_hash
- 方法：register(), authenticate(), change_password()

**要求：**
- 使用 pytest
- 测试所有公开方法
- 覆盖边界和异常情况
- 使用 mock 隔离外部依赖

**请生成完整的测试套件。**
```

**生成的测试示例**：

```python
import pytest
from myapp.models import User
from myapp.exceptions import (
    InvalidUsernameError,
    DuplicateEmailError,
    InvalidPasswordError
)

class TestUserRegistration:
    """用户注册测试"""

    def test_register_with_valid_data(self):
        """测试使用有效数据注册用户"""
        user = User.register(
            username="alice",
            email="alice@example.com",
            password="SecurePass123!"
        )

        assert user.id is not None
        assert user.username == "alice"
        assert user.email == "alice@example.com"
        assert user.password_hash is not None
        assert user.password_hash != "SecurePass123!"

    def test_register_with_duplicate_email(self):
        """测试使用重复邮箱注册应失败"""
        User.register(
            username="alice",
            email="alice@example.com",
            password="SecurePass123!"
        )

        with pytest.raises(DuplicateEmailError):
            User.register(
                username="bob",
                email="alice@example.com",
                password "SecurePass123!"
            )

    def test_register_with_invalid_username(self):
        """测试使用无效用户名应失败"""
        with pytest.raises(InvalidUsernameError):
            User.register(
                username="",  # 空用户名
                email="alice@example.com",
                password="SecurePass123!"
            )

        with pytest.raises(InvalidUsernameError):
            User.register(
                username="a" * 100,  # 过长的用户名
                email="alice@example.com",
                password="SecurePass123!"
            )

    def test_register_with_weak_password(self):
        """测试使用弱密码应失败"""
        with pytest.raises(InvalidPasswordError):
            User.register(
                username="alice",
                email="alice@example.com",
                password="123"  # 太短
            )

class TestUserAuthentication:
    """用户认证测试"""

    def test_authenticate_with_valid_credentials(self):
        """测试使用有效凭据认证"""
        user = User.register(
            username="alice",
            email="alice@example.com",
            password="SecurePass123!"
        )

        authenticated_user = User.authenticate(
            username="alice",
            password="SecurePass123!"
        )

        assert authenticated_user.id == user.id

    def test_authenticate_with_invalid_password(self):
        """测试使用错误密码应失败"""
        User.register(
            username="alice",
            email="alice@example.com",
            password="SecurePass123!"
        )

        with pytest.raises(InvalidPasswordError):
            User.authenticate(
                username="alice",
                password="WrongPassword"
            )

    # ... 更多测试
```

**步骤 2：生成最小实现**

**提示模板**：

```markdown
**实现生成任务**

**测试用例：**
```[language]
[粘贴生成的测试]
```

**任务：**
生成能通过所有测试的最小实现。

**要求：**
- 关注正确性，而非完美
- 实现所有必要的方法
- 确保测试通过
- 不要过度优化
```

**示例**：

```markdown
**实现生成任务**

**测试用例：**
[粘贴上面的测试代码]

**任务：**
生成 User 类的最小实现，使所有测试通过。

**要求：**
1. 实现所有测试调用的方法
2. 包含必要的异常类
3. 密码哈希使用 bcrypt
4. 添加必要的类型注解
5. 保持简单，不要过度设计
```

**生成的实现**：

```python
import bcrypt
from typing import Optional
from dataclasses import dataclass

class InvalidUsernameError(Exception):
    pass

class DuplicateEmailError(Exception):
    pass

class InvalidPasswordError(Exception):
    pass

@dataclass
class User:
    id: Optional[int]
    username: str
    email: str
    password_hash: str

    # 类变量用于跟踪已注册邮箱
    _registered_emails = set()

    @classmethod
    def register(cls, username: str, email: str, password: str) -> 'User':
        """注册新用户"""

        # 验证用户名
        if not username or len(username) > 50:
            raise InvalidUsernameError("Invalid username")

        # 验证邮箱唯一性
        if email in cls._registered_emails:
            raise DuplicateEmailError("Email already registered")

        # 验证密码强度
        if len(password) < 8:
            raise InvalidPasswordError("Password too weak")

        # 哈希密码
        password_hash = bcrypt.hashpw(
            password.encode('utf-8'),
            bcrypt.gensalt()
        ).decode('utf-8')

        # 创建用户
        user = cls(
            id=None,  # 数据库将分配 ID
            username=username,
            email=email,
            password_hash=password_hash
        )

        cls._registered_emails.add(email)
        return user

    @classmethod
    def authenticate(cls, username: str, password: str) -> 'User':
        """认证用户"""
        # 简化实现：在实际应用中查询数据库
        for email in cls._registered_emails:
            if email.startswith(username):  # 简化匹配
                # 这里需要获取实际的用户对象
                # 为简化，假设找到用户
                if bcrypt.checkpw(password.encode(), b"hashed_password"):
                    pass  # 返回用户对象
        raise InvalidPasswordError("Invalid credentials")
```

**步骤 3：迭代改进**

运行测试并修复失败：

```markdown
**测试失败修复**

**当前实现：**
```python
[粘贴当前代码]
```

**测试结果：**
```
[粘贴测试输出]
```

**失败的测试：**
- test_authenticate_with_valid_credentials
- test_register_with_duplicate_email（第 2 次）

**请：**
1. 分析失败原因
2. 提供修复方案
3. 生成修复后的代码
```

**步骤 4：重构和优化**

测试通过后，改进代码质量：

```markdown
**重构任务**

**当前实现：**
```python
[粘贴测试通过的代码]
```

**测试状态：** ✅ 所有测试通过

**重构目标：**
1. 将用户存储迁移到实际的数据库
2. 添加用户 ID 生成逻辑
3. 改进认证查询
4. 添加完整的 docstring

**要求：**
- 保持所有测试通过
- 不改变公共接口
- 提高代码质量
```

**TDD 与 LLM 结合的优势**：

- ✅ **质量保证**：测试先行确保代码符合需求
- ✅ **快速反馈**：立即验证 LLM 生成的代码
- ✅ **重构安全**：测试保护下的重构更安全
- ✅ **文档作用**：测试即文档，展示代码用法
- ✅ **设计指导**：测试驱动更好的接口设计

## 五、工作流模式和策略

### 5.1 Addy Osmani 的 2026 工作流

Addy Osmani（Chrome 开发者关系工程师）分享了他在 2026 年使用 LLM 的完整工作流。

#### 阶段 1：头脑风暴（Brainstorming）

**目标**：探索技术选项，收集最佳实践。

**提示模板**：

```markdown
**技术探索任务**

我想构建一个 [应用类型]。

**需求概述：**
- [核心功能 1]
- [核心功能 2]
- [约束条件]

**请帮我探索：**

1. **技术选项分析**
   - 推荐 3 种技术栈组合
   - 分析每种方案的优缺点
   - 考虑因素：
     * 开发效率
     * 性能
     * 可维护性
     * 社区支持
     * 学习曲线

2. **最佳实践**
   - 该类型应用的行业标准
   - 常见架构模式
   - 需要注意的陷阱

3. **推荐方案**
   - 基于上述分析，推荐最佳方案
   - 说明推荐理由
   - 列出潜在的替代方案
```

**示例**：

```markdown
**技术探索任务**

我想构建一个实时协作的笔记应用。

**需求概述：**
- 多用户实时编辑
- 富文本支持
- 版本历史
- 离线编辑能力
- 移动端支持

**请帮我探索技术选项和最佳实践。**
```

#### 阶段 2：规划（Planning）

**目标**：创建详细的实现计划。

**提示模板**：

```markdown
**项目规划任务**

**选择的技术栈：**
- 前端：[框架]
- 后端：[框架/语言]
- 数据库：[数据库]
- 实时通信：[方案]

**核心功能：**
1. [功能 1]
2. [功能 2]
3. [功能 3]

**请创建详细的项目规划：**

1. **项目结构**
   - 目录结构
   - 文件组织
   - 模块划分

2. **开发顺序**
   - 按优先级排序功能
   - 识别依赖关系
   - 估算开发时间

3. **主要组件**
   - 列出核心组件
   - 说明组件职责
   - 定义组件接口

4. **潜在风险**
   - 技术挑战
   - 复杂功能
   - 性能考虑

5. **第一步任务**
   - 第一个要实现的功能
   - 具体步骤
   - 验收标准
```

#### 阶段 3：实现（Implementation）

**目标**：增量式实现，频繁测试。

**提示模板**：

```markdown
**增量实现任务**

**当前阶段：** [阶段名称，如用户认证]

**任务描述：**
[详细描述要实现的功能]

**上下文：**
- 项目结构：[简要说明]
- 已实现的功能：[列出]
- 相关代码：[引用文件]

**请按以下步骤实现：**

1. **说明你的理解**
   - 重述需求
   - 列出关键点
   - 确认技术方案

2. **生成代码**
   - 完整实现
   - 包含错误处理
   - 添加注释

3. **生成测试**
   - 单元测试
   - 集成测试（如需要）

4. **提供验证步骤**
   - 如何手动测试
   - 预期结果

我会：
1. 测试生成的代码
2. 提供反馈
3. 你再根据反馈改进
```

#### 阶段 4：优化（Optimization）

**目标**：在功能完成后进行优化。

**提示模板**：

```markdown
**性能优化任务**

**功能状态：** ✅ 已完成并通过测试

**当前代码：**
```[language]
[粘贴代码]
```

**性能数据（如有）：**
- [当前响应时间]
- [数据库查询次数]
- [内存使用]

**优化目标：**
- 响应时间 < [目标值]
- 减少数据库查询
- 提高代码效率

**请提供：**

1. **性能分析**
   - 识别瓶颈
   - 分析时间复杂度
   - 标注低效代码

2. **优化方案**
   - 列出 2-3 种优化策略
   - 分析每种方案的影响
   - 推荐最佳方案

3. **优化后的代码**
   - 完整实现
   - 性能提升说明
   - 潜在权衡

4. **验证建议**
   - 如何测量改进
   - 需要监控的指标
```

### 5.2 Simon Willison 的实用方法

Simon Willison（Django 创建者）强调了实用和简化的 LLM 使用方法。

#### 原则 1：从简单版本开始

**提示模板**：

```markdown
**MVP 开发任务**

**功能：** [功能名称]

**让我们先实现最简单的版本：**

**核心功能：**
- [必须功能 1]
- [必须功能 2]

**暂不考虑：**
- ❌ 复杂的错误处理（除基本的外）
- ❌ 性能优化
- ❌ 高级特性
- ❌ 边界情况（除非明显的）

**技术栈：**
- [列出技术]

**请生成：**
1. 最简可行的实现
2. 基本测试
3. 简单的使用说明

我们会在后续迭代中添加其他功能。
```

**示例**：

```markdown
**MVP 开发任务**

**功能：** To-Do List API

**核心功能：**
- 创建任务
- 列出所有任务

**暂不考虑：**
- ❌ 任务编辑
- ❌ 任务删除
- ❌ 任务优先级
- ❌ 截止日期
- ❌ 任务分类

**技术栈：**
- Python 3.11
- FastAPI
- SQLite（使用 SQLAlchemy）

**请生成最简可行的实现。**
```

#### 原则 2：逐步增加复杂度

**迭代计划示例**：

```markdown
**迭代开发计划**

**第 1 轮：MVP**
- ✅ 基本 CRUD 功能
- ✅ 简单的内存存储

**第 2 轮：持久化**
- ✅ 迁移到 SQLite
- ✅ 添加数据库模型

**第 3 轮：验证**
- ✅ 输入验证
- ✅ 错误处理

**第 4 轮：认证**
- ✅ 用户注册和登录
- ✅ 基于用户的资源隔离

**第 5 轮：高级功能**
- ✅ 搜索和过滤
- ✅ 分页
- ✅ 排序

**第 6 轮：优化**
- ✅ 性能优化
- ✅ 缓存
- ✅ 索引优化

让我们开始第 1 轮。
```

#### 原则 3：使用 LLM 进行代码审查

**提示模板**：

```markdown
**代码审查任务**

**角色：**
请扮演一个经验丰富的 [语言/框架] 开发者，
擅长代码审查和最佳实践。

**代码：**
```[language]
[粘贴代码]
```

**审查重点：**

1. **潜在的 Bug**
   - 逻辑错误
   - 边界情况处理
   - 资源泄漏

2. **安全问题**
   - 输入验证
   - 注入攻击
   - 敏感信息泄露

3. **改进机会**
   - 代码简化
   - 性能优化
   - 可读性提升

**请提供：**
- 问题列表（按严重程度）
- 每个问题的具体说明
- 改进建议
- 如可能，改进后的代码
```

#### 原则 4：自动化测试

**提示模板**：

```markdown
**测试生成任务**

**功能代码：**
```[language]
[粘贴功能代码]
```

**请生成全面的测试：**

**要求：**
1. 使用 [测试框架]
2. 覆盖正常情况
3. 覆盖边界情况
4. 覆盖异常情况
5. 包含 mock（如需要）
6. 测试数据 fixtures
7. 参数化测试（如适用）

**测试结构：**
- 测试类/模块组织
- 清晰的测试名称
- 每个测试的 docstring
- Setup 和 teardown（如需要）
```

### 5.3 MVP First 策略

MVP（Minimum Viable Product，最小可行产品）策略强调先交付核心价值。

#### 什么是 MVP

- **M**inimum（最小）- 仅包含核心功能
- **V**iable（可行）- 能够实际使用和测试
- **P**roduct（产品）- 完整的端到端功能

#### MVP 开发流程

```
1. 识别核心功能（P1 用户故事）
   ↓
2. 实现核心功能
   ↓
3. 独立测试
   ↓
4. 部署/演示
   ↓
5. 收集反馈
   ↓
6. 迭代添加功能（P2、P3）
```

#### MVP 提示示例

```markdown
**MVP 开发任务**

**项目：** [项目名称]

**P1 功能（核心 - 必须实现）：**
- [P1-1]
- [P1-2]
- [P1-3]

**P2 功能（重要 - 后续迭代）：**
- [P2-1]
- [P2-2]

**P3 功能（可选 - 最后考虑）：**
- [P3-1]
- [P3-2]

**MVP 范围：**
仅实现 P1 功能，暂不考虑 P2 和 P3。

**技术约束：**
- 使用简单、成熟的技术
- 避免过度设计
- 快速迭代

**请生成：**
1. MVP 实现计划
2. 核心代码
3. 基本测试
```

**示例：博客应用 MVP**

```markdown
**MVP 开发任务**

**项目：** 简单博客应用

**P1 功能（MVP）：**
- 用户注册和登录
- 创建和发布文章
- 查看文章列表
- 查看单篇文章详情

**P2 功能（第 2 迭代）：**
- 编辑和删除文章
- 文章评论
- 文章分类

**P3 功能（第 3 迭代）：**
- 文章搜索
- 用户个人资料
- 文章点赞

**MVP 任务：**
让我们专注于 P1 功能，创建一个可用的博客 MVP。
```

### 5.4 增量交付策略

增量交付是一种持续交付价值的策略。

#### 策略对比

| 策略 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **Big Bang** | 一次性交付完整功能 | 高风险，延迟反馈，集成复杂 | ❌ 不推荐 |
| **MVP First** | 快速验证，降低风险，早期反馈 | 可能需要重构 | ✅ 新项目 |
| **增量交付** | 持续价值，快速反馈，风险分散 | 需要良好架构 | ✅ 大多数项目 |
| **并行开发** | 快速交付，资源充分利用 | 复杂依赖管理，集成风险 | ⚠️ 大团队 |

#### 增量交付实践

**增量计划示例**：

```markdown
**增量交付计划**

**Sprint 1: 用户认证（2 周）**
- 用户注册
- 用户登录
- JWT 认证
- 密码重置

**交付物：**
- ✅ 可独立部署的认证服务
- ✅ API 文档
- ✅ 基本测试

**Sprint 2: 内容管理（2 周）**
- 创建文章
- 编辑文章
- 删除文章
- 文章列表

**交付物：**
- ✅ 可独立部署的内容管理 API
- ✅ 与 Sprint 1 集成
- ✅ 完整测试

**Sprint 3: 社交功能（2 周）**
- 文章评论
- 用户关注
- 通知系统

**交付物：**
- ✅ 社交功能 API
- ✅ 与前序功能集成
- ✅ 集成测试

**Sprint 4: 优化和部署（1 周）**
- 性能优化
- 安全加固
- 生产部署
- 监控设置

**交付物：**
- ✅ 生产就绪的应用
- ✅ 运维文档
- ✅ 监控仪表板
```

**每个 Sprint 后**：

1. **独立测试**
   ```bash
   # 运行测试套件
   pytest tests/

   # 集成测试
   pytest tests/integration/

   # 性能测试
   locust -f load_test.py
   ```

2. **部署到生产**
   ```bash
   # 部署到 staging
   ./deploy.sh staging

   # 冒烟测试
   ./smoke_tests.sh

   # 部署到生产
   ./deploy.sh production
   ```

3. **收集用户反馈**
   - 用户访谈
   - 使用数据分析
   - Bug 报告

4. **调整后续计划**
   - 基于反馈重新优先级
   - 调整技术方案
   - 优化迭代计划

## 六、常见陷阱和解决方案

### 6.1 提示工程陷阱

#### 陷阱 1：信息过载

**问题示例**：

```markdown
❌ "这是我的整个项目（5000 行代码）...

[粘贴 5000 行代码]

请理解所有细节并添加用户角色管理功能"
```

**问题**：
- 超出 LLM 上下文窗口
- LLM 可能忽略或误解信息
- 浪费 token 和时间
- 生成质量下降

**解决方案**：

```markdown
✅ "项目概述：
- 类型：Django REST API
- 功能：博客平台
- 当前状态：已完成文章 CRUD

**相关代码：**

User 模型（models/user.py）：
```python
class User(AbstractUser):
    bio = models.TextField(blank=True)
    avatar = models.URLField(blank=True)
```

认证视图（views/auth.py）：
```python
[只粘贴相关视图]
```

**新功能：** 添加用户角色（admin/editor/author）

请基于这些信息生成角色管理功能。"
```

**最佳实践**：
- ✅ 只提供相关代码片段
- ✅ 使用文件引用而非粘贴
- ✅ 提供项目概述
- ✅ 逐步提供详细信息

#### 陷阱 2：模糊的指令

**问题示例**：

```markdown
❌ "优化这段代码"
"修复这个 bug"
"改进性能"
```

**问题**：
- LLM 不知道优化目标
- 可能误解需求
- 生成不符合预期的结果

**解决方案**：

```markdown
✅ "性能优化任务

**当前代码：**
```python
[粘贴代码]
```

**性能问题：**
- API 响应时间 5 秒
- 数据返回 10,000 条记录
- 用户反馈太慢

**优化目标：**
- 响应时间 < 500ms
- 支持分页
- 添加缓存

**请提供：**
1. 性能分析
2. 优化方案
3. 优化后的代码
4. 预期性能提升"
```

#### 陷阱 3：缺少验证

**问题**：
- 直接使用 LLM 生成的代码
- 不运行测试
- 不进行代码审查
- 不检查安全性

**解决方案**：

建立验证清单：

```markdown
**代码验证清单**

在使用 LLM 生成的代码前，请完成：

□ **语法检查**
  - 代码可以编译/运行
  - 无语法错误

□ **功能验证**
  - 运行单元测试
  - 手动测试核心功能
  - 验证边界情况

□ **代码审查**
  - 检查逻辑正确性
  - 审查安全性
  - 评估可读性

□ **性能测试**
  - 测量响应时间
  - 检查资源使用
  - 识别瓶颈

□ **安全检查**
  - 输入验证
  - SQL 注入检查
  - XSS 检查
  - 敏感数据保护

□ **文档更新**
  - API 文档
  - 代码注释
  - README 更新

只有所有项通过，代码才能合并。
```

### 6.2 工作流陷阱

#### 陷阱 4：过度依赖 LLM

**问题表现**：
- 完全依赖 LLM 编写代码
- 不理解生成的代码
- 无法独立解决问题
- 技术能力退化

**健康使用 LLM 的原则**：

```markdown
**LLM 使用原则**

1. **理解每一行代码**
   - 不使用你不理解的代码
   - 要求 LLM 解释复杂逻辑
   - 主动学习新模式和最佳实践

2. **保持技术判断力**
   - 审查 LLM 的建议
   - 质疑不合理的方案
   - 做出最终决策

3. **定期手动编码**
   - 保持编码技能
   - 不使用 LLM 解决简单问题
   - 定期脱离 LLM 练习

4. **深入学习底层技术**
   - 理解框架和库的原理
   - 学习算法和数据结构
   - 掌握系统设计

5. **LLM 作为助手，而非替代**
   - LLM 加速开发
   - 人类保持控制
   - 最终责任在人
```

#### 陷阱 5：忽略安全性

**常见安全问题**：

```markdown
**安全陷阱示例**

❌ **SQL 注入风险**
```python
# 不安全
query = f"SELECT * FROM users WHERE id = {user_id}"
```

✅ **安全**
```python
# 使用参数化查询
query = "SELECT * FROM users WHERE id = ?"
cursor.execute(query, (user_id,))
```

❌ **硬编码密钥**
```python
SECRET_KEY = "sk-1234567890abcdef"
```

✅ **使用环境变量**
```python
import os
SECRET_KEY = os.getenv("SECRET_KEY")
```

❌ **缺少输入验证**
```python
@app.post("/users")
async def create_user(user: dict):
    # 直接使用用户输入，无验证
    db.add(User(**user))
```

✅ **验证和清理**
```python
@app.post("/users")
async def create_user(user: UserCreate):
    # Pydantic 模型自动验证
    validated_user = user.dict()
    db.add(User(**validated_user))
```
```

**安全审查清单**：

```markdown
**安全审查清单**

在部署代码前，检查：

□ **输入验证**
  - 验证所有用户输入
  - 清理特殊字符
  - 限制输入长度

□ **输出编码**
  - HTML 编码（防止 XSS）
  - JSON 编码
  - URL 编码

□ **注入防护**
  - SQL 注入（使用参数化查询）
  - 命令注入（避免 shell 执行）
  - LDAP 注入

□ **认证和授权**
  - 强密码策略
  - 安全的会话管理
  - 适当的访问控制

□ **敏感数据保护**
  - 加密存储
  - 安全传输（HTTPS）
  - 不记录敏感信息

□ **依赖安全**
  - 定期更新依赖
  - 检查已知漏洞
  - 使用官方来源

□ **配置安全**
  - 环境变量配置
  - 不在代码中硬编码密钥
  - 生产环境配置分离
```

#### 陷阱 6：版本控制混乱

**问题表现**：
- 频繁的 LLM 生成导致提交历史混乱
- 不清晰的提交信息
- 难以回滚
- 丢失工作

**解决方案**：

```markdown
**Git 最佳实践**

**1. 结构化提交信息**
```bash
# 格式
<type>(<scope>): <subject>

<body>

<footer>
```

**示例：**
```bash
git commit -m "feat(auth): add JWT authentication

- Implement JWT token generation
- Add authentication middleware
- Include login and logout endpoints
- Add token refresh mechanism

Closes #123
```

**类型（type）：**
- feat: 新功能
- fix: Bug 修复
- docs: 文档更新
- style: 代码格式（不影响功能）
- refactor: 重构
- test: 添加测试
- chore: 构建/工具变更

**2. 原子提交**
```bash
# ❌ 不好：一次提交多个不相关的变更
git add .
git commit -m "various changes"

# ✅ 好：每个逻辑变更一个提交
git add auth.py
git commit -m "feat(auth): add JWT authentication"

git add tests/test_auth.py
git commit -m "test(auth): add authentication tests"

git add docs/auth.md
git commit -m "docs(auth): document authentication flow"
```

**3. 频繁但有意义的提交**
```bash
# 在完成一个逻辑单元后立即提交
# 不要等待太多小变更累积

# ✅ 好的节奏
完成功能 → 测试 → 提交
完成测试 → 运行 → 提交
修复 bug → 验证 → 提交

# ❌ 不好
完成所有功能 → 一次性提交
```

**4. 使用分支**
```bash
# 为每个功能使用独立分支
git checkout -b feature/user-authentication

# 完成后合并回主分支
git checkout main
git merge feature/user-authentication
```
```

### 6.3 技术陷阱

#### 陷阱 7：幻觉（Hallucination）

**问题**：
- LLM 生成不存在的 API
- 引用错误的库版本
- 虚构功能或参数

**示例**：

```markdown
**幻觉示例**

❌ LLM 生成：
```python
import requests

# 使用不存在的参数
response = requests.get(
    "https://api.example.com",
    magic_param=True  # 此参数不存在
)
```

**验证方法：**

1. **交叉参考官方文档**
   ```python
   # 查看官方文档
   help(requests.get)
   # 或访问 https://requests.readthedocs.io/
   ```

2. **运行测试**
   ```python
   # 尝试运行代码
   try:
       response = requests.get(url, magic_param=True)
   except TypeError as e:
       print(f"参数错误: {e}")
   ```

3. **检查导入**
   ```python
   # 验证导入的模块存在
   import some_library  # 如果不存在会报 ImportError
   ```

4. **使用类型检查**
   ```python
   # 使用 mypy 验证类型注解
   mypy script.py
   ```

**预防措施**：
- ✅ 始终验证生成的代码
- ✅ 查阅官方文档
- ✅ 运行测试
- ✅ 使用 IDE 的自动完成验证
```

#### 陷阱 8：上下文窗口限制

**问题**：
- 大型项目超出 LLM 上下文容量
- 丢失早期信息
- 不一致的结果

**解决方案**：

```markdown
**上下文管理策略**

**1. 模块化**
将项目分解为小模块：
```
project/
├── auth/          # 独立的认证模块
├── users/         # 用户管理模块
├── posts/         # 文章管理模块
└── comments/      # 评论模块
```

**2. RAG（检索增强生成）**
```python
# 使用向量数据库检索相关代码
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings

# 存储代码片段
vectorstore = Chroma.from_documents(
    documents=code_chunks,
    embedding=OpenAIEmbeddings()
)

# 检索相关代码
relevant_docs = vectorstore.similarity_search(
    "用户认证代码",
    k=3  # 返回最相关的 3 个片段
)
```

**3. 知识库**
维护项目文档：
```
docs/
├── architecture.md    # 架构概述
├── auth-flow.md       # 认证流程
├── api-design.md      # API 设计
└── database-schema.md # 数据库模式
```

**4. 引用文件**
```markdown
✅ 不粘贴代码，而是引用：
"请查看 src/models/user.ts 和 src/services/auth.service.ts，
基于这些文件添加用户角色管理。"
```

**5. 定期总结**
```markdown
"让我们总结一下当前进度：

**已完成：**
- ✅ 用户注册和登录
- ✅ JWT 认证
- ✅ 基本的用户 CRUD

**下一步：**
- 添加用户角色（admin/user）

请基于这个上下文继续。"
```
```

#### 陷阱 9：性能退化

**问题**：
- LLM 生成的代码性能不佳
- 未优化的数据库查询
- 低效的算法

**解决方案**：

```markdown
**性能优化工作流**

**1. 基准测试**
建立性能基线：
```python
import time

def benchmark(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f}s")
        return result
    return wrapper

@benchmark
def process_data(data):
    # 实现代码
    pass

# 运行基准
process_data(test_data)
```

**2. 性能分析**
使用分析工具识别瓶颈：

**Python (cProfile):**
```bash
python -m cProfile -s tottime script.py
```

**Node.js (clinic.js):**
```bash
clinic doctor -- node server.js
```

**3. 优化策略**

**算法优化：**
```python
# ❌ O(n²) - 嵌套循环
for i in data:
    for j in data:
        if i == j:
            # 处理
            pass

# ✅ O(n) - 使用集合
data_set = set(data)
for item in data:
    if item in data_set:
        # 处理
        pass
```

**数据库优化：**
```python
# ❌ N+1 查询
users = db.query(User).all()
for user in users:
    posts = db.query(Post).filter(Post.user_id == user.id).all()

# ✅ 使用 JOIN
users = db.query(User).options(
    joinedload(User.posts)
).all()
```

**缓存：**
```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_function(param):
    # 耗时操作
    return result
```

**4. 性能测试**
```python
import pytest
import time

def test_api_response_time():
    start = time.time()
    response = client.get("/api/users")
    end = time.time()

    assert response.status_code == 200
    assert end - start < 0.5  # 响应时间 < 500ms
```

**5. 持续监控**
- 使用 APM 工具（New Relic, Datadog）
- 监控关键指标
- 设置性能警报
```

## 七、进阶技巧

### 7.1 多模型策略

不同的 LLM 在不同任务上有各自的优势。了解每个模型的强项，可以提高效率。

#### 根据任务选择模型

| 任务 | 推荐模型 | 原因 |
|------|----------|------|
| **代码生成** | Claude 3.5 Sonnet | 代码质量高，理解能力强 |
| **创意性任务** | GPT-4o | 创意性强，表达丰富 |
| **快速迭代** | Claude 3.5 Haiku | 速度快，成本低 |
| **复杂推理** | Claude 3.5 Sonnet / GPT-4o | 推理能力强，逻辑严密 |
| **代码审查** | Claude 3.5 Sonnet | 注重细节，识别问题准确 |
| **文档生成** | GPT-4o | 语言表达自然流畅 |
| **测试生成** | Claude 3.5 Haiku | 速度快，覆盖全面 |

#### 组合使用模型

**工作流示例 1：头脑风暴 + 实现**

```markdown
**阶段 1: 头脑风暴（使用 GPT-4o）**

"我想构建一个实时协作应用。
帮我探索技术选项和架构设计。

请：
1. 推荐 3 种技术栈
2. 分析各自的优缺点
3. 提供架构建议"

**阶段 2: 技术实现（使用 Claude 3.5 Sonnet）**

"基于以下架构设计：
[粘贴 GPT-4o 的输出]

请生成初始代码实现。"

**阶段 3: 测试生成（使用 Claude 3.5 Haiku）**

"为以下代码生成测试：
[粘贴代码]

使用 pytest 框架。"

**阶段 4: 代码审查（使用 Claude 3.5 Sonnet）**

"请审查以下代码：
[粘贴代码]

关注正确性、安全性和性能。"
```

**工作流示例 2：多语言项目**

```markdown
**前端（使用 GPT-4o）**
"生成 React 组件代码..."

**后端（使用 Claude 3.5 Sonnet）**
"生成 Python API 代码..."

**测试（使用 Claude 3.5 Haiku）**
"为前后端生成测试..."

**文档（使用 GPT-4o）**
"生成 API 文档和使用指南..."
```

### 7.2 Agentic 工作流

Agentic 工作流是指让 LLM 作为自主 Agent，主动执行复杂任务。

#### 什么是 Agent

Agent 是具有以下特征的工作流：

- **自主性**：主动规划和执行任务
- **工具使用**：调用外部工具（API、数据库、文件系统）
- **规划**：制定和调整计划
- **记忆**：维护上下文和历史

#### Agent 模式

**模式 1：单 Agent 循环**

```markdown
**自主开发 Agent**

"请作为一个全能开发 Agent：

**任务：** 创建用户认证系统

**工作流程：**
1. 分析需求，列出步骤
2. 逐步实现每个组件
3. 测试每个组件
4. 修复发现的问题
5. 生成文档
6. 重复直到完成

**在每个阶段：**
- 说明你的计划
- 列出潜在问题
- 执行任务
- 验证结果
- 报告进度

开始执行。"
```

**模式 2：多 Agent 协作**

```markdown
**多 Agent 协作**

**Planner Agent：**
"请作为一个规划专家，制定实现计划：

任务：[描述任务]

请提供：
1. 详细的实现步骤
2. 每步的输入输出
3. 潜在风险
4. 验证标准"

**Coder Agent：**
"基于以下计划：
[Planner Agent 的输出]

请生成实现代码。
关注代码质量和最佳实践。"

**Reviewer Agent：**
"请审查以下代码：
[Coder Agent 的输出]

审查重点：
- 正确性
- 安全性
- 性能
- 可读性

提供改进建议。"

**Tester Agent：**
"为以下代码生成测试：
[Reviewer Agent 修复后的代码]

生成全面的测试套件。"
```

**模式 3：Agent + 工具链**

```markdown
**Agent 使用工具**

"请作为一个开发 Agent，使用以下工具：

**可用工具：**
1. web-reader: 读取在线文档
2. bash: 执行命令
3. file: 读写文件

**任务：** 升级项目依赖并修复破坏的变更

**流程：**
1. 检查当前依赖版本
2. 搜索最新版本
3. 阅读变更日志
4. 升级依赖
5. 运行测试
6. 修复破坏的变更
7. 重复直到所有测试通过

开始执行。"
```

### 7.3 工具链集成

将 LLM 集成到现有开发工具链中，提高效率。

#### MCP 工具

MCP（Model Context Protocol）工具扩展了 LLM 的能力（详见 04-mcp-tools.md）：

- **web-reader**：读取文档和资源
- **web-search**：搜索最新实践
- **file-system**：文件系统操作
- **database**：数据库查询
- **git**：Git 操作

**示例：使用 MCP 工具研究**

```markdown
**研究任务：探索 FastAPI 最佳实践**

"请使用 web-search 工具搜索 FastAPI 最佳实践，
然后使用 web-reader 阅读官方文档。

基于研究结果，为我们的项目提供最佳实践建议。"
```

#### 集成到开发环境

**推荐工具链**：

```markdown
**开发工具链建议**

**1. IDE / 编辑器**
- Cursor: AI 原生 IDE
- VS Code + Copilot: 经典选择
- JetBrains + AI Assistant: 强大的 IDE

**2. 版本控制**
- Git: 标准版本控制
- GitHub: 代码托管和协作

**3. CI/CD**
- GitHub Actions: CI/CD 自动化
- Docker: 容器化部署

**4. 测试**
- pytest (Python): 单元测试
- Jest (JavaScript): 前端测试
- Playwright: E2E 测试

**5. 文档**
- MCP web-reader: 研究文档
- MCP web-search: 搜索实践
- MkDocs: 文档站点生成

**6. 监控**
- Sentry: 错误跟踪
- Datadog: 性能监控
- LogRocket: 用户会话回放
```

## 八、案例研究

### 8.1 案例 1：从零构建 API

**场景**：为初创公司构建 REST API

**传统方法（无 LLM）**：
- 时间：4 周
- 需要资深开发者
- 查阅大量文档

**LLM 辅助方法**：

**第 1 步：研究（使用 web-reader）**

```markdown
"使用 web-reader 读取 FastAPI 最佳实践文档：
https://fastapi.tiangolo.com/tutorial/

总结关键最佳实践。"
```

**第 2 步：技术选型（使用 web-search）**

```markdown
"搜索 2025 年 Python REST API 最佳实践，
推荐技术栈（数据库、ORM、认证）。"
```

**第 3 步：SpecDD 规划**

```markdown
"创建用户管理 API 的规格：

1. 定义数据模型
2. 设计 API 端点
3. 规划认证方案
4. 列出测试需求"
```

**第 4 步：增量实现（使用 Claude 3.5 Sonnet）**

```markdown
# Sprint 1: 用户认证
"实现用户注册和登录功能..."

# Sprint 2: 用户 CRUD
"添加用户管理端点..."

# Sprint 3: 内容管理
"实现文章 CRUD..."
```

**第 5 步：TDD**

```markdown
"先生成测试，再实现功能。"
```

**第 6 步：代码审查**

```markdown
"请审查以下代码，关注安全性。"
```

**结果**：
- ✅ 时间：2 周（提升 50%）
- ✅ 代码质量：高
- ✅ 测试覆盖：全面
- ✅ 文档：完整

### 8.2 案例 2：重构遗留代码

**场景**：重构 5 年前的代码库

**挑战**：
- 代码混乱，缺少文档
- 性能问题
- 安全漏洞

**LLM 辅助工作流**：

**第 1 步：代码分析**

```markdown
"分析以下代码，识别：
1. 架构问题
2. 安全风险
3. 性能瓶颈
4. 重构优先级"
```

**第 2 步：创建重构规格（Delta Spec）**

```markdown
"创建重构规格：

**当前状态：** [描述]
**期望状态：** [描述]
**变更：** [列出变更]
**风险：** [识别风险]"
```

**第 3 步：增量重构**

```markdown
# 第 1 阶段：修复安全问题
"修复 SQL 注入漏洞..."

# 第 2 阶段：性能优化
"优化数据库查询..."

# 第 3 阶段：代码清理
"重构混乱的函数..."
```

**第 4 步：全面测试**

```markdown
"为重构后的代码生成回归测试。"
```

**第 5 步：性能对比**

```markdown
"对比重构前后的性能。"
```

**结果**：
- ✅ 性能提升 3x
- ✅ 可维护性显著改善
- ✅ 安全漏洞修复
- ✅ 测试覆盖从 0% 提升到 80%

### 8.3 案例 3：调试复杂问题

**场景**：间歇性内存泄漏

**传统方法**：
- 使用内存分析工具
- 手动检查代码
- 时间：1 周

**LLM 辅助方法**：

**第 1 步：日志分析**

```markdown
"分析以下内存使用日志，识别异常模式：
[粘贴日志数据]"
```

**第 2 步：代码审查**

```markdown
"审查以下代码，识别可能的内存泄漏：
[粘贴代码]"
```

**第 3 步：生成诊断工具**

```markdown
"生成一个工具来追踪对象生命周期：
1. 记录对象创建
2. 记录对象销毁
3. 识别未销毁的对象"
```

**第 4 步：定位问题**

```markdown
"基于诊断工具的输出：
[粘贴输出]

分析哪些对象没有被正确释放。"
```

**第 5 步：生成修复方案**

```markdown
"生成修复内存泄漏的代码。"
```

**第 6 步：验证修复**

```markdown
"生成测试来验证内存泄漏已修复。"
```

**结果**：
- ✅ 时间：3 天（提升 57%）
- ✅ 问题彻底解决
- ✅ 获得可复用的诊断工具

## 九、总结

### 9.1 核心要点

通过本章的学习，我们了解了 LLM 编程的最佳实践。以下是关键要点：

**1. 避免单体式输出**
- ✅ 小步骤、迭代开发
- ✅ 每步都可验证
- ✅ 快速反馈和调整

**2. 软件工程基础仍然关键**
- ✅ 良好的命名约定
- ✅ 持续重构
- ✅ 完善的文档
- ✅ 类型注解
- ✅ 自动化测试

**3. 提示工程是核心技能**
- ✅ 结构化提示
- ✅ 具体明确的指令
- ✅ 正向框架
- ✅ 示例驱动

**4. 代码审查必不可少**
- ✅ LLM 辅助审查
- ✅ 人工决策
- ✅ 系统化流程

**5. TDD 与 LLM 结合威力强大**
- ✅ 测试先行
- ✅ 快速反馈
- ✅ 安全重构

**6. 建立系统性工作流**
- ✅ 研究阶段
- ✅ 规划阶段
- ✅ 实现阶段
- ✅ 优化阶段

**7. 避免常见陷阱**
- ✅ 信息过载
- ✅ 模糊指令
- ✅ 缺少验证
- ✅ 过度依赖
- ✅ 忽略安全
- ✅ LLM 幻觉

### 9.2 关键成功因素

成功的 LLM 编程依赖于：

- ✅ **清晰的需求和规格**：SpecDD 方法论
- ✅ **迭代式开发方法**：小步骤、快反馈
- ✅ **严格的测试和审查**：质量保证
- ✅ **持续学习和改进**：跟踪最佳实践
- ✅ **适当的工具支持**：MCP 工具、IDE 集成

### 9.3 持续改进

LLM 编程是一个快速发展的领域。保持持续改进：

**跟踪最新研究**
- 关注学术论文（LLMLOOP、TICODER）
- 阅读专家博客（Addy Osmani、Simon Willison）
- 参与社区讨论

**实验新工具**
- 尝试新的 LLM 模型
- 测试新的 MCP 工具
- 探索 Agentic 工作流

**分享经验**
- 记录成功案例
- 总结失败教训
- 贡献开源项目

### 9.4 下一步

恭喜您完成了《LLM 编程最佳实践》的学习！以下是建议的下一步：

**立即实践**
1. 选择一个实际项目
2. 应用所学技巧
3. 从小功能开始
4. 逐步增加复杂度

**继续学习**
- 📖 阅读 **04-mcp-tools.md**：学习 MCP 工具的使用
- 📖 阅读 **05-workflows.md**：查看实际工作流案例
- 📖 深入研究 SpecDD：**02-specdd-methodology.md**

**加入社区**
- 参与 LLM 编程讨论
- 分享您的经验
- 向他人学习

**记住**：
> "LLM 是强大的编程伙伴，但成功的关键在于系统化的方法论和持续的学习改进。"

祝您在 LLM 编程之旅中取得成功！🚀

---

## 参考资源

### 研究论文
- **LLMLOOP**: 学术研究，五个迭代循环框架
- **TICODER**: TDD 与 LLM 结合的研究

### 专家博客
- **Addy Osmani**: https://medium.com/@addyosmani
- **Simon Willison**: https://simonwillison.net/

### 官方文档
- **Anthropic 最佳实践**: https://www.anthropic.com/engineering/claude-code-best-practices
- **OpenAI 文档**: https://platform.openai.com/docs
- **GitHub Copilot**: https://docs.github.com/en/copilot

### 社区资源
- **457 个 LLMOps 生产案例**: 社区贡献的实践案例
- **Reddit r/LocalLLaMA**: LLM 讨论社区
- **Discord servers**: AI 编程社区

### 相关章节
- **01-introduction.md**: LLM 编程概述
- **02-specdd-methodology.md**: SpecDD 方法论详解
- **04-mcp-tools.md**: MCP 工具使用指南
- **05-workflows.md**: 实际工作流案例
