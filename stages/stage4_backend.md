---
name: stage4_backend
description: 阶段4 - 后端开发。使用TDD流程开发后端API和数据库代码。
---

# Stage 4：后端开发（Backend Development）

## 负责人

**DEV Agent**（使用 TDD 流程）

## 输入

- `api_spec.md`（阶段2输出）
- `database_schema.md`（阶段2输出）
- `acceptance_criteria.json`（阶段1输出）

## 输出

- `backend/` — 完整后端项目代码
- `tests/` — 测试代码（覆盖率 ≥ 80%）

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| 语言 | Node.js / Python / Go |
| 框架 | Express / FastAPI / Gin |
| 数据库 | PostgreSQL / MySQL |
| ORM | Prisma / SQLAlchemy / GORM |
| 缓存 | Redis |
| 测试 | Jest / pytest / testing |

## TDD 开发流程

### 🔴 Step 1：写测试（必须失败）

每个 API endpoint 必须先写测试：

```javascript
// tests/notes.test.js
const request = require('supertest');
const app = require('../src/app');
const { createTestUser, getAuthToken } = require('./helpers');

describe('POST /api/v1/notes', () => {
  let authToken;

  beforeAll(async () => {
    const user = await createTestUser();
    authToken = getAuthToken(user);
  });

  test('should create a note with valid data', async () => {
    const response = await request(app)
      .post('/api/v1/notes')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        title: '测试笔记',
        content: '这是测试内容',
        format: 'plaintext'
      });

    expect(response.status).toBe(201);
    expect(response.body.code).toBe(0);
    expect(response.body.data.title).toBe('测试笔记');
  });

  test('should return 400 for empty content', async () => {
    const response = await request(app)
      .post('/api/v1/notes')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        title: '测试',
        content: '',
        format: 'plaintext'
      });

    expect(response.status).toBe(400);
    expect(response.body.code).toBe(1001);
  });
});
```

### 🟡 Step 2：跑测试（必须失败）

```bash
npm test
# 预期：RED - 测试失败（因为代码还没写）
```

### 🟢 Step 3：写实现（让测试通过）

```javascript
// src/routes/notes.js
const express = require('express');
const router = express.Router();
const { body, validationResult } = require('express-validator');
const { Note } = require('../models');
const { authenticate } = require('../middleware/auth');

// POST /api/v1/notes
router.post('/',
  authenticate,
  [
    body('title').optional().isString().trim(),
    body('content').notEmpty().withMessage('内容不能为空'),
    body('format').isIn(['markdown', 'richtext', 'plaintext'])
  ],
  async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({
        code: 1001,
        message: '参数错误',
        data: errors.array()
      });
    }

    const note = await Note.create({
      user_id: req.user.id,
      title: req.body.title || '无标题',
      content: req.body.content,
      format: req.body.format
    });

    res.status(201).json({
      code: 0,
      message: '创建成功',
      data: { id: note.id, title: note.title, created_at: note.created_at }
    });
  }
);

module.exports = router;
```

### ✅ Step 4：跑测试（必须通过）

```bash
npm test
# 预期：GREEN - 测试通过
```

### 🔵 Step 5：重构

- 提取重复代码到 middleware
- 优化数据库查询
- 补充注释和文档

### 📦 Step 6：Commit

```bash
git add -A
git commit -m "feat(notes): 完成笔记CRUD API

- POST /notes 创建笔记
- GET /notes 获取列表
- GET /notes/:id 获取详情
- PUT /notes/:id 更新
- DELETE /notes/:id 软删除

[CI Gate: TEST PASS ✅]"
```

## CI Gate 规则

| 条件 | 结果 |
|------|------|
| 测试全部通过 | ✅ 进入下一阶段 |
| 任何测试失败 | 🔴 阻断，修复后再继续 |
| 覆盖率 < 80% | 🔴 阻断，需要补充测试 |

## 项目结构

```
backend/
├── src/
│   ├── routes/           # 路由定义
│   │   ├── auth.js
│   │   ├── notes.js
│   │   ├── tags.js
│   │   └── attachments.js
│   ├── controllers/      # 控制器
│   ├── models/          # 数据模型
│   │   ├── User.js
│   │   ├── Note.js
│   │   ├── Tag.js
│   │   └── Attachment.js
│   ├── middleware/       # 中间件
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   └── validator.js
│   ├── services/        # 业务逻辑
│   ├── utils/           # 工具函数
│   ├── config/          # 配置文件
│   └── app.js           # 应用入口
├── tests/               # 测试文件
│   ├── unit/
│   ├── integration/
│   └── helpers/
├── prisma/             # Prisma schema（如用 Prisma）
│   └── schema.prisma
├── migrations/         # 数据库迁移
├── Dockerfile
├── docker-compose.yml
└── package.json
```

## 验收标准

- [ ] 所有 API endpoint 有测试
- [ ] 测试覆盖率 ≥ 80%
- [ ] 所有测试通过
- [ ] 代码符合 lint 规范
- [ ] 提交信息规范（feat/fix/docs/refactor）

## 阶段出口条件

- ✅ CI 测试全部通过
- ✅ 覆盖率达标
- ✅ 代码已 commit

## 负责 Agent

- DEV Agent（`dmx-multi-agent-engineering` 中的 Backend Agent 配置 + TDD 流程）
