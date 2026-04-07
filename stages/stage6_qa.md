---
name: stage6_qa
description: 阶段6 - 测试验证。QA Agent对所有产出物进行一致性校验和功能验证。
---

# Stage 6：测试验证（QA Validation）

## 负责人

**QA Agent**

## 输入

- `PRD.md`（阶段1输出）
- `acceptance_criteria.json`（阶段1输出）
- `api_spec.md`（阶段2输出）
- `ui_spec.json`（阶段3输出）
- `backend/`（阶段4输出）
- `frontend/`（阶段5输出）

## 输出

- `qa_report.json` — 完整的 QA 验证报告

## 执行流程

### 6.1 PRD vs 实现 一致性检查

检查项：
- [ ] 所有 PRD 中的功能都已实现
- [ ] 所有页面都已开发
- [ ] 所有验收标准都已覆盖测试

### 6.2 API Spec vs Backend 一致性检查

检查项：
- [ ] 所有 API endpoint 已实现
- [ ] 请求/响应格式与 spec 一致
- [ ] 错误码与 spec 一致
- [ ] 认证机制与 spec 一致

### 6.3 UI Spec vs Frontend 一致性检查

检查项：
- [ ] 所有页面已实现
- [ ] 所有组件已创建
- [ ] 组件 props/variants/states 与 spec 一致
- [ ] 路由与 navigation 一致
- [ ] 样式与 design_system 一致

### 6.4 Backend 单元测试验证

检查项：
- [ ] 测试覆盖率 ≥ 80%
- [ ] 核心业务逻辑有测试
- [ ] 边界条件有测试
- [ ] 异常处理有测试

### 6.5 集成测试验证

检查项：
- [ ] API 端到端测试通过
- [ ] 数据库读写正常
- [ ] 缓存机制正常

### 6.6 前端构建验证

检查项：
- [ ] TypeScript 编译无错误
- [ ] 页面可正常渲染
- [ ] 组件无缺失

## QA 报告格式

```json
{
  "report_id": "qa-YYYYMMDD-HHMMSS",
  "timestamp": "ISO8601",
  "project": "项目名称",
  "version": "v1.0",
  "summary": {
    "total_issues": 0,
    "critical": 0,
    "major": 0,
    "minor": 0,
    "pass": true,
    "block_deployment": false
  },
  "checks": [
    {
      "scope": "PRD vs Implementation",
      "status": "PASS|FAIL",
      "issues": []
    },
    {
      "scope": "API Spec vs Backend",
      "status": "PASS|FAIL",
      "issues": []
    },
    {
      "scope": "UI Spec vs Frontend",
      "status": "PASS|FAIL",
      "issues": []
    },
    {
      "scope": "Backend Unit Tests",
      "status": "PASS|FAIL",
      "coverage": 85,
      "issues": []
    },
    {
      "scope": "Integration Tests",
      "status": "PASS|FAIL",
      "issues": []
    },
    {
      "scope": "Frontend Build",
      "status": "PASS|FAIL",
      "issues": []
    }
  ],
  "detailed_issues": [
    {
      "id": 1,
      "severity": "critical|major|minor",
      "scope": "范围",
      "type": "missing_feature|inconsistent|prop_mismatch|...",
      "title": "问题标题",
      "description": "详细描述",
      "location": "文件路径或模块",
      "recommendation": "修复建议",
      "status": "open|resolved|accepted"
    }
  ],
  "coverage": {
    "backend": {
      "lines": 85,
      "functions": 80,
      "branches": 75
    },
    "frontend": {
      "pages_covered": 6,
      "pages_total": 6,
      "components_covered": 18,
      "components_total": 20
    }
  },
  "signatures": {
    "qa_agent": "QA Agent",
    "date": "ISO8601"
  }
}
```

## 问题严重级别定义

| 级别 | 定义 | 影响 |
|------|------|------|
| **Critical** | 功能完全缺失、核心流程不通、数据安全问题 | 必须修复，阻断部署 |
| **Major** | 组件缺失、props不匹配、样式严重偏差 | 必须修复，阻断部署 |
| **Minor** | 命名不一致、注释缺失、minor样式差异 | 建议修复，不阻断 |

## 质量门禁规则

| 条件 | 结果 |
|------|------|
| Critical > 0 | 🔴 阻断部署 |
| Major ≥ 3 | 🔴 阻断部署 |
| Minor 不限 | ⚠️ 记录，不阻断 |
| 所有检查 PASS | ✅ 进入部署 |

## 通过条件

- Critical = 0
- Major < 3
- 覆盖率达标（后端 ≥ 80%，前端页面 100%）

## 阶段出口条件

- ✅ QA 报告生成
- ✅ Critical = 0 且 Major < 3
- ✅ 记录到 `memory/YYYY-MM-DD-qa.md`

## 负责 Agent

- QA Agent（`auto-ui-factory/agents/qa_agent.md`）
