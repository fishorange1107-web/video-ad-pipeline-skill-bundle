# v4.3 Gate Matrix — 全链路门禁总表

> **版本**：v4.3.1 | 总计 93 项门禁（⛔ 阻断: 80 | ⚠️ 警告: 13）
> > G3-13 对新项目按 ⛔ 统计；旧 v4.3 项目缺字段时降级为 ⚠️ WARN。

---

## G0 — Phase 0 出口门禁（7 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G0-1 | 模式识别成功（A/B/C/D/E 之一命中） | ⛔ |
| G0-2 | 7 个核心维度均已评分 | ⛔ |
| G0-3 | 评分 ≥ 75 | ⚠️ |
| G0-4 | 画幅已确认（9:16/16:9） | ⛔ |
| G0-5 | 产品参考图已提供 | ⛔ |
| G0-6 | 每段时长满足模式约束( detailed≥5s / rapid≥8s) | ⛔ |
| G0-7 | 视觉风格参考已确认（至少关键词或参考作品） | ⚠️ |

## G0.5 — Phase 0.5 出口门禁（8 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G0.5-1 | main_style 非空 | ⛔ |
| G0.5-2 | render_medium 非空 | ⛔ |
| G0.5-3 | shape_language 非空 | ⛔ |
| G0.5-4 | lighting_rules.light_direction 非空 | ⛔ |
| G0.5-5 | color_palette.dominant_hex 至少 3 个 | ⛔ |
| G0.5-6 | forbidden_styles 至少 5 条 | ⛔ |
| G0.5-7 | style_lock_block 包含正向风格 + 禁止风格 | ⛔ |
| G0.5-8 | style_consistency_score_required ≥ 80 | ⚠️ |

## G1 — Phase 1 出口门禁（12 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G1-1 | 分镜表 13 字段全部填写 | ⛔ |
| G1-2 | 时间码格式 `[MM:SS-MM:SS]` 正确 | ⛔ |
| G1-3 | 每个角色 4 维锚定完整 | ⛔ |
| G1-4 | 每镜情绪值已填写 | ⛔ |
| G1-5 | 克制场景已标生命反应字段 | ⛔ |
| G1-6 | 高潮定位满足黄金分割（60s+ 项目） | ⚠️ |
| G1-7 | **★ Style Bible 引用完整性**：p0_style_bible.json 存在、p1_script.json 已写入 style_bible_ref、每个 shot 可追溯到 style_lock_block | ⛔ |
| G1-8 | 每镜时长满足模式约束（detailed≥5s(Duration Buffer) / rapid≥8s） | ⛔ |
| G1-9 | 运镜可行性：无跨功能区摇镜 | ⛔ |
| G1-10 | 运镜可行性：一镜到底+推拉无语义冲突 | ⚠️ |
| G1-11 | 运镜可行性：POV 镜头不走 C 类 | ⛔ |
| G1-12 | **★ 完整行为单元切分**：不切微镜头，按行为单元（起势→过程→收势） | ⛔ |

## G2 — Phase 2 出口门禁（24 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G2-1 | 角色 hex 色值全部锚定 | ⛔ |
| G2-2 | drift_threshold_shot 已设定 | ⛔ |
| G2-3 | identity_reinforcement_trigger 已设定 | ⛔ |
| G2-4 | 每镜情绪≥7 时已标注蒙太奇技法 | ⚠️ |
| G2-5 | 核心行动检查清单 4 项全通过 | ⚠️ |
| G2-6 | 景别-场面调度对应 | ⛔ |
| G2-7 | 室内场景光源有实体来源 | ⛔ |
| G2-8 | 情绪-色彩 HEX 方案匹配 | ⚠️ |
| G2-9 | 角色≥2 时时间段分离检查 3 项 | ⛔ |
| G2-10 | 先造空镜检查 4 项 | ⚠️ |
| G2-11 | 活人感检查≥2 项 | ⛔ |
| G2-12 | 克制场景+情绪≥5→10 项强制检测 | ⛔ |
| G2-13 | 情绪跳跃≥4→过渡链≥3 步 | ⚠️ |
| G2-14 | 结果词黑名单扫描通过 | ⛔ |
| G2-15 | **★ `_data_contract_version` 存在且版本可解析**：新项目必须 "0.3"，旧项目 "0.2" fallback | ⛔新/⚠️旧 |
| G2-16 | **★（已合并至 G2-15）** | — |
| G2-17 | **★ `asset_prompt_layers` 完整**：7 层顺序完整 | ⛔ |
| G2-18 | **★ `empty_scene_plates[]` 空镜无人物** | ⛔ |
| G2-19 | **★ 所有 products[] 有 object lock** | ⛔ |
| G2-20 | **★ 高风险硬质 props[] 有 object lock** | ⛔ |
| G2-21 | **★ `object_lock_blocks[].shots_used` 非空** | ⛔ |
| G2-22 | **★ `object_lock_blocks[].negative_prompt` 含基础防变形词** | ⛔ |
| G2-23 | **★ `action_pose_reference_prompts[]` 继承 prop_contact_points** | ⚠️ |
| G2-24 | **★ Layer 6/7 仅为 stub**，不生成 Phase 3 最终产物 | ⛔ |

## G3 — Phase 3 出口门禁（13 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G3-0 | 已读取全息总表，字段均从总表派生 | ⛔ |
| G3-1 | 每镜有参考帧文件路径 | ⛔ |
| G3-2 | 格式样本已确认 | ⚠️ |
| G3-3 | BACKGROUND VIEW 已标注 | ⚠️ |
| G3-4 | **★ `p3_shot_spatial_references.json` 已生成，每镜有空间参考** | ⛔ |
| G3-5 | **★ 空间参考含 foreground/midground/background/char_pos/prop_pos/barriers** | ⛔ |
| G3-6 | **★ Object Lock 继承：asset_locks[] + deformation_guards[]** | ⛔ |
| G3-7 | **★ `p3_arrow_storyboards.json` 已生成，每镜有 storyboard** | ⛔ |
| G3-8 | **★ panel_count 3-5** | ⛔ |
| G3-9 | **★ no_text_caption_policy = true** | ⛔ |
| G3-10 | **★ arrow_policy keep_arrows = true** | ⛔ |
| G3-11 | **★ 跨 panel 一致性：scene/character/prop/object_lock_ids 一致** | ⛔ |
| G3-12 | **★ v0.2 旧项目 fallback 不阻断** | ⚠️ |
| G3-13 | **★ Arrow Storyboard Layout Direction 明确性**：layout_direction 存在；9:16 为 top_to_bottom；panel_order_rule 明确 Panel 1 顶部 Panel N 底部；prompt 不得只写"竖排"而无方向 | ⛔ **新项目** / ⚠️ **旧项目** |

## G4 — Phase 4 出口门禁（19 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G4-0 | 已读取全息总表，字段均派生 | ⛔ |
| G4-1 | 1 提示=1 镜头+1 动作+1 运镜 | ⛔ |
| G4-2 | 不保护项已标注 | ⛔ |
| G4-3 | 无跨功能区摇镜 | ⛔ |
| G4-4 | A 类 Camera 语义自洽 | ⚠️ |
| G4-5 | D 类行为动机链 3 子项已填 | ⛔ |
| G4-6 | C 类克制场景已加生命反应 | ⛔ |
| G4-7 | POV 镜头走 E 类 | ⛔ |
| G4-8 | 动作安全黑名单扫描通过 | ⛔ |
| G4-9 | 段长满足 Duration Buffer 约束（detailed:5-15s, rapid:8-15s） | ⛔ |
| G4-10 | 角色≥2 时 D 类 LIGHTING 独立标注 | ⚠️ |
| G4-11 | **★ style_lock_block 已注入 STYLE 段** | ⛔ |
| G4-12 | **★ forbidden_styles 已注入 NEGATIVE 段** | ⛔ |
| G4-13 | **★ Spatial Reference 已注入** | ⛔ |
| G4-14 | **★ object_locks_applied[] 与 asset_locks[] 一致** | ⛔ |
| G4-15 | **★ Object Lock NEGATIVE 已注入** | ⛔ |
| G4-16 | **★ Duration Buffer 已应用（detailed≥5s/rapid≥8s/max≤15s）** | ⛔ |
| G4-17 | **★ prompt_injection_audit 新项目全 PASS / 旧项目允许 WARN** | ⛔新/⚠️旧 |
| G4-18 | **★ A-F 模板支持五大注入块**：F.Card 对 SPATIAL_REF/DURATION_BUF 可显式豁免 | ⛔ |

## G5 — Phase 5 出口门禁（9 项）

| Gate | Check | Level |
|:----:|-------|:----:|
| G5-1 | scene-logic-judge ≥115 PASS / 80-114 WARN / <80 BLOCK | ⛔ |
| G5-2 | prompt-quality-checklist 原 13 项基础检查全部通过（基础分单独统计） | ⛔ |
| G5-3 | **★ STYLE_ADHERENCE**：scene-style-judge ≥90 PASS / <75 BLOCK；旧项目缺 Style Bible 降 WARN | ⛔ |
| G5-4 | **★ ASSET_DEFORMATION_GUARD**：扩展项⑭通过；旧项目缺 object_lock_blocks 降 WARN | ⛔ |
| G5-5 | **★ EMPTY_SCENE_PLATE_COMPLIANCE**：扩展项⑮通过；旧项目缺降 WARN | ⛔ |
| G5-6 | **★ SPATIAL_REFERENCE_COMPLETENESS**：每镜空间参考完整；旧项目缺降 WARN | ⛔ |
| G5-7 | **★ ARROW_STORYBOARD_COMPLIANCE**：每镜 3-5 panel，无底部文字；旧项目缺降 WARN | ⛔ |
| G5-8 | **★ DURATION_BUFFER_COMPLIANCE**：detailed≥5s / rapid≥8s / max≤15s；旧项目降 WARN | ⛔ |
| G5-9 | **★ PROMPT_INJECTION_AUDIT_COMPLIANCE**：新项目 audti 五项全 PASS；旧项目允许 WARN | ⛔新/⚠️旧 |

---

## 统计

| Phase | 门禁数 | ⛔ 阻断 | ⚠️ 警告 | 新项目行为 | 旧项目行为 |
|:-----:|:------:|:------:|:--------:|:----------:|:----------:|
| G0 | 7 | 5 | 2 | 全部检查 | 同上 |
| G0.5 | 8 | 7 | 1 | 全部检查 | 跳过 |
| G1 | 12 | 10 | 2 | 全部检查 | 同上 |
| G2 | 24 | 20 | 4 | 全部检查，v0.3 强制 | v0.2 fallback 兼容 |
| G3 | 13 | 11 | 2 | 新文件强制 | v0.2 fallback |
| G4 | 19 | 17 | 2 | 注入块强制 | 跳过新注入 |
| G5 | 9 | 9 | 0 | 三层验证+整合 | 新项降 WARN |
| **合计** | **92** | **79** | **13** | — | — |
