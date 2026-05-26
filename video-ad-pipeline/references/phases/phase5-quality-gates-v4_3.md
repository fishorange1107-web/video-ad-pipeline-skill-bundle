# Phase 5 — Quality Gates v4.3

> **版本**：v4.3 · 三层验证体系
> **技能**：scene-logic-judge (5.1) + prompt-quality-checklist v1.5 (5.2) + scene-style-judge v1.0 (5.3)

---

## 1. 三层验证架构

```
Phase 5 Quality Validation
  │
  ├─ 5.1 scene-logic-judge (保留)
  │   画面内容逻辑：9 维 / 130 分制
  │
  ├─ 5.2 prompt-quality-checklist (扩展)
  │   基础项 13 项 (①-⑬)
  │   扩展项 2 项 (⑭ ASSET_DEFORMATION_GUARD, ⑮ EMPTY_SCENE_PLATE_COMPLIANCE)
  │   基础项和扩展项分开计分
  │
  └─ 5.3 scene-style-judge (新增)
       STYLE_ADHERENCE 8 项检查 (STYLE-1 ~ STYLE-8)
       PASS ≥90 / WARN 75-89 / BLOCK <75
```

---

## 2. 整合检查

验证完成后，额外执行 4 项整合检查：

| 检查 | 输入 | 输出 |
|------|------|------|
| SPATIAL_REFERENCE_COMPLETENESS | p3_shot_spatial_references.json | 每镜空间参考覆盖率 |
| ARROW_STORYBOARD_COMPLIANCE | p3_arrow_storyboards.json | panel_count/no_text_caption/arrow_policy/**layout_direction** |
| DURATION_BUFFER_COMPLIANCE | p4_prompts → duration_policy | detailed≥5s/rapid≥8s/max≤15s |
| PROMPT_INJECTION_AUDIT_COMPLIANCE | p4_prompts → prompt_injection_audit | 新项目五项全 PASS |

---

## 3. G5 门禁

| Gate | Check | Level |
|:----:|-------|:----:|
| G5-1 | scene-logic-judge ≥115 PASS / 80-114 WARN / <80 BLOCK | ⛔ |
| G5-2 | prompt-quality-checklist 原 13 项基础检查全部通过（基础分单独统计） | ⛔ |
| G5-3 | STYLE_ADHERENCE: scene-style-judge ≥90 PASS / <75 BLOCK; 旧项目缺 Style Bible 降 WARN | ⛔ |
| G5-4 | ASSET_DEFORMATION_GUARD: 扩展项 ⑭ 通过; 旧项目缺 object_lock_blocks 降 WARN | ⛔ |
| G5-5 | EMPTY_SCENE_PLATE_COMPLIANCE: 扩展项 ⑮ 通过; 旧项目缺 empty_scene_plates 降 WARN | ⛔ |
| G5-6 | SPATIAL_REFERENCE_COMPLETENESS: 每镜空间参考完整; 旧项目缺降 WARN | ⛔ |
| G5-7 | ARROW_STORYBOARD_COMPLIANCE: 每镜 3-5 panel; layout_direction 存在（9:16=top_to_bottom, panel_order_rule 明确 Panel 1 顶部）; 无底部文字; 旧项目缺降 WARN | ⛔ |
| G5-8 | DURATION_BUFFER_COMPLIANCE: detailed≥5s / rapid≥8s / max≤15s; 旧项目降 WARN | ⛔ |
| G5-9 | PROMPT_INJECTION_AUDIT_COMPLIANCE: 新项目五项全 PASS; 旧项目允许 WARN | ⛔新/⚠️旧 |

---

## 4. p5_quality_report.md 结构

```markdown
# Phase 5 Quality Report

## 1. Executive Summary
- overall_status: PASS / WARN / BLOCK
- blocking_count / warning_count

## 2. Scene Logic Judge (5.1)
- 原 9 维结果

## 3. Prompt Quality Checklist (5.2)
### 3.1 Base 13 Checks
### 3.2 Extended Checks (⑭ ASSET_DEFORMATION_GUARD, ⑮ EMPTY_SCENE_PLATE_COMPLIANCE)

## 4. Scene Style Judge (5.3)
- STYLE_ADHERENCE score
- STYLE-1~8 逐项结果
- style consistency summary

## 5. Spatial Reference Completeness
- per-shot coverage
- missing fields
- object_lock inheritance

## 6. Arrow Storyboard Compliance
- panel_count distribution
- no_text_caption_policy / arrow_policy / panel continuity

## 7. Duration Buffer Compliance
- narrative vs generation duration table

## 8. Prompt Injection Audit Compliance
- per-segment audit status
- fallback warnings

## 9. Final Gate Result (G5-1 ~ G5-9)
- PASS / WARN / BLOCK

## 10. Recommended Fixes
- 按 Phase 回溯修改建议
```

---

## 5. 向后兼容

| 场景 | 行为 |
|------|------|
| v0.2 旧项目缺 Style Bible | STYLE_ADHERENCE ⚠️ WARN，G5-3 ⚠️ |
| v0.2 旧项目缺 object_lock_blocks | ASSET_DEFORMATION ⚠️ WARN，G5-4 ⚠️ |
| v0.2 旧项目缺 empty_scene_plates | ESC_PLATE ⚠️ WARN，G5-5 ⚠️ |
| v0.2 旧项目缺 spatial reference | SPATIAL_REF ⚠️ WARN，G5-6 ⚠️ |
| v0.2 旧项目缺 arrow storyboard | ARROW ⚠️ WARN，G5-7 ⚠️ |
| v0.2 旧项目缺 duration_policy | DURATION ⚠️ WARN，G5-8 ⚠️ |
| v0.3 新项目全字段 | 全部检查 PASS 要求 |
