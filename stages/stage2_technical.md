---
name: stage2_technical
description: 阶段2 - 技术方案设计。包含架构设计、数据库设计、API接口定义。
---

# Stage 2：技术方案设计（Technical Design）

## 负责人

**Tech Lead Agent**

## 输入

- `PRD.md`（阶段1输出）
- `acceptance_criteria.json`（阶段1输出）

## 输出

- `architecture.md` — 系统架构设计文档
- `database_schema.md` — 数据库设计文档
- `api_spec.md` — API 接口定义文档

## 执行流程

### 2.1 系统架构设计

输出内容：
```markdown
# 架构设计 - [项目名称]

## 1. 技术栈选型

| 层级 | 技术选型 | 版本 | 说明 |
|------|---------|------|------|
| 前端 | React + TypeScript | 18.x / 5.x | UI框架 |
| 后端 | Node.js / Python / Go | - | API服务 |
| 数据库 | PostgreSQL / MySQL | - | 主数据库 |
| 缓存 | Redis | - | 缓存层 |
| 存储 | S3 / MinIO | - | 文件存储 |
| 部署 | Docker + K8s | - | 容器化 |

## 2. 系统架构图

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Gateway   │────▶│   Backend   │
│  (Web/App)  │     │  (Nginx)    │     │   (API)     │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌───────────────────────────┼───────────────────────────┐
                    │                           │                           │
              ┌─────▼─────┐             ┌──────▼──────┐             ┌──────▼──────┐
              │   Redis    │             │  Database   │             │     S3       │
              │  (Cache)   │             │ (PostgreSQL)│             │  (Storage)   │
              └───────────┘             └─────────────┘             └──────────────┘
```

## 3. 模块划分

| 模块 | 职责 | 技术方案 |
|------|------|---------|
| auth | 认证授权 | JWT + RefreshToken |
| user | 用户管理 | CRUD + 权限控制 |
| content | 内容管理 | CRUD + 搜索 |
| order | 订单处理 | 状态机 + 事务 |

## 4. 安全性设计

- 认证：JWT Bearer Token
- 加密：AES-256-GCM
- 敏感数据：加密存储
- SQL注入：参数化查询
- XSS：输入过滤 + CSP
```

### 2.2 数据库设计

输出内容：
```markdown
# 数据库设计 - [项目名称]

## 数据库选型

- 主库：PostgreSQL 15+
- 缓存：Redis 7+
- 文件存储：S3/MinIO

## ER 图

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│   User   │────▶│   Note   │────▶│   Tag    │
└──────────┘     └────┬─────┘     └──────────┘
                       │
                       ▼
                ┌──────────┐
                │Attachment│
                └──────────┘
```

## 表结构

### users 表
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

### notes 表
```sql
CREATE TABLE notes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    title VARCHAR(200) NOT NULL DEFAULT '无标题',
    content TEXT,
    format VARCHAR(20) NOT NULL DEFAULT 'plaintext',
    is_pinned BOOLEAN DEFAULT FALSE,
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_notes_user ON notes(user_id);
CREATE INDEX idx_notes_deleted ON notes(is_deleted);
CREATE INDEX idx_notes_updated ON notes(updated_at DESC);
-- 全文搜索索引
CREATE INDEX idx_notes_fts ON notes USING GIN(to_tsvector('english', title || ' ' || COALESCE(content, '')));
```

## 约束与索引

| 表 | 约束 | 索引 |
|----|------|------|
| users | UNIQUE(email), UNIQUE(username) | email, username |
| notes | FOREIGN KEY(user_id) | user_id, deleted, updated |
| tags | - | name + user_id |
| attachments | FOREIGN KEY(note_id) | note_id |
```

### 2.3 API 接口定义

输出内容：
```markdown
# API 接口定义 - [项目名称]

## 基础信息

- Base URL：`/api/v1`
- 认证方式：`Bearer Token`
- 数据格式：`JSON`
- 字符编码：`UTF-8`

## 接口列表

### 1. 认证模块

#### POST /auth/register - 用户注册
**请求：**
```json
{
  "username": "string (3-50字符)",
  "email": "string (邮箱格式)",
  "password": "string (8-128字符)"
}
```
**响应（201）：**
```json
{
  "code": 0,
  "message": "注册成功",
  "data": {
    "user_id": "uuid",
    "username": "string",
    "email": "string"
  }
}
```

#### POST /auth/login - 用户登录
**请求：**
```json
{
  "email": "string",
  "password": "string"
}
```
**响应（200）：**
```json
{
  "code": 0,
  "message": "登录成功",
  "data": {
    "access_token": "string (JWT)",
    "refresh_token": "string",
    "expires_in": 3600
  }
}
```

### 2. 笔记模块

#### GET /notes - 获取笔记列表
**Query参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码，默认1 |
| page_size | int | 否 | 每页条数，默认20 |
| keyword | string | 否 | 搜索关键词 |
| tag_id | uuid | 否 | 按标签筛选 |
| folder_id | uuid | 否 | 按文件夹筛选 |

**响应（200）：**
```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": "uuid",
        "title": "string",
        "excerpt": "string (前100字)",
        "format": "markdown|richtext|plaintext",
        "is_pinned": false,
        "tags": [{"id": "uuid", "name": "string"}],
        "created_at": "ISO8601",
        "updated_at": "ISO8601"
      }
    ],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

#### POST /notes - 创建笔记
**请求：**
```json
{
  "title": "string (可选，默认'无标题')",
  "content": "string",
  "format": "markdown|richtext|plaintext",
  "tag_ids": ["uuid"],
  "folder_id": "uuid (可选)"
}
```
**响应（201）：**
```json
{
  "code": 0,
  "message": "创建成功",
  "data": {
    "id": "uuid",
    "title": "string",
    "created_at": "ISO8601"
  }
}
```

#### GET /notes/:id - 获取笔记详情
**响应（200）：**
```json
{
  "code": 0,
  "data": {
    "id": "uuid",
    "title": "string",
    "content": "string",
    "format": "markdown|richtext|plaintext",
    "is_pinned": false,
    "tags": [...],
    "attachments": [...],
    "created_at": "ISO8601",
    "updated_at": "ISO8601"
  }
}
```

#### PUT /notes/:id - 更新笔记
#### DELETE /notes/:id - 删除笔记（软删除）

### 3. 标签模块

#### GET /tags - 获取标签列表
#### POST /tags - 创建标签
#### DELETE /tags/:id - 删除标签

### 4. 文件模块

#### POST /notes/:id/attachments - 上传附件
#### DELETE /attachments/:id - 删除附件

## 统一响应格式

```json
{
  "code": 0,
  "message": "string (错误信息)",
  "data": {} | [] | null
}
```

## 错误码定义

| code | 说明 |
|------|------|
| 0 | 成功 |
| 1001 | 参数错误 |
| 1002 | 缺少必填参数 |
| 2001 | 未登录 |
| 2002 | 登录已过期 |
| 3001 | 资源不存在 |
| 4001 | 权限不足 |
| 5001 | 服务器内部错误 |
```

## API 约束

- 所有写操作需要认证（除 register/login）
- 笔记归属检查：用户只能操作自己的笔记
- 软删除：DELETE 是软删除，物理删除需单独接口
- 频率限制：每个 IP 每分钟 60 次请求
```

## 阶段出口条件

- ✅ 用户确认架构设计
- ✅ 用户确认数据库设计
- ✅ 用户确认 API 接口定义
- ✅ 记录到 `memory/YYYY-MM-DD-technical.md`

## 负责 Agent

- Tech Lead Agent（参考 `dmx-multi-agent-engineering` 中的 Tech Lead 配置）
