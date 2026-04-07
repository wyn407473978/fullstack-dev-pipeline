---
name: stage1_requirement
description: 阶段1 - 需求收集。使用PM Agent Skills全家桶进行多轮对话，输出PRD和验收标准。
---

# Stage 1：需求收集（Requirement Collection）

## 负责人

**PM Agent**（使用 `pm-agent-skills` 全家桶）

## 输入

- 用户原始需求（PRD 文本）

## 输出

- ` PRD.md` — 完整产品需求文档
- `acceptance_criteria.json` — 验收标准

## 执行流程

### 1.1 需求澄清（Requirement Interview）

触发条件：用户需求模糊或不完整

执行内容：
- 生成至少 10 个澄清问题
- 覆盖：用户、场景、输入输出、边界条件、约束、异常、非功能需求
- 标记：不清晰项（🔴）、矛盾点（🟡）、缺失项（⚪）

### 1.2 需求复述（Requirement Rephrase）

触发条件：用户已回答澄清问题

执行内容：
- 用自己话复述需求（6要素）
- 一句话总结 / 用户 / 问题 / 流程 / 输入输出 / 场景
- 用户确认后才推进

### 1.3 需求补全 + 风险分析（Gap Filling + Risk Analysis）

触发条件：复述已确认

执行内容：
- 补全隐含功能（分层级：P0/P1/P2）
- 识别风险（技术/复杂度/性能/扩展性/数据一致性）
- 风险等级（🔴高/🟡中/🟢低）

### 1.4 PRD 生成（PRD Generation）

触发条件：Gap+Risk 确认后

输出内容：
```markdown
# PRD - [项目名称]
- 版本：v1.0
- 日期：[YYYY-MM-DD]

## 1. 背景与目标
## 2. 用户画像
## 3. 使用场景
## 4. 功能需求
## 5. 非功能需求
## 6. 用户流程
## 7. 页面/模块结构
## 8. 数据结构
## 9. API需求
## 10. 边界条件
## 11. 依赖与前置条件
```

### 1.5 验收标准生成（Acceptance Criteria）

触发条件：PRD 确认后

输出内容：
- 每条需求对应 Given/When/Then 格式
- 覆盖：正常流程、异常流程、边界情况、错误处理、数据校验
- 分级：P0（必须验收）/ P1（建议验收）

## 阶段出口条件

- ✅ 用户确认 PRD v1.0
- ✅ 用户确认验收标准
- ✅ 记录到 `memory/YYYY-MM-DD-pm-session.md`

## 负责 Agent

- PM Agent（使用 `pm-agent-skills/conversation-orchestrator` 调度）
