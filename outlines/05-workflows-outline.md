# 05-workflows.md 大纲

## 文档标题
实际工作流案例和示例：端到端的 LLM 编程实践

## 一、引言

### 1.1 本文档目标
- 展示完整的 LLM 编程工作流
- 提供真实案例和示例
- 帮助读者应用于实际项目

### 1.2 工作流类型
- **Greenfield**：从零开始新项目
- **Brownfield**：在现有项目添加功能
- **重构**：改进现有代码
- **问题解决**：调试和优化
- **学习探索**：研究新技术

### 1.3 案例说明
- 所有案例基于真实场景
- 展示完整的决策过程
- 包含代码示例和提示模板
- 标注关键决策点

## 二、工作流 1：Greenfield 项目 - 构建 REST API

### 2.1 项目概述
**目标**：构建一个图书管理 REST API
**技术栈**：Python、FastAPI、PostgreSQL、Pytest
**时间**：2 周（使用 LLM vs 传统 4 周）

### 2.2 SpecDD 阶段

#### Phase 1: Constitution（建立原则）
```markdown
# 提示
"创建项目宪法，包括：
- 代码质量标准（类型注解、文档字符串）
- 测试要求（覆盖率 > 80%）
- API 设计原则（RESTful、版本控制）
- 安全标准（输入验证、SQL 注入防护）"
```

**输出**：`.specify/memory/constitution.md`

#### Phase 2: Specify（定义规格）
```markdown
# 提示
"创建图书管理 API 的功能规格：

用户故事：
1. 管理员可以添加、编辑、删除图书
2. 用户可以浏览和搜索图书
3. 用户可以借阅和归还图书

功能需求：
- FR-001: 系统支持 CRUD 操作
- FR-002: 系统支持全文搜索
- FR-003: 系统跟踪借阅状态

验收标准：
- SC-001: API 响应时间 < 200ms
- SC-002: 测试覆盖率 > 80%"
```

**输出**：`specs/book-api/spec.md`

#### Phase 3: Clarify（澄清规格）
```markdown
# 提示
"基于上述规格，请澄清：
1. 图书数据模型包括哪些字段？
2. 借阅规则是什么（期限、数量限制）？
3. 搜索功能需要支持哪些字段？
4. 是否需要用户认证和授权？"
```

**输出**：更新的 `spec.md`

#### Phase 4: Plan（技术计划）
```markdown
# 使用 MCP 工具研究
"1. web-search: 'FastAPI best practices 2026'
2. web-reader: https://fastapi.tiangolo.com/tutorial/
3. web-search: 'SQLModel vs SQLAlchemy'

然后创建技术计划，包括：
- 技术栈选择和理由
- 数据库架构设计
- API 端点设计
- 项目结构"
```

**输出**：
- `plan.md`
- `data-model.md`
- `api-design.md`

#### Phase 5: Tasks（任务分解）
```markdown
# 提示
"基于技术计划，生成任务列表：
- Phase 1: Setup（项目初始化）
- Phase 2: Foundational（数据库、模型）
- Phase 3: User Story 1 - 图书 CRUD
- Phase 4: User Story 2 - 搜索功能
- Phase 5: User Story 3 - 借阅系统
- Final Phase: 文档和部署

标记可并行的任务 [P]"
```

**输出**：`tasks.md`

### 2.3 实现阶段

#### 迭代 1：项目设置
```markdown
# 提示
"Phase 1, Task 010: 初始化 FastAPI 项目
请生成：
- 项目结构
- requirements.txt
- .gitignore
- 基本的 main.py
- pytest 配置"
```

**代码输出**：
```
book-api/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── api/
│   └── db/
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_api/
├── requirements.txt
└── pyproject.toml
```

#### 迭代 2：数据模型
```markdown
# 提示
"Phase 2, Task 020: 创建数据模型
使用 SQLModel，定义：
1. Book 模型（id, title, author, isbn, status）
2. User 模型（id, username, email）
3. Loan 模型（id, book_id, user_id, loan_date, return_date）

包含：
- 类型注解
- 验证规则
- 文档字符串"
```

**代码输出**：
```python
# src/models/book.py
from typing import Optional
from sqlmodel import Field, SQLModel
from enum import Enum

class BookStatus(str, Enum):
    AVAILABLE = "available"
    BORROWED = "borrowed"

class Book(SQLModel, table=True):
    """图书模型"""
    __tablename__ = "books"

    id: Optional[int] = Field(default=None, primary_key=True)
    title: str = Field(index=True)
    author: str = Field(index=True)
    isbn: str = Field(unique=True, index=True)
    status: BookStatus = Field(default=BookStatus.AVAILABLE)
```

#### 迭代 3：TDD - 测试先行
```markdown
# 提示
"Phase 3, Task 031: 先生成测试
为 Book CRUD 操作生成 pytest 测试：
- test_create_book
- test_read_books
- test_update_book
- test_delete_book
- test_read_book_with_invalid_id

包含 fixtures 和边界情况。"
```

**代码输出**：
```python
# tests/test_books.py
import pytest
from sqlmodel import Session
from src.models.book import Book, BookStatus

def test_create_book(client: TestClient, db: Session):
    """测试创建图书"""
    book_data = {
        "title": "测试书籍",
        "author": "测试作者",
        "isbn": "9787111111111"
    }
    response = client.post("/api/v1/books", json=book_data)
    assert response.status_code == 200
    data = response.json()
    assert data["title"] == book_data["title"]
    assert data["status"] == BookStatus.AVAILABLE
```

#### 迭代 4：实现功能
```markdown
# 提示
"Phase 3, Task 032: 实现图书 CRUD
基于测试，实现：
1. POST /api/v1/books - 创建图书
2. GET /api/v1/books - 获取图书列表
3. GET /api/v1/books/{id} - 获取单个图书
4. PUT /api/v1/books/{id} - 更新图书
5. DELETE /api/v1/books/{id} - 删除图书

要求：
- 输入验证
- 错误处理
- 状态码规范"
```

#### 迭代 5：代码审查
```markdown
# 提示
"请审查以下代码：
[粘贴代码]

审查重点：
1. 是否有安全漏洞？
2. 性能是否可以优化？
3. 代码是否可读？
4. 是否符合 FastAPI 最佳实践？"
```

### 2.4 验证和部署

#### 测试验证
```bash
# 运行测试套件
pytest tests/ -v --cov=src --cov-report=html

# 检查覆盖率
# Coverage: 85%
```

#### 性能测试
```markdown
# 提示
"创建性能测试脚本，使用 locust：
- 100 并发用户
- 测试 /api/v1/books 端点
- 目标：响应时间 < 200ms"
```

#### 文档生成
```markdown
# 提示
"生成 API 文档：
1. OpenAPI 规范
2. README.md（安装、使用、示例）
3. 贡献指南"
```

### 2.5 关键学习点
- ✅ SpecDD 工作流确保清晰的需求
- ✅ TDD 确保代码质量
- ✅ 迭代开发降低复杂度
- ✅ MCP 工具加速研究过程

## 三、工作流 2：Brownfield 项目 - 添加新功能

### 3.1 项目背景
**现有项目**：Django 博客系统
**新功能**：添加评论系统
**挑战**：理解现有代码库，最小化破坏

### 3.2 Delta Spec 方法

#### 创建 Delta Spec
```markdown
# 提示
"现有项目：Django 博客系统
新需求：添加评论功能

生成 Delta Spec：
+ Added: Comment 模型，评论 API，评论 moderation
- Removed: （无）
~ Modified: Post 模型添加 comments_count 字段

包含：
- 数据库迁移
- API 端点变更
- 向后兼容性分析"
```

**输出**：`specs/comment-feature/delta-spec.md`

#### 影响分析
```markdown
# 提示
"分析添加评论功能的影响：
1. 需要修改哪些现有文件？
2. 是否需要数据库迁移？
3. 是否影响现有 API？
4. 如何确保向后兼容？"
```

### 3.3 增量实现

#### Step 1: 数据模型
```markdown
# 提示
"添加 Comment 模型到 Django：
```python
class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_approved = models.BooleanField(default=False)
```

生成迁移文件。"
```

#### Step 2: API 端点
```markdown
# 提示
"添加评论相关的 API 端点：
1. POST /api/posts/{id}/comments - 创建评论
2. GET /api/posts/{id}/comments - 获取评论列表
3. PUT /api/comments/{id} - 更新评论（作者）
4. DELETE /api/comments/{id} - 删除评论（作者/管理员）

保持与现有 API 风格一致。"
```

#### Step 3: 集成测试
```markdown
# 提示
"生成集成测试，确保：
1. 现有功能不受影响
2. 新功能正常工作
3. 数据库迁移成功
4. API 性能可接受"
```

### 3.4 关键学习点
- ✅ Delta Spec 管理变更
- ✅ 向后兼容性验证
- ✅ 增量式降低风险
- ✅ 充分的集成测试

## 四、工作流 3：代码重构 - 性能优化

### 4.1 问题诊断
**场景**：API 响应慢（5 秒）
**目标**：优化到 < 500ms

### 4.2 分析阶段

#### 性能分析
```markdown
# 提示
"这段代码性能不佳：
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

分析：
1. 性能瓶颈在哪里？
2. 数据库查询次数（N+1 问题）？
3. 如何优化？"
```

#### 优化方案
```markdown
# 提示
"基于分析，生成优化后的代码：
1. 使用 select_related/prefetch_related
2. 使用聚合函数
3. 数据库索引
4. 缓存策略"
```

### 4.3 实施优化

#### 优化 1：查询优化
```python
# 优化后的代码
def get_popular_posts(limit=10):
    posts = Post.objects.prefetch_related(
        'comments', 'likes'
    ).select_related('author').annotate(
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

#### 优化 2：添加缓存
```python
from django.core.cache import cache

def get_popular_posts(limit=10):
    cache_key = f'popular_posts_{limit}'
    cached = cache.get(cache_key)
    if cached:
        return cached

    # ... 查询逻辑 ...
    cache.set(cache_key, result, timeout=300)  # 5 分钟
    return result
```

### 4.4 验证优化
```markdown
# 性能对比
优化前：5.2 秒
优化后：0.3 秒
提升：17x
```

### 4.5 关键学习点
- ✅ 性能分析先行
- ✅ 渐进式优化
- ✅ 测量和验证
- ✅ 缓存策略重要

## 五、工作流 4：调试复杂问题

### 5.1 问题描述
**症状**：间歇性内存泄漏
**工具**：LLM + memory_profiler

### 5.2 诊断工作流

#### Step 1：收集信息
```markdown
# 提示
"应用在生产环境中内存持续增长。
请：
1. 列出可能的原因
2. 提供诊断方法
3. 生成 memory_profiler 代码"
```

#### Step 2：分析日志
```markdown
# 提示
"这是内存分析日志：
[粘贴 memory_profiler 输出]

请：
1. 识别内存泄漏位置
2. 分析可能原因
3. 提供修复建议"
```

#### Step 3：定位问题
```markdown
# 发现问题
"全局缓存无限制增长：
```python
cache = {}  # ❌ 问题所在

def get_data(key):
    if key not in cache:
        cache[key] = expensive_operation(key)  # 持续增长
    return cache[key]
```

解决方案：使用 LRU 缓存。"
```

### 5.3 修复问题

#### 实施修复
```python
from functools import lru_cache
from cachetools import LRUCache

# 方案 1: 使用 lru_cache
@lru_cache(maxsize=128)
def get_data(key):
    return expensive_operation(key)

# 方案 2: 使用 cachetools
cache = LRUCache(maxsize=128)
def get_data(key):
    if key not in cache:
        cache[key] = expensive_operation(key)
    return cache[key]
```

#### 验证修复
```bash
# 运行内存分析
python -m memory_profiler myapp.py

# 结果：内存稳定在 100MB
```

### 5.4 关键学习点
- ✅ 系统化诊断方法
- ✅ 工具辅助分析
- ✅ 理解根本原因
- ✅ 验证修复效果

## 六、工作流 5：学习新技术 - Next.js 15

### 6.1 学习目标
**目标**：快速掌握 Next.js 15
**时间**：1 周

### 6.2 学习工作流

#### Day 1: 概述和设置
```markdown
# 提示
"1. web-search: 'Next.js 15 new features'
2. web-reader: https://nextjs.org/docs
3. 总结 Next.js 15 的核心特性和变化"
```

**学习成果**：
- App Router 稳定
- Server Actions 增强
- Turbopack 默认

#### Day 2-3: 核心概念
```markdown
# 提示
"深入阅读 Next.js 文档：
1. App Router 文档
2. Server Actions 文档
3. Data Fetching 文档

为每个主题：
- 总结关键概念
- 提供代码示例
- 列出最佳实践"
```

#### Day 4-5: 实践项目
```markdown
# 提示
"创建一个简单的博客应用：
1. 使用 App Router
2. Server Actions 实现表单
3. Server Components 渲染列表
4. 数据库：SQLite + Prisma"

要求：
- TypeScript
- 代码分块和注释
- 包含测试"
```

#### Day 6-7: 深入和优化
```markdown
# 提示
"基于实践项目：
1. 添加错误处理
2. 优化性能（图片、字体）
3. 添加认证
4. 部署到 Vercel"
```

### 6.3 关键学习点
- ✅ MCP 工具加速学习
- ✅ 官方文档优先
- ✅ 实践巩固理论
- ✅ 项目驱动学习

## 七、常见场景的解决方案

### 7.1 场景 1：数据库迁移
```markdown
# 工作流
1. 分析现有 schema
2. 使用 web-search 查找迁移工具
3. 生成迁移脚本
4. 测试迁移（在 staging）
5. 备份生产数据
6. 执行迁移
7. 验证结果
```

### 7.2 场景 2：API 集成
```markdown
# 工作流
1. web-reader: 阅读 API 文档
2. web-search: 查找集成示例
3. 生成客户端代码
4. 编写测试（mock API）
5. 集成真实 API
6. 错误处理和重试
```

### 7.3 场景 3：性能监控
```markdown
# 工作流
1. web-search: 查找监控工具
2. 选择工具（如 Sentry, Datadog）
3. 集成到项目
4. 配置告警
5. 分析性能数据
6. 优化瓶颈
```

### 7.4 场景 4：安全审查
```markdown
# 工作流
1. 使用 LLM 进行代码审查
2. 运行安全扫描工具（bandit, pylint）
3. 检查 OWASP Top 10
4. 修复发现的问题
5. 验证修复
6. 持续监控
```

## 八、团队协作工作流

### 8.1 代码审查流程

#### 流程设计
```
开发者 → LLM 初步审查 → 提交 PR
    ↓
团队成员审查 → 讨论和修改
    ↓
最终审查 → 合并 → 部署
```

#### 实践示例
```markdown
# PR 模板
## 变更描述
[使用 LLM 生成]

## 测试
[列出测试]

## 检查清单
- [ ] LLM 代码审查通过
- [ ] 所有测试通过
- [ ] 文档已更新
- [ ] 性能影响已评估
```

### 8.2 知识共享

#### 文档维护
```markdown
# 使用 LLM 生成和维护文档
1. API 文档：自动生成
2. README：定期更新
3. 变更日志：自动生成
4. 最佳实践：持续记录
```

#### 团队培训
```markdown
# 新成员 onboarding
1. 项目概述文档
2. 架构说明
3. 代码规范
4. 常见任务指南
5. 故障排除手册
```

## 九、故障排除指南

### 9.1 常见问题和解决方案

#### 问题 1：生成的代码无法运行
```markdown
症状：LLM 生成的代码有语法错误

解决方案：
1. 检查 Python 版本兼容性
2. 验证依赖项版本
3. 运行 linter
4. 要求 LLM 修复错误
```

#### 问题 2：性能不如预期
```markdown
症状：LLM 生成的代码性能差

解决方案：
1. 性能分析和定位瓶颈
2. 要求 LLM 优化特定部分
3. 使用更高效的算法
4. 添加缓存
```

#### 问题 3：代码难以维护
```markdown
症状：LLM 生成的代码可读性差

解决方案：
1. 要求 LLM 重构（改进命名、结构）
2. 添加文档和注释
3. 遵循代码规范
4. 人工审查和改进
```

### 9.2 调试技巧

#### 技巧 1：增量验证
```python
# 不要一次性运行所有代码
# 分步骤验证每个函数

def test_step_1():
    # 验证第一步
    pass

def test_step_2():
    # 验证第二步
    pass
```

#### 技巧 2：日志记录
```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

def my_function():
    logger.debug("开始执行...")
    # ...
    logger.debug("执行完成")
```

#### 技巧 3：断言和检查
```python
def process_data(data):
    assert data is not None, "数据不能为空"
    assert isinstance(data, list), "数据必须是列表"
    # ...
```

## 十、总结和最佳实践

### 10.1 工作流模式总结

#### 模式 1：SpecDD 工作流
```
Constitution → Specify → Clarify → Plan → Validate → Tasks → Implement
```

#### 模式 2：迭代开发
```
简单版本 → 测试 → 反馈 → 改进 → 复杂版本
```

#### 模式 3：TDD 工作流
```
测试 → 实现 → 重构 → 重复
```

### 10.2 成功关键因素
- ✅ **明确的需求**：使用 SpecDD
- ✅ **迭代开发**：小步骤、频繁验证
- ✅ **充分测试**：TDD、自动化测试
- ✅ **代码审查**：LLM + 人工
- ✅ **持续学习**：使用 MCP 工具研究
- ✅ **团队协作**：知识共享和规范

### 10.3 下一步行动

#### 对于初学者
1. 从小项目开始
2. 学习提示工程
3. 实践 SpecDD 工作流
4. 建立代码习惯

#### 对于中级开发者
1. 优化工作流
2. 集成 MCP 工具
3. 建立 SpecDD 规范
4. 分享最佳实践

#### 对于高级开发者
1. 设计 Agentic 工作流
2. 创建自定义 MCP 工具
3. 贡献开源社区
4. 推动团队转型

### 10.4 持续改进

#### 定期评估
```markdown
每季度评估：
- 工作流效率
- 代码质量
- 团队满意度
- 技术债务
```

#### 迭代优化
```markdown
基于评估结果：
1. 识别瓶颈
2. 研究解决方案
3. 试点新方法
4. 全面推广
```

---

## 附录

### A. 提示模板库

#### A.1 规格定义模板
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
- SC-002: [标准 2]"
```

#### A.2 代码生成模板
```markdown
"实现 [功能名称]：

上下文：
- 项目类型：[web/mobile/data]
- 技术栈：[列出技术栈]
- 相关代码：[引用文件]

要求：
1. [要求 1]
2. [要求 2]

包含：
- 类型注解
- 文档字符串
- 错误处理
- 测试用例"
```

#### A.3 代码审查模板
```markdown
"审查以下代码：
[粘贴代码]

审查重点：
1. 正确性：是否有 bug？
2. 安全性：是否有漏洞？
3. 性能：是否可优化？
4. 可读性：是否清晰？
5. 最佳实践：是否合规？"
```

### B. 工具和资源

#### B.1 LLM 编程工具
- **Claude Code**: https://claude.ai/code
- **GitHub Copilot**: https://github.com/features/copilot
- **Cursor**: https://cursor.sh

#### B.2 MCP 工具
- **web-reader**: 文档读取
- **web-search**: 信息搜索
- **更多工具**: https://modelcontextprotocol.io

#### B.3 学习资源
- **Anthropic 官方文档**
- **OpenSpec 仓库**: https://github.com/Fission-AI/OpenSpec
- **Spec Kit 仓库**: https://github.com/github/spec-kit

---

**最终建议**：
LLM 编程是一个强大的工具，但成功的关键在于：
1. **系统化方法**（如 SpecDD）
2. **持续迭代和改进**
3. **保持学习和实验**
4. **分享经验和最佳实践**

开始你的 LLM 编程之旅吧！🚀
