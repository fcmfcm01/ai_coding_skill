# 04-mcp-tools.md 大纲

## 文档标题
MCP 工具使用指南：扩展 LLM 编程能力

## 一、引言

### 1.1 什么是 MCP
- **全称**：Model Context Protocol（模型上下文协议）
- **目的**：标准化 LLM 与外部工具的交互
- **价值**：扩展 LLM 的能力边界

### 1.2 为什么需要 MCP 工具
- **知识获取**：访问最新信息
- **代码执行**：运行和验证代码
- **文件操作**：读写项目文件
- **API 集成**：调用外部服务

### 1.3 MCP 生态系统
- **核心工具**：web-reader、web-search
- **社区工具**：数百个第三方工具
- **自定义工具**：创建自己的 MCP 工具

## 二、web-reader 工具

### 2.1 工具概述
- **功能**：读取和解析远程网页内容
- **用途**：研究参考材料、获取文档
- **优势**：结构化输出、Markdown 格式

### 2.2 基本使用

#### 参数说明
```yaml
mcp__web_reader__webReader:
  url:
    type: string
    required: true
    description: 要读取的网页 URL

  return_format:
    type: string
    default: "markdown"
    options: ["markdown", "text"]
    description: 返回内容格式

  timeout:
    type: integer
    default: 20
    description: 请求超时时间（秒）

  retain_images:
    type: boolean
    default: true
    description: 是否保留图片

  with_links_summary:
    type: boolean
    default: false
    description: 是否包含链接摘要
```

#### 基本示例
```markdown
# 示例 1：读取 README
请使用 web-reader 工具读取这个项目的 README：
https://github.com/Fission-AI/OpenSpec

然后总结 SpecDD 的核心概念。
```

#### 输出示例
```markdown
LLM 读取的内容：
# OpenSpec

OpenSpec 是一个 SpecDD 工具...

总结：
OpenSpec 的核心概念包括：
1. 规格作为单一真相来源
2. Delta Spec 管理变更
3. 四阶段工作流...
```

### 2.3 实际应用场景

#### 场景 1：研究开源项目
```markdown
# 任务：研究 OpenSpec 项目
请使用 web-reader 按顺序读取：
1. README: https://github.com/Fission-AI/OpenSpec
2. Getting Started 文档: [URL]
3. Concepts 文档: [URL]

然后总结：
- SpecDD 的核心原则
- 工作流程
- 最佳实践
```

#### 场景 2：学习新技术
```markdown
# 任务：学习 FastAPI
请使用 web-reader 读取 FastAPI 官方教程：
https://fastapi.tiangolo.com/tutorial/

然后：
1. 总结 FastAPI 的核心特性
2. 提供一个简单的示例
3. 列出常见陷阱
```

#### 场景 3：获取 API 文档
```markdown
# 任务：理解 Pandas API
请使用 web-reader 读取 Pandas DataFrame 文档：
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html

然后总结：
- DataFrame 的主要方法
- 常用参数
- 使用示例
```

### 2.4 高级技巧

#### 技巧 1：批量读取
```markdown
# 读取多个相关文档
请使用 web-reader 依次读取以下文档：
1. https://example.com/concepts.md
2. https://example.com/api-reference.md
3. https://example.com/examples.md

然后综合回答：
[你的问题]
```

#### 技巧 2：对比阅读
```markdown
# 对比两个工具
请使用 web-reader 读取：
1. Tool A 文档: https://tool-a.dev/docs
2. Tool B 文档: https://tool-b.dev/docs

然后对比分析：
- 功能差异
- 性能对比
- 使用场景建议
```

#### 技巧 3：深度研究
```markdown
# 深度研究一个主题
第 1 步：读取官方文档
[URL]

第 2 步：读取教程
[URL]

第 3 步：读取最佳实践
[URL]

第 4 步：综合总结并给出建议
```

### 2.5 最佳实践

#### ✅ 推荐做法
```markdown
1. 明确指定 URL
2. 说明阅读目的
3. 要求结构化输出
4. 验证信息准确性
5. 交叉参考多个来源
```

#### ❌ 避免的做法
```markdown
1. 不要在不必要的场合使用
2. 不要读取过大的文档（分章节）
3. 不要盲目信任读取的内容
4. 不要忽略版权和许可
```

## 三、web-search 工具

### 3.1 工具概述
- **功能**：搜索最新信息和最佳实践
- **用途**：发现新趋势、查找解决方案
- **优势**：实时信息、多源对比

### 3.2 基本使用

#### 参数说明
```yaml
WebSearch:
  query:
    type: string
    required: true
    description: 搜索查询

  allowed_domains:
    type: array
    description: 限制搜索的域名列表

  blocked_domains:
    type: array
    description: 排除的域名列表
```

#### 基本示例
```markdown
# 示例 1：搜索最佳实践
请搜索 "LLM programming best practices 2026"

然后总结：
- 最新的最佳实践
- 社区推荐的工具
- 常见问题和解决方案
```

#### 输出示例
```markdown
搜索结果：
1. [文章标题](URL) - 摘要...
2. [文章标题](URL) - 摘要...
3. [文章标题](URL) - 摘要...

总结：
2026 年的最佳实践包括：
1. 迭代开发成为主流...
2. 软件工程基础仍然关键...
...
```

### 3.3 实际应用场景

#### 场景 1：查找解决方案
```markdown
# 任务：解决错误
遇到这个错误：
"TypeError: Cannot read property 'map' of undefined"

请搜索这个错误的解决方案，并：
1. 分析可能的原因
2. 提供修复建议
3. 给出预防措施
```

#### 场景 2：研究新技术
```markdown
# 任务：评估新技术栈
请搜索 "Bun vs Node.js performance 2026"

然后对比：
- 性能差异
- 生态系统
- 适用场景
- 迁移成本
```

#### 场景 3：发现最佳实践
```markdown
# 任务：学习 React 最佳实践
请搜索 "React best practices 2026"

然后总结：
- 组件设计模式
- 状态管理方案
- 性能优化技巧
- 常见陷阱
```

### 3.4 高级技巧

#### 技巧 1：限定年份
```markdown
# 搜索最新信息
请搜索 "FastAPI best practices 2026"
（加上年份确保信息最新）
```

#### 技巧 2：限定域名
```markdown
# 仅搜索官方文档
使用 allowed_domains:
["python.org", "fastapi.tiangolo.com"]

搜索 "FastAPI authentication"
```

#### 技巧 3：多轮搜索
```markdown
# 第 1 轮：广泛搜索
搜索 "Python async programming"

# 第 2 轮：深入特定主题
基于第 1 轮结果，搜索 "asyncio best practices"

# 第 3 轮：找到解决方案
搜索 "asyncio error handling patterns"
```

### 3.5 最佳实践

#### ✅ 推荐做法
```markdown
1. 使用具体的查询词
2. 加上年份确保时效性
3. 交叉验证多个来源
4. 优先信任官方文档
5. 记录信息来源
```

#### ❌ 避免的做法
```markdown
1. 不要使用过于宽泛的查询
2. 不要忽略搜索结果的日期
3. 不要只依赖单一来源
4. 不要在关键时刻使用（如安全决策）
```

## 四、组合使用 MCP 工具

### 4.1 研究工作流

#### 工作流 1：深度研究一个主题
```
第 1 步：广泛搜索
→ web-search: "SpecDD methodology"

第 2 步：读取权威来源
→ web-reader: OpenSpec README

第 3 步：深入细节
→ web-reader: OpenSpec Concepts

第 4 步：学习示例
→ web-reader: OpenSpec Examples

第 5 步：综合总结
→ 生成学习笔记
```

#### 工作流 2：问题解决
```
第 1 步：搜索解决方案
→ web-search: "错误信息"

第 2 步：阅读相关文档
→ web-reader: 官方文档

第 3 步：找到示例代码
→ web-search: "示例代码"

第 4 步：实施解决方案
→ 生成修复代码

第 5 步：验证
→ 测试和验证
```

#### 工作流 3：技术选型
```
第 1 步：候选方案
→ web-search: "技术对比"

第 2 步：深入研究
→ web-reader: 各方案官方文档

第 3 步：社区反馈
→ web-search: "方案评价"

第 4 步：决策分析
→ 生成对比报告

第 5 步：做出选择
→ 人工决策
```

### 4.2 实际案例

#### 案例 1：学习新框架
```markdown
# 目标：学习 Next.js 15

# 第 1 步：概述
web-search: "Next.js 15 new features"

# 第 2 步：官方文档
web-reader: https://nextjs.org/docs

# 第 3 步：教程
web-search: "Next.js 15 tutorial"

# 第 4 步：最佳实践
web-search: "Next.js 15 best practices"

# 第 5 步：生成学习指南
"基于以上研究，为我生成一个 Next.js 15 学习指南"
```

#### 案例 2：解决性能问题
```markdown
# 问题：React 应用性能差

# 第 1 步：搜索常见原因
web-search: "React performance issues common causes"

# 第 2 步：阅读优化指南
web-reader: https://react.dev/learn/render-and-commit

# 第 3 步：查找工具
web-search: "React performance profiling tools"

# 第 4 步：生成优化方案
"基于研究结果，为我的 React 应用生成性能优化方案"
```

#### 案例 3：API 集成
```markdown
# 目标：集成 Stripe 支付

# 第 1 步：搜索集成方法
web-search: "Stripe API integration Python"

# 第 2 步：阅读官方文档
web-reader: https://stripe.com/docs/api

# 第 3 步：查找示例
web-search: "Stripe Python FastAPI example"

# 第 4 步：生成集成代码
"基于文档和示例，生成 Stripe + FastAPI 集成代码"
```

## 五、其他常用 MCP 工具

### 5.1 文件系统工具
- **mcp__filesystem**：读写文件
- **用途**：直接操作项目文件

```markdown
# 示例：读取项目文件
请读取项目的 requirements.txt 文件，
然后检查依赖项是否都有最新版本。
```

### 5.2 Git 工具
- **mcp__git**：Git 操作
- **用途**：版本控制集成

```markdown
# 示例：Git 操作
请创建一个新分支 feature/user-auth
并提交当前的更改。
```

### 5.3 数据库工具
- **mcp__database**：数据库操作
- **用途**：查询和管理数据库

```markdown
# 示例：数据库查询
请查询数据库中所有活跃用户，
并生成报告。
```

### 5.4 自定义工具
- 创建自己的 MCP 工具
- 扩展 LLM 能力

```markdown
# 示例：自定义工具
创建一个 MCP 工具来：
1. 调用内部 API
2. 访问私有文档
3. 集成 CI/CD 流程
```

## 六、MCP 工具与 SpecDD

### 6.1 在 SpecDD 各阶段的应用

#### 阶段 1：Specify（规格定义）
```markdown
# 使用 web-search 研究
"搜索类似功能的实现方式"

# 使用 web-reader 阅读
"读取参考项目的规格文档"

# 输出：更完善的规格
```

#### 阶段 2：Plan（技术规划）
```markdown
# 使用 web-search 评估技术栈
"搜索技术栈对比和最佳实践"

# 使用 web-reader 深入了解
"阅读选定技术栈的官方文档"

# 输出：明智的技术决策
```

#### 阶段 3：Tasks（任务分解）
```markdown
# 使用 web-search 查找参考实现
"搜索类似功能的实现示例"

# 使用 web-reader 学习模式
"阅读最佳实践指南"

# 输出：合理的任务分解
```

#### 阶段 4：Implement（代码实现）
```markdown
# 使用 web-search 解决问题
"搜索遇到的错误和解决方案"

# 使用 web-reader 查阅 API
"读取相关 API 文档"

# 输出：高质量的代码实现
```

### 6.2 案例研究：使用 MCP 工具的 SpecDD 工作流

#### 项目：构建用户认证系统

**Step 1: 研究**
```markdown
# 搜索最佳实践
web-search: "JWT authentication best practices 2026"

# 阅读权威文档
web-reader: https://jwt.io/introduction

# 查找示例
web-search: "FastAPI JWT authentication example"
```

**Step 2: 规格定义**
```markdown
# 基于研究结果，创建规格
```

**Step 3: 技术规划**
```markdown
# 评估技术栈
web-search: "bcrypt vs argon2 password hashing"

# 深入了解
web-reader: https://passlib.readthedocs.io/
```

**Step 4: 实现**
```markdown
# 遇到问题时
web-search: "FastAPI dependency injection JWT"

# 查阅文档
web-reader: https://fastapi.tiangolo.com/tutorial/security/
```

## 七、最佳实践和技巧

### 7.1 使用策略

#### 策略 1：信息优先级
```markdown
优先级顺序：
1. 官方文档（web-reader）
2. 权威教程（web-reader）
3. 最新文章（web-search）
4. 社区讨论（web-search）
```

#### 策略 2：验证流程
```markdown
验证三原则：
1. 交叉参考多个来源
2. 检查信息时效性
3. 实验验证关键信息
```

#### 策略 3：成本优化
```markdown
减少调用成本：
1. 缓存常用文档
2. 批量读取相关内容
3. 先搜索后读取
4. 使用具体 URL 而非搜索
```

### 7.2 常见模式

#### 模式 1：探索性学习
```markdown
目标：学习新技术

工作流：
1. web-search: 广泛搜索
2. web-reader: 深入阅读官方文档
3. web-search: 查找教程和示例
4. 实践：动手实验
5. web-search: 解决遇到的问题
```

#### 模式 2：问题驱动
```markdown
目标：解决具体问题

工作流：
1. web-search: 搜索问题
2. web-reader: 阅读相关文档
3. 实践：尝试解决方案
4. 迭代：调整和优化
```

#### 模式 3：对比评估
```markdown
目标：技术选型

工作流：
1. web-search: 搜索对比文章
2. web-reader: 深入了解各方案
3. web-search: 查找社区反馈
4. 分析：生成对比报告
5. 决策：人工选择
```

### 7.3 高级技巧

#### 技巧 1：构建知识库
```markdown
定期使用 MCP 工具：
1. 读取最新文档
2. 提取关键信息
3. 存储到项目知识库
4. 快速访问和复用
```

#### 技巧 2：自动化工作流
```markdown
创建自动化脚本：
1. 定期搜索更新
2. 自动读取文档
3. 生成更新报告
4. 通知团队变更
```

#### 技巧 3：协作增强
```markdown
团队协作：
1. 共享研究结果
2. 维护常用链接列表
3. 创建内部知识库
4. 定期分享新发现
```

## 八、故障排除

### 8.1 常见问题

#### 问题 1：web-reader 无法访问
**症状**：超时或访问被拒绝

**解决方案**：
```markdown
1. 检查 URL 是否正确
2. 确认网站可访问
3. 增加超时时间
4. 使用备选源
```

#### 问题 2：web-search 结果过时
**症状**：信息不是最新的

**解决方案**：
```markdown
1. 在查询中加上年份
2. 使用更具体的查询
3. 限制搜索结果时间范围
4. 交叉验证最新信息
```

#### 问题 3：信息过载
**症状**：太多信息，难以筛选

**解决方案**：
```markdown
1. 使用更具体的查询
2. 限定搜索域名
3. 分步骤搜索
4. 要求 LLM 总结关键点
```

### 8.2 性能优化

#### 优化 1：减少调用次数
```markdown
# ❌ 不好：多次单独调用
"读取文档 A"
"读取文档 B"
"读取文档 C"

# ✅ 好：批量读取
"依次读取文档 A、B、C，然后综合分析"
```

#### 优化 2：使用缓存
```markdown
# 缓存常用文档
第一次：读取完整文档
后续：引用已读取的内容
```

#### 优化 3：精准查询
```markdown
# ❌ 不好：宽泛查询
"Python programming"

# ✅ 好：具体查询
"Python async/await best practices 2026"
```

## 九、工具生态

### 9.1 官方工具
- **web-reader**：网页读取
- **web-search**：网络搜索
- **filesystem**：文件操作
- **git**：版本控制

### 9.2 社区工具
- 数据库工具
- API 集成工具
- CI/CD 工具
- 监控工具

### 9.3 创建自定义工具

#### 步骤 1：定义工具接口
```yaml
name: "my-custom-tool"
description: "做什么"
parameters:
  - name: "param1"
    type: "string"
    required: true
```

#### 步骤 2：实现工具逻辑
```python
def my_custom_tool(param1: str) -> str:
    # 实现逻辑
    return result
```

#### 步骤 3：注册到 MCP
```json
{
  "tools": [
    {
      "name": "my-custom-tool",
      "endpoint": "http://localhost:8000/my-tool"
    }
  ]
}
```

## 十、总结

### 10.1 核心要点
1. **MCP 工具扩展 LLM 能力**
   - web-reader: 读取文档
   - web-search: 搜索信息

2. **组合使用更强大**
   - 研究 → 学习 → 实践
   - 搜索 → 读取 → 应用

3. **在 SpecDD 中的应用**
   - 各阶段都有价值
   - 提高决策质量
   - 加速开发流程

### 10.2 最佳实践总结
- ✅ 明确使用目的
- ✅ 验证信息准确性
- ✅ 交叉参考多个来源
- ✅ 记录信息来源
- ✅ 优化调用成本

### 10.3 下一步
- 阅读 **05-workflows.md**：学习完整的工作流案例
- 实践 MCP 工具：在真实项目中使用
- 探索更多工具：查看 MCP 生态系统

---

**快速参考**：

```markdown
# web-reader 基本用法
"使用 web-reader 读取 [URL]"

# web-search 基本用法
"搜索 [查询词]"

# 组合使用
"1. 搜索 [主题]
 2. 读取 [URL]
 3. 综合分析"
```

**资源链接**：
- MCP 官方文档
- MCP 工具目录
- 社区贡献工具
