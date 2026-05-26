# Phase 4 — Prompt Injection 数据契约 v0.1

> **适用版本**：seedance-director v6.0 · segment-storyboard v2.0 · video-ad-pipeline v4.3
> **输入契约**：p2_assets.json _data_contract_version ≥ "0.3"
> **输出文件**：`p4_prompts.json`
>
> **F.Card 豁免规则**：F.Card 静态卡片模板支持五大注入体系，但对 SPATIAL_REFERENCE_BLOCK 和 DURATION_BUFFER_BLOCK 可显式豁免：
> - 若是纯静态 title card / logo card / end card，可标记 `[exempt]`。
> - 若卡片中有产品运动、镜头推拉或动态背景，则不得豁免，仍需 duration_policy 和 spatial_reference。

---

## 1. p4_prompts.json 扩展结构

### 保留旧字段

```json
{
  "segment": "",
  "type": "",
  "positive_en": "",
  "positive_zh": "",
  "negative_en": "",
  "negative_zh": ""
}
```

### 新增字段（v0.1）

```json
{
  "style_injection": {
    "style_bible_ref": "p0_style_bible.json",
    "main_style": "",
    "render_medium": "",
    "shape_language": "",
    "style_lock_block_applied": true,
    "forbidden_styles": []
  },
  "spatial_reference_applied": {
    "source_file": "p3_shot_spatial_references.json",
    "shot_id": "",
    "camera": {},
    "spatial_layout_summary": "",
    "asset_locks": [],
    "deformation_guards": []
  },
  "object_locks_applied": [],
  "object_lock_block_mode": "full_or_compact",
  "duration_policy": {
    "narrative_duration_sec": 0,
    "generation_duration_sec": 0,
    "editorial_handle_sec": 0,
    "duration_policy_reason": ""
  },
  "prompt_injection_audit": {
    "style_lock_block": "PASS_or_WARN_or_FAIL",
    "spatial_reference": "PASS_or_WARN_or_FAIL",
    "object_lock_block": "PASS_or_WARN_or_FAIL",
    "duration_buffer": "PASS_or_WARN_or_FAIL",
    "negative_protection": "PASS_or_WARN_or_FAIL"
  },
  "source_refs": {
    "p0_style_bible": "p0_style_bible.json",
    "p1_script": "p1_script.json",
    "p2_assets": "p2_assets.json",
    "p3_shot_spatial_references": "p3_shot_spatial_references.json",
    "p3_arrow_storyboards": "p3_arrow_storyboards.json"
  }
}
```

---

## 2. 五大注入块

| 块 | 来源 | 注入位置 | 状态字段 |
|:---:|------|---------|---------|
| STYLE_LOCK_BLOCK | p0_style_bible.json → style_lock_block | STYLE 段开头 | prompt_injection_audit.style_lock_block |
| SPATIAL_REFERENCE_BLOCK | p3_shot_spatial_references.json → camera + spatial_layout | ENVIRONMENT / SPATIAL 段 | prompt_injection_audit.spatial_reference |
| OBJECT_LOCK_BLOCK | object_lock_blocks[] → negative_prompt + deformation_guards | 正向提示词末尾 | prompt_injection_audit.object_lock_block |
| DURATION_BUFFER_BLOCK | p1_script.json → duration_policy | CAMERA 段 | prompt_injection_audit.duration_buffer |
| NEGATIVE_PROTECTION_BLOCK | style_bible + object_lock + spatial_ref negative | NEGATIVE 段末尾 | prompt_injection_audit.negative_protection |

---

## 3. 兼容性矩阵

| 场景 | 行为 | 级别 |
|------|------|:----:|
| v0.3 新项目 | 强制注入 5 个块 + prompt_injection_audit 全 PASS | ⛔ |
| v0.2 旧项目缺 Style Bible | fallback config.style, ⚠️ WARN, audit=WARN | ⚠️ |
| v0.2 旧项目缺 spatial reference | fallback p3_storyboard.json, ⚠️ WARN, audit=WARN | ⚠️ |
| v0.2 旧项目缺 object_lock_blocks | 跳过防变形注入, ⚠️ WARN, audit=WARN | ⚠️ |
| 旧项目缺 duration_policy | 使用旧段长（narrative_duration）, ⚠️ WARN | ⚠️ |
