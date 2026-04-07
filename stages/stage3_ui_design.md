---
name: stage3_ui_design
description: 阶段3 - UI设计。使用Auto UI Factory生成UI Spec和线框图。
---

# Stage 3：UI 设计（UI Design）

## 负责人

**UI Design Agent + Pencil Agent**（使用 `auto-ui-factory`）

## 输入

- `PRD.md`（阶段1输出）
- `api_spec.md`（阶段2输出）

## 输出

- `ui_spec.json` — 完整 UI 规格（符合 schema）
- `wireframes/` — Pencil 线框图文件夹

## 执行流程

### 3.1 UI 需求提取（UI Requirement Extraction）

执行内容：
- 从 PRD 中提取页面、组件、交互需求
- 识别共享组件（导航、表单、反馈组件）
- 补全隐含 UI 需求（加载状态、空状态、分页等）

### 3.2 信息架构设计（Information Architecture）

执行内容：
- 选择导航类型（topbar / sidebar / tabs / drawer）
- 设计页面层级（最多 4 层）
- 模块分组（按功能域 / 用户角色 / 业务流程）
- 定义路由结构和权限守卫

### 3.3 用户流程设计（User Flow）

执行内容：
- 每个核心流程的 Step-by-Step 描述
- 决策点、分支条件、异常路径
- 覆盖：认证流程、CRUD流程、导航流程

### 3.4 UI Spec 生成（UI Spec Generation）

执行内容：
- 基于信息架构 + 用户流程 + API 定义生成完整 UI Spec
- 严格符合 `schemas/ui_spec.json` 格式
- 必须覆盖：所有页面、所有组件、所有变体/状态

输出示例：
```json
{
  "app": {
    "name": "个人博客系统",
    "description": "用户可注册登录、发布文章、评论、点赞的个人博客平台",
    "version": "1.0.0",
    "platforms": ["web"]
  },
  "navigation": {
    "type": "topbar",
    "items": [
      {"label": "首页", "route": "/", "icon": "home"},
      {"label": "写文章", "route": "/write", "icon": "edit"},
      {"label": "个人中心", "route": "/profile", "icon": "user"}
    ]
  },
  "pages": [
    {
      "name": "HomePage",
      "route": "/",
      "layout": "full",
      "sections": [
        {
          "name": "articleList",
          "components": [
            {"type": "searchbar", "name": "searchInput", "props": {"placeholder": "搜索文章..."}},
            {"type": "button", "name": "searchButton", "props": {"label": "搜索", "variant": "primary"}},
            {"type": "list", "name": "articleList", "props": {"renderItem": "ArticleCard"}},
            {"type": "pagination", "name": "pagination", "props": {"pageSize": 10}}
          ]
        }
      ]
    }
  ],
  "components": [
    {"name": "Button", "type": "button", "variants": ["primary", "secondary", "outline"], "states": ["default", "hover", "active", "disabled", "loading"]},
    {"name": "ArticleCard", "type": "card", "variants": ["default", "featured"], "states": ["default", "hover"]}
  ],
  "design_system": {
    "colors": {"primary": "#3B82F6", "secondary": "#6366F1"},
    "spacing": {"base": 4, "unit": "px"},
    "typography": {"font_family": "Inter", "heading_size": "24px", "body_size": "16px"}
  }
}
```

### 3.5 Pencil 线框图生成（Wireframe Design）

执行内容：
- 基于 UI Spec 生成 Pencil XML 格式线框图
- 每个页面一个 .pencil 文件
- 精确坐标（x, y, width, height）
- 灰度线框风格，不做视觉美化

## 阶段门禁

- **Schema 验证**：UI Spec JSON 必须通过 `schemas/ui_spec.json` 验证
- 验证失败：阻断流程，返回修改

## 阶段出口条件

- ✅ UI Spec JSON 通过 schema 验证
- ✅ 线框图生成完成
- ✅ 记录到 `memory/YYYY-MM-DD-ui-design.md`

## 负责 Agent

- UI Design Agent（`auto-ui-factory/agents/ui_design_agent.md`）
- Pencil Agent（`auto-ui-factory/agents/pencil_agent.md`）
