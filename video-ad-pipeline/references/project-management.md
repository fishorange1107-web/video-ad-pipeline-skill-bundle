# 项目状态管理协议

> video-ad-pipeline v4.2 项目状态管理规范。当前版本使用 `project_index.json` 作为轻量索引，Phase 间的完整数据写入独立产物文件。

---

## project_index.json 模板

```json
{
  "project_name": "FELIPEGARI调酒广告",
  "brand": "FELIPEGARI",
  "created_at": "2026-05-23T08:00:00+08:00",
  "updated_at": "2026-05-23T08:00:00+08:00",
  "mode": "detailed",
  "aspect_ratio": "9:16",
  "phases": {
    "p0": {
      "status": "pending",
      "output_file": null,
      "brainstorm_file": null,
      "completed_at": null,
      "summary": null
    },
    "p1": { "status": "pending", "output_file": null, "completed_at": null, "summary": null },
    "p2": { "status": "pending", "output_file": null, "completed_at": null, "summary": null },
    "p3": { "status": "pending", "output_file": null, "review_file": null, "completed_at": null, "summary": null },
    "p4": { "status": "pending", "output_file": null, "completed_at": null, "summary": null },
    "p5": { "status": "pending", "output_file": null, "completed_at": null, "summary": null },
    "p6": { "status": "pending", "output_file": null, "completed_at": null, "summary": null }
  },
  "dependencies": {
    "p0": [],
    "p1": ["p0"],
    "p2": ["p1"],
    "p3": ["p2"],
    "p4": ["p3"],
    "p5": ["p4"],
    "p6": ["p5"]
  },
  "quality": {
    "skill_scores": {}
  },
  "cost_tracking": {
    "total_api_calls": 0,
    "estimated_cost_rmb": 0,
    "by_phase": {}
  },
  "open_issues": []
}
```

---

## Phase 产物文件

| Phase | 输出文件 | 用途 |
|------|----------|------|
| 0.5 | `p0_brainstorm.json` | 模糊创意孵化输出，供 Phase 0/1 读取 |
| 0 | `p0_strategy.json` | 选题策略、竞品、创意方向、节拍诊断摘要 |
| 1 | `p1_script.md` / `p1_script.json` | 剧本与机器可读分镜基础数据 |
| 2 | `p2_assets.json` | 角色、场景、种子词、资产、镜头语言覆写 |
| 3 | `p3_storyboard.json` / `p3_storyboard_full.md` | 分镜参考帧数据与人类审阅表 |
| 4 | `p4_prompts.json` | 视频提示词包 |
| 5 | `p5_quality_report.md` | 画面逻辑与格式预检报告 |
| 6 | `p6_retrospective.md` | 复盘报告 |

---

## 状态管理规则

1. 每个 Phase 启动前读取 `project_index.json`，确认依赖 Phase 已完成。
2. 每个 Phase 完成后写入自己的输出文件，再更新 `phases.p{N}.status/output_file/completed_at/summary`。
3. 主会话只保留 `project_index.json` 路径和 Phase 摘要，不把完整产物塞回上下文。
4. 回溯修改时，按 `dependencies` 将受影响的下游 Phase 重置为 `pending`。
5. 若 SubAgent 失败，将对应 Phase 标记为 `failed`，并把原因写入 `open_issues`。

---

## 质量与成本

`quality.skill_scores` 记录各子技能的轻量评分，维度建议沿用：完整性、可执行性、一致性、效率、修复成功率、复用率。

`cost_tracking` 只记录主流水线内发生的实际 API 调用。默认情况下，只有 Phase 3 选择实际调用图片生成时会产生 API 成本；外部视频平台生成成本不在主流水线自动统计内，除非用户手动补充。

---

## 推荐项目目录

```text
{project_root}/
├── project_index.json
├── p0_brainstorm.json
├── p0_strategy.json
├── p1_script.md
├── p1_script.json
├── p2_assets.json
├── p3_storyboard.json
├── p3_storyboard_full.md
├── p4_prompts.json
├── p5_quality_report.md
├── p6_retrospective.md
├── assets/
├── references/
├── prompt_library/
└── outputs/
```
