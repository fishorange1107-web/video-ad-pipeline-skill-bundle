# Phase 5 Quality Report — Example

## 1. Executive Summary
- **overall_status**: PASS ✅
- **blocking_count**: 0
- **warning_count**: 0 (new project v0.3, all checks PASS)

## 2. Scene Logic Judge (5.1)
- Score: 125/130 ✅
- 9 维全部 PASS

## 3. Prompt Quality Checklist (5.2)
### 3.1 Base 13 Checks
- ①~⑬ 全部 PASS (13/13)

### 3.2 Extended Checks
- ⑭ ASSET_DEFORMATION_GUARD: PASS ✅ (ADG-1~6 全部通过)
- ⑮ EMPTY_SCENE_PLATE_COMPLIANCE: PASS ✅ (ESP-1~6 全部通过)

## 4. Scene Style Judge (5.3)
- Score: 95/100 ✅
- STYLE-1~8 全部 PASS
- style_lock_block 跨 segment 一致

## 5. Spatial Reference Completeness
- 覆盖率: 7/7 shots (100%)
- 所有字段非空: foreground/midground/background/char_pos/prop_pos/barriers ✅
- object_lock 继承: 全部可追溯 ✅

## 6. Arrow Storyboard Compliance
- panel_count 分布: 3×3panel + 2×4panel + 2×5panel ✅
- no_text_caption_policy: true (全段) ✅
- arrow_policy: keep_arrows=true, forbidden_arrow_usage 完整 ✅
- 跨 panel object_lock_ids 一致 ✅

## 7. Duration Buffer Compliance
| Shot | Narrative | Generation | Handle | Status |
|:----:|:---------:|:----------:|:------:|:------:|
| 01 | 4s | 6s | 2s | ✅ |
| 02 | 3s | 5s | 2s | ✅ |
| 03 | 6s | 8s | 2s | ✅ |
| All | — | detailed≥5s, max≤15s | — | ✅ |

## 8. Prompt Injection Audit Compliance
| Segment | style_lock | spatial_ref | object_lock | duration | negative |
|:-------:|:----------:|:-----------:|:-----------:|:--------:|:--------:|
| seg_01 | PASS | PASS | PASS | PASS | PASS |
| seg_02 | PASS | PASS | PASS | PASS | PASS |
| 项目 | 新项目 v0.3 | 五项全 PASS | ✅ | ✅ | ✅ |

## 9. Final Gate Result (G5-1~G5-9)
| Gate | Status |
|:----:|:------:|
| G5-1 scene-logic-judge | PASS ✅ |
| G5-2 prompt-quality base 13 | PASS ✅ |
| G5-3 STYLE_ADHERENCE | PASS ✅ |
| G5-4 ASSET_DEFORMATION | PASS ✅ |
| G5-5 EMPTY_SCENE_PLATE | PASS ✅ |
| G5-6 SPATIAL_REFERENCE | PASS ✅ |
| G5-7 ARROW_STORYBOARD | PASS ✅ |
| G5-8 DURATION_BUFFER | PASS ✅ |
| G5-9 PROMPT_INJECTION_AUDIT | PASS ✅ |

## 10. Recommended Fixes
- 无（全部 PASS）
