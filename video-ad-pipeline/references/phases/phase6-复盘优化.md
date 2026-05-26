## Phase 6: 复盘优化

> 适配 pipeline v4.2.5+

### ⚠️ 语义说明

Phase 6 是 **复盘优化**，不是视频生成。视频生成执行（原 v3.10 移除的 Seedance API 调用）已移出主线，当前 pipeline 到 Phase 5 交付提示词包即完成。Phase 6 的目的是从已完成项目中提取经验，反馈到技能配置和流程改进。

### 输入

| 输入 | 来源 | 说明 |
|------|------|------|
| `project_index.json` | 项目根目录 | Phase 0-5 完成状态、耗时、产物路径 |
| Phase 1-5 产物 | 各阶段输出文件 | 剧本/资产/分镜/提示词/质量报告 |
| 质量报告 | `p5_quality_report.md` | scene-logic-judge 评分 + prompt-quality-checklist 结果 |
| Gotchas 命中记录 | SKILL.md Gotchas 表 | 哪些 Gotchas 在本项目中触发 |
| 用户勾选项 | Phase 6 启动时交互 | 用户选择要深度分析的项目 |

### 执行方式

Phase 6 在 **主会话** 执行（不通过 SubAgent），因为需要跨项目访问文件。

**两种模式：**

| 模式 | 触发条件 | 输出 |
|------|---------|------|
| **快速复盘**（rapid） | 单项目完成 / `mode: rapid` | L1 统计摘要 |
| **深度复盘**（detailed） | 积累 ≥3 个项目 / `mode: detailed` | L1+L2+L3 完整报告 |

### 执行步骤

**L1 — 统计层**
- 项目数 / 各 Phase 耗时 / Gotchas 命中数 / 质量评分趋势

**L2 — 归因层**（detailed 模式）
- 根因归类（Phase 分布 + Gotchas 类型分布）
- 高发模式识别（哪些 Phase 问题重复出现）

**L3 — 预测层**（detailed 模式，需 ≥3 个项目）
- 改进建议 + 影响预估
- 用户勾选后 → 可选批量应用到 SKILL.md / phase 文档 / config.json / 子技能

### 输出

| 产出 | 说明 |
|------|------|
| `p6_retrospective.md` | 复盘报告（L1 统计 → L2 归因 → L3 预测） |
| 可选改进建议 | L3 产生的改进项列表，待用户勾选 |
| 可选批量应用 | 用户勾选的改进项自动写入对应文件 |

### 与 pipeline-retrospective 的关系

Phase 6 调用子技能 `pipeline-retrospective` 执行实际分析。若该子技能未安装，降级为内联简化复盘（仅 L1 统计摘要，跳过 L2/L3）。

> 完整复盘引擎文档见 [pipeline-retrospective]
