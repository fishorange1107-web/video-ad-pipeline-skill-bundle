# 项目状态文件 Schema（已废弃）

> 此文档保留为历史迁移说明。v4.2 起，video-ad-pipeline 不再使用单一 `{project_slug}_state.json` 作为 Phase 间唯一数据总线。

## 当前规范

当前版本使用：

- `project_index.json`：轻量索引，记录 Phase 状态、输出文件路径、摘要和待处理问题。
- `p0_strategy.json` / `p1_script.json` / `p2_assets.json` / `p3_storyboard.json` / `p4_prompts.json` 等：各 Phase 独立产物文件。
- `p3_storyboard_full.md` / `p5_quality_report.md` / `p6_retrospective.md`：供人工审阅的 Markdown 输出。

请以以下文件为准：

- `references/project-management.md`
- `references/project_index.template.json`
- `references/subagent-specs.md`

## 迁移原则

旧字段按以下方式迁移：

| 旧字段 | 新位置 |
|------|------|
| `current_phase` | `project_index.json → phases.*.status` |
| `phase_history` | `project_index.json → history` |
| `gates.pN.passed` | `project_index.json → phases.pN.status = "completed"` |
| `p0/p1/p2/p3/p4/p5/p6` | 对应独立产物文件 |

新项目不要再创建 `{project_slug}_state.json`。
