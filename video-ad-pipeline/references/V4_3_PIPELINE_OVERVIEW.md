# v4.3 Pipeline Overview — 全链路结构总览

> **版本**：v4.3.1（v4.3 + hotfix） | 基于 video-ad-pipeline v4.2.5 → v4.3 的 6 轮增量改造
> **总门禁**：93 项（G0:7 + G0.5:8 + G1:12 + G2:24 + **G3:14** + G4:19 + G5:9）| ⛔ 阻断: 80 | ⚠️ 警告: 13
> > G3-13 对新项目按 ⛔ 统计；旧 v4.3 项目缺字段时降级为 ⚠️ WARN。
> **v4.3.1 hotfix**：Arrow Storyboard Layout Direction 明确化。新增 G3-13。9:16 项目默认 top_to_bottom。

---

## 1. 全链路架构

```
Phase 0 ─── 创意 + 策略 + 前置确认（画幅/产品/时长/风格参考/视觉模式）
  │ 输出: p0_strategy.json
  ▼
Phase 0.5 ★ 新增 — Style Bible 生成
  │ 输出: p0_style_bible.json (main_style/render_medium/shape_language/lighting_rules/color_palette/style_lock_block/forbidden_styles)
  │ 门禁: G0.5-1~8
  ▼
Phase 1 ─── 脚本 + 13+2 字段分镜表 + 镜头语言规划
  │ [ai-video-script] → [script-to-storyboard v2.5]
  │ ★ Style Bible 引用 + Duration Buffer (generation_duration ≥narrative+1~2s)
  │ ★ Field 14: storyboard_strategy / Field 15: continuation_strategy + critical_prop_candidates
  │ 输出: p1_script.md + p1_script.json
  │ 门禁: G1-1~12
  ▼
Phase 2 ★ v4.3 升级 — 资产拆解 + 7 层 Asset Prompt Layers + Object Lock Blocks
  │ [scene-asset-judge v4.0] 9步流水线
  │ ★ Step 10: Asset Prompt Layers (STYLE→EMPTY→CHAR→PRODUCT→ACTION→SPATIAL_STUB→ARROW_STUB)
  │ ★ Step 11: Object Lock Blocks (products 全覆盖 + 高风险 props)
  │ ★ 空镜规则: empty_scene_plates 禁止人物/手/脸/临时道具
  │ 输出: p2_assets.json (_data_contract_version: "0.3") + p2_asset_prompts.md
  │ 门禁: G2-1~24
  ▼
Phase 3 ★ v4.3 升级 — 双子路由 (Spatial Reference + Arrow Storyboard)
  │ [storyboard-renderer v2.0]
  │ ├─ Route A: Shot Spatial Reference Generator → p3_shot_spatial_references.json
  │ ├─ Route B: Arrow Storyboard Generator → p3_arrow_storyboards.json
  │ └─ Legacy: p3_storyboard.json (兼容汇总) + p3_storyboard_full.md
  │ ★ Object Lock 继承 (asset_locks/deformation_guards/object_lock_state)
  │ ★ no_text_caption_policy / arrow_policy / panel_count 3-5
  │ 输出: 2 新文件 + p3_storyboard.json(汇总) + p3_storyboard_full.md
  │ 门禁: G3-0~12
  ▼
Phase 4 ★ v4.3 升级 — 5 大注入块 (Style/Spatial/Object Lock/Duration/Negative)
  │ [segment-storyboard v2.0] 桥接层 → [seedance-director v6.0]
  │ ★ STYLE_LOCK_BLOCK / SPATIAL_REFERENCE_BLOCK / OBJECT_LOCK_BLOCK
  │ ★ DURATION_BUFFER_BLOCK / NEGATIVE_PROTECTION_BLOCK
  │ ★ generation_duration_sec 替代旧段长 (detailed≥5s/rapid≥8s/max≤15s)
  │ ★ prompt_injection_audit (style/spatial/object_lock/duration/negative)
  │ ★ F.Card 对 SPATIAL_REF/DURATION_BUF 可显式豁免
  │ 输出: p4_prompts.json (扩展含 style_injection/spatial_reference/object_locks/duration/audit/source_refs)
  │ 门禁: G4-0~18
  ▼
Phase 5 ★ v4.3 升级 — 三层验证体系
  │ 5.1 [scene-logic-judge] 9 维画面逻辑 (保留)
  │ 5.2 [prompt-quality-checklist v1.5] 13 基础 + ⑭⑮ 扩展 (分开计分)
  │ 5.3 [scene-style-judge v1.0] STYLE_ADHERENCE 8 项
  │ ★ 整合检查: SPATIAL_REF / ARROW / DURATION / AUDIT
  │ 输出: p5_quality_report.md (10 章节扩展结构)
  │ 门禁: G5-1~9
  ▼
Phase 6 ─── 复盘优化 (保留不变)
  │ [pipeline-retrospective]
  │ 输出: p6_retrospective.md
```

---

## 2. 关键文件流转

```
p0_strategy.json ────────────────────────→ p0_style_bible.json
                                                │
p0_style_bible.json ───→ p1_script.json ────────┤
                        [style_bible_ref]        │
                                                ▼
p1_script.json ─────────→ p2_assets.json v0.3 ──┤
                        [critical_prop_candidates│
                         + duration_buffer]      │
                                                ▼
                         p2_assets.json ───────→ p3_shot_spatial_references.json
                         (object_lock_blocks)    → p3_arrow_storyboards.json
                                                │
                         p3_spatial + p3_arrow ─→ segment-storyboard →
                         p0_style_bible ────────┤
                         p1_script (duration) ──┤
                                                ▼
                         enriched segment ─────→ p4_prompts.json (注入)
                                                │
                         p4_prompts.json ───────→ p5_quality_report.md
                         p0_style_bible ────────┤
                         p2 (object_lock) ──────┤
                         p3 (spatial/arrow) ────┤
                                                ▼
                         p5_quality_report.md ─→ p6_retrospective.md
```

---

## 3. v0.2 / v0.3 兼容策略

| 维度 | v0.2 旧项目 | v0.3 新项目 |
|------|:----------:|:----------:|
| p0_style_bible.json | 不存在 → fallback config.style ⚠️ | 强制生成 ✅ |
| p2_assets.json | _data_contract_version: "0.2" ⚠️ | _data_contract_version: "0.3" ✅ |
| object_lock_blocks | 不存在 → 跳过防变形 ⚠️ | 强制生成 ✅ |
| p3_shot_spatial_references | 不存在 → fallback p3_storyboard ⚠️ | 强制生成 ✅ |
| p3_arrow_storyboards | 不存在 → fallback p3_storyboard ⚠️ | 强制生成 ✅ |
| p4_prompts 注入块 | 不强制注入，正负提示词使用旧模板 ⚠️ | 5 大块全部注入 ✅ |
| Phase 5 新检查 | 只 WARN 不阻断 ⚠️ | 全部 PASS 要求 ✅ |
| G2-15 | 允许 "0.2" ⚠️ | 要求 "0.3" ⛔ |
| G5-3~G5-8 | 缺字段降级 WARN ⚠️ | ⛔ 阻断 |
