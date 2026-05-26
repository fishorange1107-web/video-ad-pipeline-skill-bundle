# p2_assets.json 数据契约 v0.3 文档

> **版本**：`_data_contract_version: "0.3"`
> **Pipeline**：video-ad-pipeline v4.3
> **生成技能**：scene-asset-judge v4.0
> **变更**：在 v0.2 基础上新增 9 个根级字段

---

## 1. 兼容性声明

v0.3 **完全向后兼容** v0.2。所有 v0.2 字段保留不动，新增字段为附加数据。

| v0.2 字段 | v0.3 状态 | 说明 |
|-----------|:--------:|------|
| `characters[]` | ✅ 保留 | 不变 |
| `scenes[]` | ✅ 保留 | 不变 |
| `products[]` | ✅ 保留 | 不变 |
| `props[]` | ✅ 保留 | 不变 |
| `shot_plan[]` | ✅ 保留 | 不变 |
| `action_poses[]` | ✅ 保留 | 不变 |
| `shot_angles[]` | ✅ 保留 | 不变 |
| `image_map[]` | ✅ 保留 | 不变 |
| `consistency_precheck{}` | ✅ 保留 | 不变 |
| `lighting_specs[]` | ✅ 保留 | 不变 |
| `_data_contract_version` | ✅ 升级 | `"0.2"` → `"0.3"` |

---

## 2. v0.3 新增字段

```json
{
  "_data_contract_version": "0.3",

  "style_reference_prompts": [],        // Layer 1
  "empty_scene_plates": [],             // Layer 2
  "character_sheet_prompts": [],        // Layer 3
  "product_prop_sheet_prompts": [],     // Layer 4
  "action_pose_reference_prompts": [],  // Layer 5
  "shot_spatial_reference_stubs": [],   // Layer 6 (stub)
  "arrow_storyboard_reference_stubs": [], // Layer 7 (stub)

  "object_lock_blocks": [],

  "asset_prompt_layers": {}
}
```

---

## 3. 字段详细定义

### 3.1 style_reference_prompts[]

Layer 1：风格基准图提示词。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | 固定值 `"STYLE_REFERENCE"` |
| `layer_order` | int | ✅ | 1 |
| `style_bible_ref` | string | ✅ | 引用 `p0_style_bible.json` |
| `prompt_en` | string | ✅ | 英文生图提示词 |
| `prompt_zh` | string | ✅ | 中文生图提示词 |
| `style_lock_block` | string | ✅ | 从 `p0_style_bible.json` 继承 |
| `forbidden_styles` | string[] | ✅ | 从 `p0_style_bible.json` 继承 |

### 3.2 empty_scene_plates[]

Layer 2：场景空镜图提示词（禁止人物）。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"EMPTY_SCENE_PLATE"` |
| `layer_order` | int | ✅ | 2 |
| `scene_id` | string | ✅ | 关联场景 ID |
| `scene_seed` | string | ✅ | 场景种子词 |
| `prompt_en` | string | ✅ | 英文提示词 |
| `prompt_zh` | string | ✅ | 中文提示词 |
| `allowed_elements.environment_fixtures` | string[] | ✅ | 永久环境物件列表 |
| `allowed_elements.architecture` | string[] | ✅ | 建筑结构 |
| `allowed_elements.permanent_furniture` | string[] | ✅ | 固定家具 |
| `allowed_elements.lighting_sources` | string[] | ✅ | 光源 |
| `forbidden_elements` | string[] | ✅ | 必须包含 `characters/people/humans/animals/hands/faces/temporary_action_props/active_motion/performance/posing` |
| `empty_plate_policy` | string | ✅ | 约束文本 |

### 3.3 character_sheet_prompts[]

Layer 3：角色设定图提示词。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"CHARACTER_SHEET"` |
| `layer_order` | int | ✅ | 3 |
| `character_id` | string | ✅ | 关联角色 ID |
| `character_name` | string | ✅ | 角色名称 |
| `prompt_en` | string | ✅ | 英文提示词 |
| `prompt_zh` | string | ✅ | 中文提示词 |
| `background_policy` | string | ✅ | `"plain_or_simple_background_only"` |
| `required_views` | string[] | ✅ | `["front", "side", "back", "face_closeup", "hand_or_paw_detail"]` |
| `identity_anchors` | array | ✅ | 从 `characters[].visual_anchors` 继承 |
| `drift_warning` | array | ✅ | 从 `characters[].drift_warning` 继承 |
| `forbidden_elements` | string[] | ✅ | 防止污染场景 |

### 3.4 product_prop_sheet_prompts[]

Layer 4：产品/道具设定图提示词。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"PRODUCT_PROP_SHEET"` |
| `layer_order` | int | ✅ | 4 |
| `asset_id` | string | ✅ | 关联资产 ID |
| `asset_type` | string | ✅ | `"product"` 或 `"prop"` |
| `asset_name` | string | ✅ | 资产名称 |
| `prompt_en` | string | ✅ | 英文提示词 |
| `prompt_zh` | string | ✅ | 中文提示词 |
| `orthographic_prompt` | string | ✅ | 正交参考图提示词 |
| `required_views` | string[] | ✅ | `["front", "side", "top", "scale_reference"]` |
| `material_description` | string | ✅ | 材质描述 |
| `geometry_description` | string | ✅ | 几何描述 |
| `label_text_policy.exact_label_required` | bool | ✅ | 是否要求精确标签文字 |
| `label_text_policy.label_readability_priority` | string | ✅ | `"shape_and_color_first"` |
| `label_text_policy.fallback_visual_label` | string | 推荐 | 文字不可读时的视觉标签描述 |
| `background_policy` | string | ✅ | `"plain_neutral_background"` |

### 3.5 action_pose_reference_prompts[]

Layer 5：动作参考图提示词。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"ACTION_POSE_REFERENCE"` |
| `layer_order` | int | ✅ | 5 |
| `action_pose_id` | string | ✅ | 关联 action_pose ID |
| `character_id` | string | ✅ | 关联角色 ID |
| `shot_ids` | string[] | ✅ | 适用镜号 |
| `action_name` | string | ✅ | 动作名称 |
| `prompt_en` | string | ✅ | 英文提示词 |
| `prompt_zh` | string | ✅ | 中文提示词 |
| `action_complexity` | string | ✅ | 从 `action_poses[].action_complexity` 继承 |
| `body_mechanics` | string | ✅ | 身体力学描述 |
| `prop_contact_points` | array | ✅ | 从 `action_poses[].prop_contact_points` 继承 |
| `timing_note` | string | 推荐 | 节奏说明 |
| `background_policy` | string | ✅ | `"plain_or_minimal_reference_background"` |
| `forbidden_elements` | string[] | ✅ | 防止复杂背景 |

### 3.6 shot_spatial_reference_stubs[]

Layer 6：单镜空间参考 stub（供 Patch C 消费）。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"SHOT_SPATIAL_REFERENCE_STUB"` |
| `layer_order` | int | ✅ | 6 |
| `shot_id` | string | ✅ | 关联镜号 |
| `prompt_stub_en` | string | ✅ | 英文提示词 stub |
| `prompt_stub_zh` | string | ✅ | 中文提示词 stub |
| `required_spatial_fields` | string[] | ✅ | 11 个必填空间字段列表 |
| `asset_locks_required` | string[] | ✅ | 需要的 object lock ID |
| `deformation_guards_required` | string[] | ✅ | 需要的防变形规则 |

> **重要**：Patch B 仅生成 stub。Patch C 将扩展为完整的 `p3_shot_spatial_references.json`。

### 3.7 arrow_storyboard_reference_stubs[]

Layer 7：箭头故事板参考 stub（供 Patch C 消费）。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `layer` | string | ✅ | `"ARROW_STORYBOARD_REFERENCE_STUB"` |
| `layer_order` | int | ✅ | 7 |
| `shot_id` | string | ✅ | 关联镜号 |
| `prompt_stub_en` | string | ✅ | 英文提示词 stub |
| `prompt_stub_zh` | string | ✅ | 中文提示词 stub |
| `panel_count_policy` | string | ✅ | `"3_to_5_only"` |
| `no_text_caption_policy` | bool | ✅ | `true` |
| `arrow_policy` | object | ✅ | 箭头规范 |
| `consistency_required` | string[] | ✅ | 跨 panel 一致性要求 |

> **重要**：Patch B 仅生成 stub。Patch C 将扩展为完整的 `p3_arrow_storyboards.json`。

### 3.8 object_lock_blocks[]

物体防变形锁定块。字段定义见 `scene-asset-judge/SKILL.md` 的 Step 11。

v0.3 中 `object_lock_blocks[]` 的必填字段：

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `lock_id` | string | ✅ | 格式 `OBJECT_LOCK_{type}_{id}` |
| `asset_id` | string | ✅ | 关联资产 ID |
| `asset_type` | string | ✅ | `"product"` 或 `"prop"` |
| `asset_name` | string | ✅ | 资产名称 |
| `risk_level` | string | ✅ | `"high"` / `"medium"` / `"low"` |
| `fixed_geometry` | string | ✅ | 几何描述 |
| `fixed_material` | string | ✅ | 材质描述 |
| `fixed_scale` | string | ✅ | 比例锚定 |
| `color_hex` | string[] | ✅ | 颜色列表 |
| `label_text_policy` | object | ✅ | 标签文字策略 |
| `contact_points` | string[] | 推荐 | 接触点 |
| `allowed_motion` | string[] | ✅ | 允许的运动 |
| `forbidden_deformation` | string[] | ✅ | 禁止的变形 |
| `persistence_rule` | string | ✅ | 持久化规则 |
| `negative_prompt` | string | ✅ | 防变形 negative |
| `shots_used` | string[] | ✅ | 引用镜号 |
| `source_fields` | object | ✅ | 来源追溯 |
| `confidence` | string | ✅ | `"high"` / `"medium"` / `"low"` |

### 3.9 asset_prompt_layers{}

7 层资产提示图层索引。字段定义见 `scene-asset-judge/SKILL.md` 的 Step 10.1。

---

## 4. 读取兼容说明

| 读取方 | 版本检测 | 行为 |
|--------|---------|------|
| Phase 3 (storyboard-renderer) | 检测 `_data_contract_version` | `"0.3"` → 可选读取 layers/object_lock；`"0.2"` → Fallback 旧行为 |
| Phase 4 (seedance-director) | 检测 `_data_contract_version` | `"0.3"` → 可选读取 object_lock；`"0.2"` → 跳过 |
| Phase 5 (quality check) | 检测 `_data_contract_version` | `"0.3"` → 可选启用新检查项；`"0.2"` → 旧检查项 |
