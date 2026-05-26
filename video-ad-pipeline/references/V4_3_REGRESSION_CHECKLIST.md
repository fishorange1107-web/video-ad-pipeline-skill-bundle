# v4.3 Regression Checklist — 回归测试清单

> **版本**：v4.3.1 (v4.3 + hotfix)
> **测试组**：A(兼容) / B(新路径) / C(阻断) / D(输出质量)
> **组总计**：A(10) + B(17) + C + D = **47**

---

## Test Group A：Legacy v0.2 Compatibility

| # | 测试项 | 预期 | 结果 |
|---|--------|------|:----:|
| A-1 | 旧项目没有 `p0_style_bible.json` | 不崩溃，fallback config.style，⚠️ WARN | □ |
| A-2 | `p2_assets.json` v0.2 加载 | 不崩溃，Phase 3 走 Legacy Fallback，⚠️ WARN | □ |
| A-3 | 缺 `object_lock_blocks[]` | 不阻断，跳过防变形注入，⚠️ WARN | □ |
| A-4 | 缺 `p3_shot_spatial_references.json` | 不阻断，fallback p3_storyboard.json，⚠️ WARN | □ |
| A-5 | 缺 `p3_arrow_storyboards.json` | 不阻断，fallback p3_storyboard.json，⚠️ WARN | □ |
| A-6 | Phase 4 使用旧 `p3_storyboard.json` | 正常输出提示词，不注入五大块 | □ |
| A-7 | Phase 5 新检查项（G5-3~G5-8） | 只 WARN，不阻断 | □ |
| A-8 | Phase 6 读取旧 `p5_quality_report.md` | 正常读取，不崩溃 | □ |
| A-9 | `_data_contract_version: "0.2"` 旧项目不触发 G2 阻断 | G2-15 ⚠️ 旧项目 | □ |
| A-10 | 旧项目 A-F 模板仍可用 | 正常路由，无 style_lock/spatial 注入 | □ |

## Test Group B：New v0.3 Happy Path

| # | 测试项 | 预期 | 结果 |
|---|--------|------|:----:|
| B-1 | Phase 0.5 生成 Style Bible | main_style/render_medium/shape_language/lighting_rules/起码 5 forbidden_styles/style_lock_block 全部非空 | □ |
| B-2 | Phase 1 写入 style_bible_ref | p1_script.json → style_bible_ref 非空 | □ |
| B-3 | Phase 1 应用 Duration Buffer | generation_duration_sec ≥ narrative_duration_sec + 1s | □ |
| B-4 | Phase 2 生成 asset_prompt_layers | layer_count=7, output_order 完整 | □ |
| B-5 | Phase 2 生成 object_lock_blocks | 所有 products 有 lock + 高风险 props 有 lock | □ |
| B-6 | Phase 2 empty_scene_plates | 禁止人物/手/脸/临时道具（forbidden_elements 完整）| □ |
| B-7 | Phase 3 生成 shot_spatial_references | 每镜包含 camera/spatial_layout/asset_locks/deformation_guards | □ |
| B-8 | Phase 3 生成 arrow_storyboards | 每镜 panel_count 3-5，no_text_caption=true | □ |
| B-9 | Phase 3 Object Lock 继承 | asset_locks 从 object_lock_blocks 匹配 | □ |
| B-10 | Phase 4 注入五大块 | style_lock/spatial/object_lock/duration/negative 全部注入 | □ |
| B-11 | Phase 4 generation_duration_sec | 替代旧段长，detailed≥5s/rapid≥8s | □ |
| B-12 | Phase 4 prompt_injection_audit | 五项全 PASS | □ |
| B-13 | Phase 5 G5-1~G5-9 | 全部 PASS | □ |
| B-14 | project_index files 可追踪 | 所有产物文件路径非空 | □ |
| **B-15** | **Phase 3 arrow_storyboards 输出 layout_direction（v4.3.1 新增）** | 每镜包含 layout_direction/top_to_bottom/panel_order_rule/prompt_zh 含"从上往下排" | □ |
| **B-16** | **9:16 项目 layout_direction = top_to_bottom（v4.3.1 新增）** | 自动根据 aspect_ratio 输出正确方向 | □ |
| **B-17** | **旧项目缺 layout_direction 时只 WARN 不阻断（v4.3.1 新增）** | Phase 3/5 输出 ⚠️ WARN，继续运行 | □ |

## Test Group C：Failure / Blocking Cases

| # | 测试项 | 预期 | 结果 |
|---|--------|------|:----:|
| C-1 | 新项目缺 Style Bible → Phase 0.5 | G0.5-1~7 ⛔ 阻断 | □ |
| C-2 | 新项目缺 Style Bible → Phase 1 | G1-7 ⛔ 阻断 | □ |
| C-3 | 新项目缺 Style Bible → Phase 5 | G5-3 ⛔ 阻断 | □ |
| C-4 | 新项目 p2_assets 仍是 v0.2 | G2-15 ⛔ 阻断 | □ |
| C-5 | 空镜 prompt 含人物/手/脸 | G2-18 ⛔ / G5-5 ⛔ 阻断 | □ |
| C-6 | object_lock 缺基础防变形词（warping/melting/bending） | G2-22 ⛔ / G5-4 ⛔ 阻断 | □ |
| C-7 | spatial reference 缺 foreground/midground/background | G3-5 ⛔ / G5-6 ⛔ 阻断 | □ |
| C-8 | arrow storyboard panel_count = 6（新项目） | G3-8 ⛔ 或降级为 5 + WARN | □ |
| C-9 | prompt_injection_audit 有 FAIL（新项目） | G4-17 ⛔ / G5-9 ⛔ | □ |
| C-10 | duration 超过 15s | G4-16 ⛔ / G5-8 ⛔ | □ |
| C-11 | rapid 模式被降到 5s | G4-16 ⛔ / G5-8 ⛔ | □ |
| C-12 | STYLE_ADHERENCE < 75 分（新项目） | G5-3 ⛔ 阻断 | □ |
| C-13 | 箭头故事板 no_text_caption = false | G3-9 ⛔ / G5-7 ⛔ 阻断 | □ |
| C-14 | 动物角色项目 negative 缺 human hands 禁止词 | STYLE-7 ⛔ 阻断 | □ |

## Test Group D：Prompt Output Quality

| # | 测试项 | 预期 | 结果 |
|---|--------|------|:----:|
| D-1 | 故事板底部无乱码文字 | no_text_caption_policy = true，prompt 明确禁止 | □ |
| D-2 | 箭头只表示运动轨迹 | arrow_policy.forbidden_arrow_usage 含 UI/字幕/标签 | □ |
| D-3 | 不生成 UI 标注 | NEGATIVE 段含对应禁止词 | □ |
| D-4 | 不生成 panel label | 同上 | □ |
| D-5 | 动物角色不出现人手 | STYLE-7 检查 NEGATIVE 含 human hands/fingers/palms | □ |
| D-6 | 硬质物体防变形提示存在 | ADG-4 保证基础 6 词在 negative 中 | □ |
| D-7 | 风格提示不是单纯作品名 | STYLE-6 检查 style_lock_block 有视觉特征拆解 | □ |
| D-8 | 空镜 prompt 不主动要求人物 | ESP-3 检查 | □ |
| D-9 | 跨 segment object_lock 几何描述一致 | ADG-6 检查 | □ |
| D-10 | style_lock_block 跨 segment 一致 | STYLE-4 检查 | □ |
