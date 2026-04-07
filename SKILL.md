---
name: fullstack_dev_pipeline
description: 完整全栈开发流水线 - 从需求收集到部署上线的端到端开发流程。整合PM Agent、UI Design、Tech Lead、DEV Agent、Frontend Agent、QA Agent、DevOps Agent。
---

# Full-Stack Development Pipeline

## 定位

面向 OpenClaw 的**完整全栈开发流水线**，覆盖从需求到上线的每一个环节。

## 流程总览

```
需求收集 → 技术方案 → UI设计 → 前后端开发 → 测试验证 → 部署上线
   ↓            ↓          ↓           ↓            ↓         ↓
PM Agent   Tech Lead   Auto UI   DEV+Frontend   QA Agent  DevOps
(pipeline)  Agent      Factory   Agents          (gate)    Agent
```

## 七大阶段

| 阶段 | 负责人 | 输入 | 输出 | 门禁 |
|------|--------|------|------|------|
| 1. 需求收集 | PM Agent | 原始PRD | PRD + 验收标准 | ✅ 用户确认 |
| 2. 技术方案 | Tech Lead | PRD | 架构 + 数据库 + API | ✅ 用户确认 |
| 3. UI设计 | UI Design Agent | PRD | UI Spec + 线框图 | ✅ schema验证 |
| 4. 后端开发 | DEV Agent | API定义 | 可运行代码 + 测试 | ✅ CI测试全绿 |
| 5. 前端开发 | Frontend Agent | UI Spec + API | 可运行前端代码 | ✅ 构建验证 |
| 6. 测试验证 | QA Agent | 所有产出物 | QA报告 | ✅ Critical=0 |
| 7. 部署上线 | DevOps Agent | 完整代码 | Docker镜像 + 部署 | ✅ 线上验收 |

## 目录结构

```
fullstack_dev_pipeline/
├── SKILL.md                          # 本文件
├── stages/                           # 各阶段定义
│   ├── stage1_requirement.md         # 需求收集
│   ├── stage2_technical.md            # 技术方案
│   ├── stage3_ui_design.md           # UI设计
│   ├── stage4_backend.md             # 后端开发
│   ├── stage5_frontend.md            # 前端开发
│   ├── stage6_qa.md                 # 测试验证
│   └── stage7_deploy.md             # 部署上线
├── skills/                           # 可复用的skills
│   └── ...
└── templates/                        # 文档模板
    ├── api_template.md              # API文档模板
    ├── db_schema_template.md        # 数据库设计模板
    └── deploy_template.md          # 部署文档模板
```

## 使用方式

1. 用户提出原始需求
2. 按顺序执行各阶段
3. 每个阶段必须用户确认后才进入下一阶段
4. 测试阶段 QA Agent 出报告，Critical=0 才能部署
5. DevOps Agent 完成最终部署

## 阶段间的数据流

```
raw_prd
  ↓
[Stage1] → prd.json + acceptance_criteria.json
  ↓
[Stage2] → architecture.md + database_schema.md + api_spec.md
  ↓
[Stage3] → ui_spec.json + wireframes/
  ↓
[Stage4] → backend_code/ + tests/
  ↓
[Stage5] → frontend_code/
  ↓
[Stage6] → qa_report.json
  ↓
[Stage7] → docker_image + deployment_status
```
