# ScriptMate 初步架构设计文档

## 1. 架构目标

ScriptMate 的架构以 72 小时 MVP 交付为优先目标，要求系统可运行、可部署、可演示，并为后续扩展保留清晰边界。

设计原则：

- 优先完成端到端主流程
- 前后端职责清晰
- AI 调用集中封装
- 数据模型简单明确
- 通过 Docker Compose 降低部署复杂度

## 2. 总体架构

```text
Browser
  |
  v
Vue 3 + Vite + Element Plus
  |
  | HTTP / JSON
  v
FastAPI Backend
  |
  +-- Project Service
  +-- Document Service
  +-- Analysis Service
  +-- Script Generation Service
  +-- Export Service
  |
  +-- PostgreSQL
  |
  +-- OpenAI Compatible API
```

系统由四个核心部分组成：

- 前端 Web 应用：提供项目管理、文本输入、分析结果展示、剧本展示和导出入口
- 后端 API 服务：承接业务流程、数据持久化、AI 调用和导出处理
- PostgreSQL 数据库：保存项目、原始文本、分析结果和生成剧本
- AI Provider：通过 OpenAI Compatible API 完成剧情分析、角色提取、场景拆分和剧本生成

## 3. 推荐目录结构

```text
scriptmate/
  frontend/
  backend/
  docs/
  README.md
  docker-compose.yml
  .env.example
```

后端结构：

```text
backend/
  app/
    api/
      routes/
    core/
    services/
    repositories/
    models/
    schemas/
    prompts/
  main.py
```

前端结构：

```text
frontend/
  src/
    api/
    components/
    views/
    stores/
    router/
    types/
```

## 4. 前端设计

技术栈：

- Vue 3
- Vite
- Element Plus

核心页面：

- 项目列表页
- 项目工作台页
- 剧本结果页

MVP 阶段可以将主流程集中在项目工作台页：

- 文本粘贴区
- 文件上传控件
- 分析按钮
- 剧情摘要区域
- 角色列表区域
- 场景列表区域
- 剧本生成按钮
- 剧本预览区域
- Markdown 导出按钮

前端职责：

- 收集用户输入
- 调用后端 API
- 展示结构化分析结果
- 展示生成剧本
- 触发导出下载

## 5. 后端设计

技术栈：

- FastAPI
- SQLAlchemy 或 SQLModel
- Pydantic
- PostgreSQL 驱动

后端分层：

- API Layer：定义 HTTP 接口和请求响应模型
- Service Layer：编排业务流程
- Repository Layer：封装数据库访问
- Model Layer：定义数据库实体
- Schema Layer：定义接口数据结构
- AI Client：封装 OpenAI Compatible API 调用
- Prompt Layer：维护分析和生成 Prompt 模板

## 6. 核心模块

### 6.1 Project Service

职责：

- 创建项目
- 查询项目列表
- 查询项目详情

主要接口：

```text
POST /api/projects
GET /api/projects
GET /api/projects/{project_id}
```

### 6.2 Document Service

职责：

- 保存粘贴文本
- 接收 TXT/Markdown 文件
- 读取并存储原始文本内容

主要接口：

```text
POST /api/projects/{project_id}/documents
POST /api/projects/{project_id}/documents/upload
```

### 6.3 Analysis Service

职责：

- 调用 AI 提取剧情摘要
- 提取角色列表
- 拆分场景
- 保存结构化分析结果

主要接口：

```text
POST /api/projects/{project_id}/analysis
GET /api/projects/{project_id}/analysis/latest
```

### 6.4 Script Generation Service

职责：

- 基于原文和分析结果生成剧本
- 保存生成结果
- 支持后续重新生成

主要接口：

```text
POST /api/projects/{project_id}/scripts
GET /api/projects/{project_id}/scripts/latest
```

### 6.5 Export Service

职责：

- 将生成剧本导出为 Markdown 文件
- 后续可扩展 PDF 导出

主要接口：

```text
GET /api/projects/{project_id}/exports/markdown
```

## 7. 数据库设计

### 7.1 projects

保存项目基本信息。

```text
id          UUID / BIGSERIAL
title       VARCHAR
created_at  TIMESTAMP
updated_at  TIMESTAMP
```

### 7.2 source_documents

保存原始文本。

```text
id          UUID / BIGSERIAL
project_id  FK -> projects.id
filename    VARCHAR
content     TEXT
created_at  TIMESTAMP
```

### 7.3 analysis_results

保存 AI 分析结果。

```text
id          UUID / BIGSERIAL
project_id  FK -> projects.id
summary     TEXT
characters  JSONB
scenes      JSONB
events      JSONB
created_at  TIMESTAMP
```

### 7.4 generated_scripts

保存生成剧本。

```text
id              UUID / BIGSERIAL
project_id      FK -> projects.id
script_content  TEXT
created_at      TIMESTAMP
```

### 7.5 users

MVP 阶段预留，可暂不接入完整认证。

```text
id          UUID / BIGSERIAL
name        VARCHAR
email       VARCHAR
created_at  TIMESTAMP
```

## 8. AI 调用设计

AI 服务通过统一客户端封装，兼容 OpenAI、DeepSeek、Qwen 等 OpenAI Compatible API。

环境变量示例：

```text
AI_BASE_URL=https://api.openai.com/v1
AI_API_KEY=your_api_key
AI_MODEL=gpt-4o-mini
```

建议拆分 Prompt：

- `analysis_prompt.md`：剧情摘要、关键事件、角色、场景拆分
- `script_generation_prompt.md`：根据分析结果生成剧本

AI 输出建议使用 JSON 结构，后端再转换为页面展示和 Markdown 剧本。

分析结果结构示例：

```json
{
  "summary": "故事摘要",
  "characters": [
    {
      "name": "张三",
      "role": "男主",
      "relationship": "李四的同学"
    }
  ],
  "scenes": [
    {
      "index": 1,
      "location": "教室",
      "time": "上午",
      "description": "考试结束后，张三和李四交流考试情况。"
    }
  ],
  "events": [
    "张三参加考试",
    "张三和李四讨论最后一道题"
  ]
}
```

## 9. 端到端流程

```text
1. 创建项目
2. 输入或上传原始文本
3. 后端保存 source_document
4. 用户点击分析
5. Analysis Service 调用 AI
6. 后端保存 analysis_result
7. 前端展示摘要、角色和场景
8. 用户点击生成剧本
9. Script Generation Service 调用 AI
10. 后端保存 generated_script
11. 前端展示剧本
12. 用户导出 Markdown
```

## 10. 部署设计

Docker Compose 服务：

```text
frontend
backend
postgres
```

服务关系：

- frontend 依赖 backend
- backend 依赖 postgres
- backend 通过环境变量连接 AI Provider

建议端口：

```text
frontend: 5173
backend: 8000
postgres: 5432
```

## 11. 错误处理

MVP 阶段需要覆盖以下错误：

- 文件类型不支持
- 输入文本为空
- AI API Key 未配置
- AI 调用超时或失败
- 数据库连接失败
- 项目不存在
- 没有可导出的剧本

前端应展示明确错误消息，后端应返回一致的错误结构。

## 12. 安全与配置

- API Key 只保存在后端环境变量中
- 前端不得暴露 AI API Key
- `.env` 不提交仓库
- 提供 `.env.example`
- 上传文件限制类型和大小

## 13. 里程碑

### Day 1：基础架构

- 初始化前后端项目
- 配置 PostgreSQL
- 配置 Docker Compose
- 完成基础 API 连通

### Day 2：核心 AI 能力

- 实现文本输入和文件上传
- 实现 Prompt 模板
- 实现剧情分析
- 实现角色提取
- 实现场景拆分
- 实现剧本生成

### Day 3：完善和交付

- 实现 Markdown 导出
- 优化 UI
- 完善 README
- 准备 Demo 视频和截图

## 14. 后续扩展

- 用户认证
- 项目权限
- 多版本剧本
- PDF 导出
- 在线剧本编辑器
- Prompt 模板配置
- AI Provider 管理界面
- 生成历史对比
