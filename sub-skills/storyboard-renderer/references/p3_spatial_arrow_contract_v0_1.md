# Phase 3 — Spatial Reference + Arrow Storyboard 数据契约 v0.1

> **适用版本**：storyboard-renderer v2.0¹ · video-ad-pipeline v4.3¹
> **输入契约**：p2_assets.json _data_contract_version ≥ "0.3"
> **文件**：`p3_shot_spatial_references.json` / `p3_arrow_storyboards.json`
> **`_schema_revision`**: `"0.1.1"` · **hotfix**: `"v4.3.1_layout_direction"`
>
> ¹ v4.3.1 hotfix 后新项目必须输出 layout_direction 字段；旧项目缺字段 WARN 不阻断。

---

## 1. p3_shot_spatial_references.json

### 文件根级

```json
{
  "_pipeline_version": "v4.3",
  "_schema": "p3_shot_spatial_references",
  "_source": "storyboard-renderer_v2_spatial_generator",
  "_input_contract": "p2_assets_v0.3",
  "style_bible_ref": "p0_style_bible.json",
  "shot_spatial_references": []
}
```

### 每镜必填字段

| 字段路径 | 类型 | 必填 | 说明 |
|----------|------|:----:|------|
| `shot_id` | string | ✅ | 镜号 |
| `timecode` | string | ✅ | 时间码 `[MM:SS-MM:SS]` |
| `scene_id` | string | ✅ | 场景 ID |
| `camera.shot_size` | string | ✅ | 景别（远景/全景/中景/近景/特写） |
| `camera.angle` | string | ✅ | 视角（eye-level/low-angle/high-angle 等） |
| `camera.lens` | string | ✅ | 镜头描述（广角/标准/长焦） |
| `camera.camera_position` | string | ✅ | 机位空间描述 |
| `camera.camera_motion` | string | ✅ | 运镜描述 |
| `spatial_layout.foreground` | string[] | ✅ | 前景列表 |
| `spatial_layout.midground` | string[] | ✅ | 中景列表 |
| `spatial_layout.background` | string[] | ✅ | 背景列表 |
| `spatial_layout.barriers_or_occluders` | array | ✅ | 隔断/遮挡列表 |
| `spatial_layout.character_positions` | object | ✅ | 角色位置映射 |
| `spatial_layout.prop_positions` | object | ✅ | 道具位置映射 |
| `spatial_layout.left_right_relation` | string | ✅ | 左右关系描述 |
| `spatial_layout.depth_layers` | int | ✅ | Z 轴层数（≥2） |
| `asset_locks` | string[] | ✅ | 继承的 object lock IDs |
| `object_lock_inheritance.lock_ids` | string[] | ✅ | 同上 |
| `object_lock_inheritance.locked_assets` | string[] | ✅ | 锁定资产名称 |
| `object_lock_inheritance.risk_level_summary` | string | ✅ | "high"/"medium"/"low" |
| `deformation_guards` | string[] | ✅ | 防变形规则 |
| `negative_prompt` | string | ✅ | 防变形 + 空间破坏禁止词 |

---

## 2. p3_arrow_storyboards.json

### 文件根级

```json
{
  "_pipeline_version": "v4.3",
  "_schema": "p3_arrow_storyboards",
  "_source": "storyboard-renderer_v2_arrow_storyboard_generator",
  "_input_contract": "p2_assets_v0.3",
  "style_bible_ref": "p0_style_bible.json",
  "arrow_storyboards": []
}
```

### 每镜必填字段（v0.1.1 新增合并段追踪）

| 字段路径 | 类型 | 必填 | 说明 |
|----------|------|:----:|------|
| `shot_id` | string | ✅ | 镜号 |
| `timecode` | string | ✅ | 时间码 |
| `panel_count` | int | ✅ | 3-5 |
| `layout_direction` | string | ✅¹ | 9:16 为 `top_to_bottom`；16:9 为 `left_to_right` |
| `layout_direction_zh` | string | ✅¹ | 9:16 为 `从上往下排` |
| `layout_direction_en` | string | ✅¹ | 9:16 为 `top-to-bottom vertical stack, single column` |
| `panel_order_rule` | string | ✅¹ | `Panel 1 is the top panel; Panel N is the bottom panel; read panels from top to bottom.` |
| `panel_order_rule_zh` | string | ✅¹ | `Panel 1 位于顶部，Panel N 位于底部，阅读顺序从上往下。` |
| `segment_id` | string | ✅ | 所属生成段 ID（多镜合并时共享同值） |
| `merged_segment_id` | string | 条件 | 仅 `is_part_of_merged_segment=true` 时必填 |
| `is_part_of_merged_segment` | bool | ✅ | 是否属于合并段 |
| `no_text_caption_policy` | bool | ✅ | true |
| `arrow_policy.keep_arrows` | bool | ✅ | true |
| `object_lock_ids` | string[] | ✅ | 跨 panel 一致的 lock 列表 |
| `panels[].panel_index` | int | ✅ | 从 1 开始 |
| `panels[].stage` | string | ✅ | OPEN/BUILD/PEAK/TURN/CLOSE |
| `panels[].visual` | string | ✅ | 画面描述 |
| `panels[].motion_arrow` | string | ✅ | 箭头轨迹描述 |
| `panels[].object_state` | object | ✅ | 每条 object lock 的状态 |
| `panels[].character_state` | object | ✅ | 角色状态 |
| `prompt_en` | string | ✅ | 英文故事板提示词 |
| `negative_prompt` | string | ✅ | 禁止底部文字 + UI 标注 + 防变形 |

> ¹ layout_direction 系列字段：新 v4.3.1+ 项目 ✅ 必填；旧 v4.3 项目缺字段时 ⚠️ WARN 不阻断。9:16 必须为 `top_to_bottom`。

### 文件根级新增字段

```json
{
  "segment_storyboard_index": [
    {
      "segment_id": "seg_03",
      "shot_ids": ["S04", "S05"],
      "arrow_storyboard_refs": ["p3_arrow_storyboards.json#S04", "p3_arrow_storyboards.json#S05"]
    }
  ]
}
```

### panel_count 与 stage 映射

| panel_count | stages |
|:-----------:|--------|
| 3 | OPEN / PEAK / CLOSE |
| 4 | OPEN / BUILD / PEAK / CLOSE |
| 5 | OPEN / BUILD / PEAK / TURN / CLOSE |

### 6→5 降级规则

6 panel 的 RISE 合并到 BUILD，FALL 合并到 CLOSE，输出 `WARN_PANEL_COUNT_REDUCED_6_TO_5`。

---

## 3. Object Lock 继承矩阵

| 来源字段 | 目标字段 Route A | 目标字段 Route B |
|----------|------------------|------------------|
| `object_lock_blocks[].lock_id` | `asset_locks[]` + `object_lock_inheritance.lock_ids[]` | `object_lock_ids[]` |
| `object_lock_blocks[].asset_id/asset_name` | `object_lock_inheritance.locked_assets[]` | 参照 `object_state` 的 key |
| `object_lock_blocks[].risk_level` | `object_lock_inheritance.risk_level_summary` | — |
| `object_lock_blocks[].fixed_geometry` | `deformation_guards[]` | `panels[].object_state.OBJECT_LOCK_{id}.geometry` |
| `object_lock_blocks[].forbidden_deformation` | `deformation_guards[]` + `negative_prompt` | `negative_prompt` + `panels[].object_state.OBJECT_LOCK_{id}.forbidden` |
| `object_lock_blocks[].negative_prompt` | `negative_prompt` 追加 | `negative_prompt` 追加 |
| `object_lock_blocks[].persistence_rule` | `continuity_guards[]` | `panels[].object_state.OBJECT_LOCK_{id}` 跨 panel 一致 |

---

## 4. 兼容性矩阵

| 读取方 | 版本检测 | 行为 |
|--------|---------|------|
| Phase 3 自身（v2.0 vs Legacy） | `_data_contract_version < "0.3"` | Legacy Fallback → p3_storyboard.json |
| Phase 3 自身（v2.0 vs New） | `_data_contract_version = "0.3"` | Route A + Route B + 兼容汇总 |
| Phase 3 自身（v4.3.1 vs v4.3 旧项目） | 检测 layout_direction 存在性 | 缺字段时 ⚠️ WARN，建议重新生成 Phase 3；不阻断 |
| Phase 3 自身（v4.3.1 vs 新项目） | 检测 layout_direction 存在性 | 缺字段时 ⛔ G3-13 BLOCK |
| Phase 4（Patch D） | 检测 `p3_shot_spatial_references.json` | 可选读取 spatial reference |
| Phase 5（Patch E） | 检测 `p3_arrow_storyboards.json` | 可选读取 storyboard 合规检查 |
| 旧项目 | 文件不存在 | ⚠️ WARN 但不阻断 |
