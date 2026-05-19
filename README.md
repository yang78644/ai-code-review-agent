# AI Code Review Agent MVP

Enterprise-grade Multi-Agent AI Code Review Platform.

## Features

- Multi-Agent Workflow
- GitHub PR Auto Review
- Security Analysis
- AST Static Analysis
- Auto Refactor Suggestions
- Redis Queue
- Docker Deployment
- OpenAI Integration

---

# 项目解决的核心痛点

## 1. 人工 Code Review 成本高

传统 PR Review 依赖高级工程师手动审查：

- Review 延迟长
- 人工重复劳动严重
- 不同 Reviewer 标准不统一
- 高峰期 PR 容易堆积

---

## 2. 安全漏洞容易遗漏

自动检测：

- SQL Injection
- XSS
- SSRF
- Secrets 泄露
- Unsafe API 调用

---

## 3. 企业规范无法统一执行

支持：

- Clean Code 分析
- 架构规范分析
- AST 静态分析
- 自动 Refactor 建议

---

# 核心逻辑流（Long Chain Reasoning + Multi-Agent）

GitHub PR Webhook
        ↓
Planner Agent
        ↓
任务拆解（Task Planning）
        ↓
Review Agent / Security Agent
        ↓
Refactor Agent
        ↓
Summary Agent
        ↓
GitHub 自动评论

---

# 启动方式

```bash
cp .env.example .env

docker compose up --build
```

访问：

```bash
http://localhost:3000/health
```
