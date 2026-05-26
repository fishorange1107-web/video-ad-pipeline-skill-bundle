---
name: storyboard-renderer
version: 2.0.0
description: "Phase 3 分镜参考帧渲染引擎 v2.0（v4.3 Pipeline）。双子路由：Route A → Shot Spatial Reference Generator（p3_shot_spatial_references.json）；Route B → Arrow Storyboard Generator（p3_arrow_storyboards.json）；Legacy Fallback → 旧版 p3_storyboard.json。读取 Phase 1/2 产物，继承 object_lock_blocks，校验数据完整性后输出结构化空间参考和箭头故事板。"
---

# Storyboard Renderer（分镜渲染器 v2.0）

## 角色

Phase 3 产出者。从项目根目录读取 Phase 1/2 输出文件，执行以下**三条路由之一**：

```text
storyboard-renderer v2.0
  ├─ Route A: Shot Spatial Reference Generator
  │   输入：p1_script.json + p2_assets.json v0.3 + shot_spatial_reference_stubs[]
  │   输出：p3_shot_spatial_references.json
  │
  ├─ Route B: Arrow Storyboard Generator
  │   输入：p1_script.json + p2_assets.json v0.3 + arrow_storyboard_reference_stubs[] + object_lock_blocks[]
  │   输出：p3_arrow_storyboards.json
  │
  └─ Legacy Fallback
       输入：p2_assets.json v0.2 或缺失 v0.3 字段
       输出：旧版 p3_storyboard.json + p3_storyboard_full.md 行为
```

**路由选择逻辑**（在数据校验后执行）：

```
1. 读取 p2_assets.json → _data_contract_version
2. 若 version < "0.3" 或缺失 → 走 Legacy Fallback（v1.7.1 行为）
3. 若 version = "0.3" → 检查 shot_spatial_reference_stubs[] 和 arrow_storyboard_reference_stubs[] 是否存在
4. 若 stub 存在且非空 → 走 Route A + Route B（并行生成两个新文件）
5. 同时保留 p3_storyboard.json 作为兼容汇总（写入 spatial_references_file + arrow_storyboards_file 字段）
```

> **v2.0 关键变更**：
> - 双子路由架构：单独生成空间参考和箭头故事板
> - 继承 Patch B 的 object_lock_blocks[] 写入 deformation_guards / asset_locks
> - 新增 no_text_caption_policy，禁止底部文字进入图像提示词
> - panel_count 上限从 6 降为 5（v4.3 新项目），旧项目兼容
> - 保留旧 p3_storyboard.json 作为兼容汇总

## 输入

- `project_index.json`（必须存在，且 `phases.p2.status = "completed"`）
- `p2_assets.json` 或 `project_index.json → phases.p2.output_file` 指向的 Phase 2 输出文件
  - v0.2：提供 shot_plan/lighting/角色资产
  - **v0.3（新增读取）**：额外读取 `shot_spatial_reference_stubs[]` / `arrow_storyboard_reference_stubs[]` / `object_lock_blocks[]` / `asset_prompt_layers{}` / `empty_scene_plates[]`
- `p1_script.json` 或 `project_index.json → phases.p1.output_file` 指向的 Phase 1 输出文件（提供第14字段"故事板策略" + 第15字段"续接策略" + `style_bible_ref` + `narrative_duration_sec`/`generation_duration_sec`）
- `config.json → visual_mode`（读取当前视觉模式：`text_only` 或 `visual_reference`）
- `config.json → complexity_mode`（读取复杂度模式：`rapid` / `standard` / `detailed`，默认 `standard`）
- `config.json → storyboard_output_mode`（读取故事板输出模式：`structured_panel` / `prompt_template_only`，默认 `structured_panel`）
- **轻量输入（可选）**：用户可以不提供完整 p2_assets.json，改用简短自然语言描述镜头。详见「轻量输入入口」章节。

## 输出

根据路由选择，输出不同产物：

### Route A 输出：`p3_shot_spatial_references.json`

新项目 (`_data_contract_version = "0.3"`) 通过 Route A 输出单镜空间参考文件。

#### 文件结构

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

#### 每镜结构

```json
{
  "shot_id": "",
  "timecode": "",
  "scene_id": "",
  "style_bible_ref": "p0_style_bible.json",
  "empty_scene_plate_ref": "",
  "shot_angle_ref": "",
  "action_pose_refs": [],
  "camera": {
    "shot_size": "",
    "angle": "",
    "lens": "",
    "camera_position": "",
    "camera_height": "",
    "camera_motion": "",
    "depth_of_field": ""
  },
  "spatial_layout": {
    "foreground": [],
    "midground": [],
    "background": [],
    "barriers_or_occluders": [],
    "character_positions": {},
    "prop_positions": {},
    "left_right_relation": "",
    "depth_layers": 3,
    "entry_exit_paths": []
  },
  "asset_locks": [],
  "object_lock_inheritance": {
    "lock_ids": [],
    "locked_assets": [],
    "risk_level_summary": ""
  },
  "deformation_guards": [],
  "continuity_guards": [],
  "prompt_en": "",
  "prompt_zh": "",
  "negative_prompt": ""
}
```

### Route B 输出：`p3_arrow_storyboards.json`

新项目 (`_data_contract_version = "0.3"`) 通过 Route B 输出箭头故事板。

#### 文件结构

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

#### 每镜结构

```json
{
  "shot_id": "",
  "timecode": "",
  "scene_id": "",
  "spatial_reference_ref": "",
  "panel_count": 4,
  "layout": "",
  "layout_direction": "top_to_bottom",
  "layout_direction_zh": "从上往下排",
  "layout_direction_en": "top-to-bottom vertical stack, single column",
  "panel_order_rule": "Panel 1 is the top panel; Panel N is the bottom panel; read panels from top to bottom.",
  "panel_order_rule_zh": "Panel 1 位于顶部，Panel N 位于底部，阅读顺序从上往下。",
  "no_text_caption_policy": true,
  "arrow_policy": {
    "keep_arrows": true,
    "arrow_style": "clean high-contrast blue arrows with white outline",
    "arrow_meaning": "object or body motion trajectory only",
    "forbidden_arrow_usage": [
      "UI annotation",
      "bottom caption",
      "shot number label",
      "explanatory text",
      "floating text"
    ]
  },
  "object_lock_ids": [],
  "panels": [],
  "prompt_en": "",
  "prompt_zh": "",
  "negative_prompt": ""
}
```

#### 每 panel 结构

```json
{
  "panel_index": 1,
  "stage": "OPEN",
  "visual": "",
  "camera_state": "",
  "character_state": {},
  "object_state": {},
  "motion_arrow": "",
  "object_lock_state": {},
  "continuity_notes": []
}
```

### Legacy Fallback 输出：`p3_storyboard.json` + `p3_storyboard_full.md`

旧项目 (`_data_contract_version < "0.3"` 或缺失) 走 v1.7.1 行为。
保留完整旧逻辑（十段式 Prompt、结构化 Panel 数据等）。

> ⚠️ v0.3 新项目**也会**输出 `p3_storyboard.json` 作为兼容汇总，增加 `spatial_references_file` 和 `arrow_storyboards_file` 两个映射字段。

---

## 数据校验步骤

> **在组装之前，必须执行以下校验。校验不通过不允许输出分镜参考帧 prompt。**

### 数据校验步骤

> **在组装之前，必须执行以下校验。校验不通过不允许输出分镜参考帧 prompt。**

### Level 1 — 阻断校验（任一 FAIL → 中止，报告错误）

| # | 检查项 | FAIL 条件 | 错误信息 |
|---|--------|---------|---------|
| L1-1 | 输入文件存在 | `project_index.json` 不存在 | `⛔ 项目索引未找到，请先初始化 video-ad-pipeline 项目` |
| L1-2 | Phase 2 状态 | `phases.p2.status` ≠ `completed` | `⛔ Phase 2 未完成，无法渲染分镜参考帧` |
| L1-3 | Phase 1 输出文件存在 | `p1_script.json` 文件不存在 | `⛔ Phase 1 输出文件未找到，请先运行 Phase 1（script-to-storyboard）` |
| L1-4 | Phase 2 输出文件存在 | `p2_assets.json` 文件不存在 | `⛔ Phase 2 输出文件未找到，请重新运行 Phase 2` |
| L1-5 | shot_plan 非空 | `p2_assets.json` 不包含 `shot_plan[]` 或为空数组 | `⛔ shot_plan 数据缺失或为空` |
| L1-6 | 版本兼容 | `p2_assets.json._pipeline_version` 主版本号与当前不兼容 | `⛔ Phase 2 产物版本不兼容` |
| L1-7 | 第14字段格式识别 | `p1_script.json` 中任意镜头的 `field_14` 既不含 `schema_version` 也不含旧 9 key | `⛔ 镜头 {shot_id} 第14字段格式不可识别` |
| L1-7a | v2 key 完整性（仅 schema_version="panel_density_v2" 时触发） | 任意镜头 `field_14.schema_version == "panel_density_v2"` 但缺少 7 个 key 中任一 | `⛔ 镜头 {shot_id} field_14 v2 key 不完整` |
| L1-7b | v2 panel_count 合法性（v2.0 更新） | `field_14.schema_version == "panel_density_v2"` 且 `panel_count > 5`（**v4.3 新项目上限 5**）或 `< 3` | `⛔ 镜头 {shot_id} panel_count={pc} 超出 3-5 范围（v4.3 新项目上限 5），已自动降级并输出 WARN` |
| L1-9 | **Object Lock 完整性（v2.0 新增，仅 v0.3 项目）** | 某 product 出现在 shot 中但没有匹配的 object_lock_blocks[] | `⛔ 镜头 {shot_id} 缺少 product 的 object lock: {asset_name}` |

### Level 2 — 警告校验（任一 FAIL → 输出警告，继续组装但标注风险）

| # | 检查项 | FAIL 条件 | 警告信息 |
|---|--------|---------|---------|
| L2-1 | lighting_specs 存在 | `p2_assets.json` 不含 `lighting_specs[]` 或长度 ≠ shot_plan 长度 | `⚠️ lighting_specs 与 shot_plan 长度不匹配` |
| L2-2 | identity_anchors 存在 | `p2_assets.json` 不含 `identity_anchors` 或为空 | `⚠️ identity_anchors 缺失` |
| L2-3 | spatial_layouts 存在 | `p2_assets.json` 不含 `spatial_layouts[]` | `⚠️ spatial_layouts 缺失，从 p1 + shot_angles 推导空间分隔物` |
| L2-4 | expression_notes 存在 | `p2_assets.json` 不含 `expression_notes[]` | `⚠️ expression_notes 缺失，从 p1 生命反应字段推导微表情` |
| L2-5 | 画幅一致性 | `p2_assets.json.aspect_ratio` ≠ `project_index.json.project.aspect_ratio` | `⚠️ p2_assets 画幅 ≠ project_index 画幅` |
| L2-6 | action_poses 存在（★ v0.2 Asset-A） | `p2_assets.json` 不含 `action_poses[]` 或为空数组 | `⚠️ action_poses 缺失或为空，将自动从分镜文本推导` |
| L2-7 | shot_angles 存在（★ v0.2 Asset-A） | `p2_assets.json` 不含 `shot_angles[]` 或为空数组 | `⚠️ shot_angles 缺失或为空，将自动从分镜文本推导` |
| L2-8 | 数据契约版本兼容 | `p2_assets.json._data_contract_version < "0.2"` 或缺失 | `⚠️ 旧版数据契约(版本: {ver})，action_poses/shot_angles 不可用，将 Fallback` |
| L2-9 | **object_lock_blocks 存在（v2.0 新增）** | `p2_assets.json._data_contract_version = "0.3"` 但 `object_lock_blocks[]` 缺失或为空 | `⚠️ v0.3 项目缺少 object_lock_blocks[]，将跳过防变形注入` |
| L2-10 | **asset_prompt_layers 存在（v2.0 新增）** | `p2_assets.json._data_contract_version = "0.3"` 但 `asset_prompt_layers` 缺失 | `⚠️ v0.3 项目缺少 asset_prompt_layers，将跳过层级引用` |

### Level 3 — 统计摘要（始终输出）

| 统计项 | 数据来源 |
|--------|---------|
| 总镜数 | `shot_plan[].length` |
| 角色数 | `identity_anchors` key 数量 |
| 场景数 | `assets.scenes[].length` |
| 当前视觉模式 | `config.json → visual_mode` |
| 复杂度模式 | `config.json → complexity_mode` |
| Phase 1 版本 | `p1_script.json._pipeline_version` |
| Phase 2 版本 | `p2_assets.json._pipeline_version` |
| 数据契约版本 | `p2_assets.json._data_contract_version`（v0.2+） |
| action_pose 数 | `p2_assets.json.action_poses[].length`（v0.2+） |
| shot_angle 数 | `p2_assets.json.shot_angles[].length`（v0.2+） |
| 第14字段策略分布 | v2: `panel_complexity` 统计；v1 (fallback): `storyboard_mode` 统计 |
| tail_frame_candidate 标记数 | 第15字段中含 `continuation_type=split_bridge` 的镜数 |
| **object_lock 数（v2.0 新增）** | `object_lock_blocks[].length` |
| **路由选择（v2.0 新增）** | Route A+B / Legacy Fallback |
| **spatial ref 覆盖率（v2.0 新增）** | `shot_spatial_references.length / total_shots` |
| **panel_count 分布（v2.0 新增）** | 各 panel_count 值统计 |

### Field 14 读取逻辑（v2.5 新增 — schema_version 判别）

> **Phase 3 启动时必须先执行以下判别。** 每个镜头独立判断。

```
读取 p1_script.json → shots[i].field_14
  ↓
检查 field_14.schema_version
  ↓
┌─ "panel_density_v2" ─────────────────────────────────┐
│  panel_count = field_14.panel_count (3-6)             │
│  stage_seq = 根据 panel_count 查表(见下文 §Stage序列)  │
│  直接拆分 Panel                                        │
│  跳过 dense_grid / 补足手段 / N>5 旧逻辑               │
└──────────────────────────────────────────────────────┘
  ↓
┌─ 缺失 schema_version 但存在旧 9 key ─────────────────┐
│  ⚠️ WARN: "检测到旧版 field_14 v1，自动迁移"          │
│  panel_complexity = v1_migrate(scene_complexity,       │
│                     estimated_panel_count,             │
│                     storyboard_mode,                   │
│                     max_panels_per_page)               │
│  panel_count = v1_map_count(panel_complexity)          │
│  layout_hint = v1_degrade(layout_hint)                │
│  reason += " [AUTO-MIGRATED from v1]"                 │
│  继续拆分 Panel (使用新 stage 序列)                    │
└──────────────────────────────────────────────────────┘
  ↓
┌─ 既无 schema_version 也无旧 9 key ───────────────────┐
│  ⛔ FAIL L1-7: "第14字段格式不可识别"                  │
└──────────────────────────────────────────────────────┘
```

### v1 → v2 自动迁移规则（deprecated compatibility，不阻断）

| 旧字段 | 新映射 |
|------|------|
| `scene_complexity=simple` | → `panel_complexity=simple`, `panel_count=3` |
| `scene_complexity=medium` | → `panel_complexity=moderate`, `panel_count=4` |
| `scene_complexity=complex` | → `panel_complexity=complex`, `panel_count=5` |

**`extreme` 提升条件**（满足任一即提升为 `panel_complexity=extreme, panel_count=6`）：

| 条件 | 含义 |
|------|------|
| `estimated_panel_count ≥ 10` | 旧版认为该镜需要 10+ Panel——密度极高 |
| `storyboard_mode = "dense_grid"` | 旧版标记为高密度宫格模式 |
| `max_panels_per_page = 16` 且 `estimated_panel_count ≥ 8` | 旧版已将页面上限推到 16 且 Panel 数至少 8 |

**layout_hint 降级**：

| 旧 layout_hint | 新 layout_hint |
|:--:|:--:|
| `1x3` `2x2` `2x3` | 保持不变 |
| `3x3` `3x4` `4x3` | → `2x3` (降级为两行三列，Panel 拉伸填满) |
| `4x4` | → `2x3` |

> 旧项目自动迁移后**不阻断流程**。L3 统计摘要中标注 `[MIGRATED]` 标记。

### Fallback 策略（v2.0 更新 — 兼容 v0.2 旧项目）

> 当 `p2_assets.json._data_contract_version < "0.3"` 或缺失时，走 Legacy Fallback 路由。
> 系统退回到 v1.7.1 行为，不阻断流程只输出 WARN。

| 需要的字段 | Fallback 来源 | Fallback 方式 |
|-----------|-------------|-------------|
| BACKGROUND VIEW | `shot_plan[i].画面内容` + 场景 seed_word | 取"画面内容"首句 + 场景种子词的 `environment` 描述拼接 |
| REF_PROMPT | `shot_plan[i].人物动作` + 角色 seed_word | 取"人物动作"字段 + 角色名 + "reference pose" 拼接 |
| spatial_anchors | `shot_plan[i].画面内容` | 从文本中提取位置描述词（如"画面右1/3""吧台后"） |
| scale_reference | 分镜表景别字段 | 从景别（全景/中景/近景）推断物体相对尺寸 |
| lighting_anchor | `lighting_specs[i]` | 直接使用，不做额外处理 |
| **asset_locks（v2.0 Fallback）** | 跳过（v0.2 无 object_lock_blocks） | ⚠️ WARN |
| **deformation_guards（v2.0 Fallback）** | 跳过 | ⚠️ WARN |

**Fallback 质量影响**：BACKGROUND VIEW 和 REF_PROMPT 精度下降，缺少防变形保护，但不会导致流程崩溃。旧项目仍可正常完成 Phase 3。

---

## Route A：Shot Spatial Reference Generator（v2.0 新增）

### 输入

- `p1_script.json`（shot_id / timecode / camera_plan / field_14/15 / style_bible_ref）
- `p2_assets.json` v0.3（shot_plan[] / shot_angles[] / scenes[] / characters[] / products[] / props[] / empty_scene_plates[] / action_poses[] / shot_spatial_reference_stubs[] / object_lock_blocks[]）
- `project_index.json`（画幅 / 平台 / 风格参考）

### 处理逻辑

对每个 shot：

1. **读取 stub 数据**：从 `shot_spatial_reference_stubs[]` 匹配 `shot_id`，载入 `required_spatial_fields` 列表
2. **填充空间层级**：从 `shot_plan[]` / `shot_angles[]` / `scenes[]` 提取 foreground / midground / background / barriers
3. **定位角色/道具**：从 `character_sheet_prompts[]` 和 `product_prop_sheet_prompts[]` 提取 `character_positions` / `prop_positions`
4. **继承 Object Lock**：详见 Object Lock Inheritance 章节
5. **生成位置描述**：使用范围词（`画面左1/3处` / `behind the bar counter`），**不使用** `(X%,Y%)` 绝对坐标
6. **生成 prompt_en/zh**：将结构化空间描述转为双语生图提示词
7. **生成 negative_prompt**：追加 object_lock 继承的防变形词 + 空间破坏禁止词

---

## Route B：Arrow Storyboard Generator（v2.0 新增）

### 输入

- Route A 输出的 `shot_spatial_references[]`（空间参考保证一致性）
- `p1_script.json`（shot_id / field_14 panel_count / field_15 continuation_type）
- `p2_assets.json` v0.3（shot_plan[].人物动作 / action_poses[] / object_lock_blocks[]）

### 处理逻辑

对每个 shot：

1. **确定 panel_count**：
   - 读取 `field_14.panel_count`（v2 项目）
   - 若 `panel_count > 5` → 降级为 5，输出 `WARN_PANEL_COUNT_REDUCED_6_TO_5`
   - `panel_count ∈ [3, 5]`
2. **分配 Stage 序列**：

| panel_count | stages |
|:-----------:|--------|
| 3 | OPEN / PEAK / CLOSE |
| 4 | OPEN / BUILD / PEAK / CLOSE |
| 5 | OPEN / BUILD / PEAK / TURN / CLOSE |

3. **panel_count 降级策略**（6→5）：RISE 合并到 BUILD，FALL 合并到 CLOSE
4. **填充每个 Panel**：
   - `visual`：从 shot_plan 的"人物动作"拆分到各 stage
   - `motion_arrow`：从动作链提取运动轨迹（蓝色箭头文字描述）
   - `character_state`：引用 `p1_script.json` 的角色锚定
   - `object_state`：引用 `object_lock_blocks[]` 继承（见 Object Lock Inheritance）
   - `object_lock_state`：每条 lock 的 panel 级状态
5. **应用 no_text_caption_policy**：[no_text_caption_policy 实现]
6. **生成 prompt_en/zh**：将 panels 转为故事板生图提示词。必须在 prompt 首段明确排版方向：
   - 9:16 竖屏：`"单列竖向故事板，从上往下排。Panel 1 位于顶部，Panel N 位于底部。"`
   - 16:9 横屏：`"单行横向故事板，从左往右排。Panel 1 位于左侧，Panel N 位于右侧。"`
   - 禁止只写 "N格竖排" 或 "N panels vertical" 而不标注方向
   - 仍需遵守 no_text_caption_policy（禁止底部文字进入图像）
7. **生成 negative_prompt**：追加禁止底部文字 + 禁止 UI 标注 + object lock 防变形
8. **★ 合并段 per-shot 追踪（v2.0.1 新增）**：即使多个 shot 在 Phase 4 中合并为一个 generation segment，每个 shot 必须保持独立的 arrow_storyboard。同时生成 `segment_storyboard_index` 在文件根级，记录 segment 到 shots 的映射。

### 输出文件结构

```json
{
  "_pipeline_version": "v4.3",
  "_schema": "p3_arrow_storyboards",
  "_source": "storyboard-renderer_v2_arrow_storyboard_generator",
  "_input_contract": "p2_assets_v0.3",
  "style_bible_ref": "p0_style_bible.json",
  "arrow_storyboards": [
    {
      "shot_id": "S04",
      "segment_id": "seg_03",
      "merged_segment_id": "seg_03",
      "is_part_of_merged_segment": true,
      "panel_count": 4,
      "no_text_caption_policy": true,
      "arrow_policy": {...},
      "object_lock_ids": [...],
      "panels": [...]
    },
    {
      "shot_id": "S05",
      "segment_id": "seg_03",
      "merged_segment_id": "seg_03",
      "is_part_of_merged_segment": true,
      "panel_count": 3,
      "no_text_caption_policy": true,
      "panels": [...]
    }
  ],
  "segment_storyboard_index": [
    {
      "segment_id": "seg_03",
      "shot_ids": ["S04", "S05"],
      "arrow_storyboard_refs": ["p3_arrow_storyboards.json#S04", "p3_arrow_storyboards.json#S05"]
    }
  ]
}
```

### 合并段追踪规则

| 规则 | 说明 |
|------|------|
| per-shot 不省略 | 即使 S04+S05 在 Phase 4 合并为一个生成段，Phase 3 仍产出 2 个独立的 arrow_storyboard |
| `is_part_of_merged_segment` | 标记哪些 shot 属于合并段 |
| `segment_storyboard_index` | 根级索引，记录 segment → shots 映射关系 |
| panel_count 独立 | 每个 shot 独立判定 panel_count (3-5)，不受合并影响 |
| no_text_caption 独立 | 每个 shot 独立检查 no_text_caption_policy |
| object_lock 独立 | 每个 shot 的 object_lock_ids 基于自身 spatial reference 继承 |

### no_text_caption_policy 实现

`no_text_caption_policy = true` 时，prompt 必须包含：

```text
storyboard panels only, no bottom text area, no caption strip, no subtitles, no labels, no panel numbers, no UI annotations, no readable text. Only clean blue motion arrows are allowed.
```

禁止进入图像提示词的文字类型：

- ❌ 底部说明文字区域（bottom caption strip）
- ❌ 镜头编号文字（shot number label）
- ❌ Panel 标题文字（panel title text）
- ❌ UI 标注文字（UI annotation / floating text）
- ❌ 解释性文字（explanatory text / subtitles）

### arrow_policy 实现

`arrow_policy.keep_arrows = true`，箭头只表示：

- 物体运动轨迹
- 身体运动轨迹
- 不表示 UI 说明

允许的箭头描述：

```text
clean blue arrow showing shaker moving upward
curved blue arrow from bottle mouth to jigger
small circular blue arrow around bottle cap
downward blue arrow showing catch motion
```

---

## Object Lock Inheritance（v2.0 新增）

### 匹配逻辑

对每个 shot，从 `object_lock_blocks[]` 中扫描 `shots_used[]`：

```
for each lock in object_lock_blocks:
    if shot_id in lock.shots_used:
        → 匹配成功
        lock_ids.append(lock.lock_id)
        locked_assets.append(lock.asset_name)
        deformation_guards.append(lock.forbidden_deformation)
        negative_prompt += lock.negative_prompt
```

### 注入 Route A（Shot Spatial Reference）

写入 `shot_spatial_reference` 的以下字段：

| 字段 | 来源 | 内容 |
|------|------|------|
| `asset_locks[]` | `lock_ids` | 匹配到的所有 lock_id 列表 |
| `object_lock_inheritance.lock_ids[]` | `lock_ids` | 同上 |
| `object_lock_inheritance.locked_assets[]` | `lock.asset_name` | 锁定的资产名称 |
| `object_lock_inheritance.risk_level_summary` | 最高 risk_level | "high" / "medium" / "low" |
| `deformation_guards[]` | `lock.forbidden_deformation` | 防变形规则列表 |
| `continuity_guards[]` | `lock.persistence_rule` | 持久化规则 |
| `negative_prompt` | 追加 `lock.negative_prompt` | 防变形 negative |

### 注入 Route B（Arrow Storyboard）

写入 `arrow_storyboard` 的以下字段：

| 字段 | 来源 | 内容 |
|------|------|------|
| `object_lock_ids[]` | `lock_ids` | 匹配到的所有 lock_id |
| `panels[].object_state.OBJECT_LOCK_{id}` | `lock.fixed_geometry` + `lock.allowed_motion` | 每个 panel 的道具状态 |
| `panels[].object_lock_state.OBJECT_LOCK_{id}` | `lock.forbidden_deformation` | 防变形约束 |
| `negative_prompt` | 追加 `lock.negative_prompt` | 防变形 negative |

### 跨 panel 道具一致性保证

同一 `arrow_storyboard` 的所有 panels 必须保持相同 `object_lock_ids`。不允许某个 panel 中道具几何形态出现变化。

```json
{
  "panel_1": {
    "object_state": {
      "OBJECT_LOCK_PROP_001": {
        "asset_name": "cocktail shaker",
        "geometry": "rigid cylindrical stainless steel shaker",
        "panel_state": "upright on counter, same cylinder shape",
        "forbidden": "no bending, no extra handles, no crushed metal"
      }
    }
  },
  "panel_2": {
    "object_state": {
      "OBJECT_LOCK_PROP_001": {
        "asset_name": "cocktail shaker",
        "geometry": "rigid cylindrical stainless steel shaker",
        "panel_state": "tilted upward, same cylinder shape, same cap position",
        "forbidden": "no bending, no extra handles, no crushed metal"
      }
    }
  }
}
```

### G3 阻断条件

如果某 product 出现在 shot 中但没有任何 `object_lock_blocks[]` 匹配 → **G3-6 阻断**。

## 模式 B：逐镜多 Panel 故事板（v1.2 重写）

### 核心原则

> **一镜一板，不跨镜合并。** 每个镜头号产出一张独立的多 Panel 故事板。
> **v2.5**：Panel 数 = `field_14.panel_count`（3-6），由 Phase 1 的 `panel_complexity` 直接决定。Panel 是**关键动作节点**，不是固定时间切片。

### Panel 数判定规则（v2.5 — 3-6 Panel 复杂度驱动）

| schema_version | 规则 |
|:--|------|
| `"panel_density_v2"` | `panel_count = field_14.panel_count`（直接读取，3-6） |
| v1（缺失 schema_version） | 自动迁移为 v2 的 panel_count（见 §v1→v2 迁移规则），WARN 继续 |

> ⚠️ **v2.5 关键变更**：不再使用 `estimated_panel_count = ceil(duration / interval)` 公式。不再有 `dense_grid` / `frame_sampling` / `sequence_storyboard` 三模式区分。不再有 16 格上限。所有镜头统一走 3-6 Panel 复杂度驱动。

### Panel Stage 序列（v2.5 — 按 panel_count 查表）

#### 3 Panel：OPEN / PEAK / CLOSE

| Panel | Stage | 内容要求 |
|:--:|------|------|
| 1 | **OPEN** | 镜头起始状态。承接上一镜末状态的自然延续 |
| 2 | **PEAK** | 该镜情绪或动作的最高点。也是全 Panel 页的视觉重心 |
| 3 | **CLOSE** | 镜头结束状态。为下一镜起始动作提供暗示 |

#### 4 Panel：OPEN / BUILD / PEAK / CLOSE

| Panel | Stage | 内容要求 |
|:--:|------|------|
| 1 | **OPEN** | 起始状态 |
| 2 | **BUILD** | 动作/情绪开始变化的中间状态。发展的第一步 |
| 3 | **PEAK** | 该镜最高点 |
| 4 | **CLOSE** | 结束状态 |

#### 5 Panel：OPEN / BUILD / PEAK / TURN / CLOSE

| Panel | Stage | 内容要求 |
|:--:|------|------|
| 1 | **OPEN** | 起始状态 |
| 2 | **BUILD** | 发展的第一步 |
| 3 | **PEAK** | 该镜最高点 |
| 4 | **TURN** | 转折——情绪或局面的反转。PEAK 之后的方向变化 |
| 5 | **CLOSE** | 结束状态 |

#### 6 Panel：OPEN / BUILD / RISE / PEAK / FALL / CLOSE

| Panel | Stage | 内容要求 |
|:--:|------|------|
| 1 | **OPEN** | 起始状态 |
| 2 | **BUILD** | 发展的第一步（张力开始累积） |
| 3 | **RISE** | 急剧上升——PEAK 前最后的加速。情绪/动作密度陡增 |
| 4 | **PEAK** | 该镜最高点。全 Panel 页的视觉重心 |
| 5 | **FALL** | 回落——高潮后的释放。情绪降速、动作放缓 |
| 6 | **CLOSE** | 结束状态。为下一镜做铺垫 |

> ⚠️ **v2.5 关键变更**：不再有 N>5 的"逐格展开"分支（Panel 上限 = 6）。不再有起承转合四阶段的 N≤5 旧规则。Panel stage 序列改为 3-6 五套固定序列直接查表。

### 画幅判断

画幅按以下优先级读取：
- `p2_assets.json → aspect_ratio`
- `project_index.json → project.aspect_ratio`
- 若均不存在，默认 `9:16`

- `aspect_ratio: "9:16"` → Panel 单列竖排（`vertical_stack`，上→下），每格为全宽横条
- `aspect_ratio: "16:9"` → Panel 单行横排（`horizontal_strip`，左→右），每格为全高竖条。6 panel 时若单行过窄 fallback `grid_2x3`

### 故事板 Prompt 模板（专业AI分镜/故事板生成提示词）

> 每个 `shot_id` 产出一份完整的十段式故事板 Prompt。Panel 内容嵌入在「动作与节奏」和「标注元素」两段中。

**竖屏视频（9:16）— 单列竖排（vertical_stack）**：

```
## 基础信息
- 主题：{shot_name} — {一句话概括核心动作/情绪}
- 用途：视频分镜
- 目标平台：{platform}
- 输出数量：1个故事板 / 单列竖排 {N} 格布局（vertical_stack） / 每页{N}个Panel
- Panel 排列：从上到下依次为 Panel 1（第1格·top）→ Panel 2 → ... → Panel N（第N格·bottom）
- 分镜编号：Shot {shot_id}（共{total_shots}镜）
- info strip：每个 Panel 的底部横条，VISUAL_70% / info_30%

## 视觉风格
- 主风格：{style_main}
- 参考作品：{style_reference}
- 线条风格：{line_style}
- 线条粗细：{line_weight}
- 纸张质感：{paper_texture}
- 色彩模式：{color_mode}
- 整体氛围：{atmosphere}

## 核心元素
- 主角：{protagonist_detail}
- 配角：{supporting_characters}
- 场景：{scene_description}
- 关键道具：{key_props}

## 镜头语言
- 景别：{shot_size}
- 视角：{camera_angle}
- 焦距：{focal_length}
- 运镜：{camera_movement}
- 镜头运动速度：{camera_speed}

## 光影与构图
- 主光源：{light_type}
- 光影强度：{light_intensity}
- 阴影颜色：{shadow_color}
- 构图方式：{composition_style}
- 画面重心：{visual_weight}

## 动作与节奏
- 主要动作序列（共 {N} 格，按时间顺序）：
  {panels_action_loop}
- 动作速度：{action_speed}
- 动作轨迹：用连续帧表示，箭头标注在 Panel 图面上（蓝色矢量实线三角箭头）
- 分镜节奏：{shot_rhythm}
- 转场方式：{transition_style}

## 标注元素
- 必须包含：镜头编号 Shot {shot_id} / 动作箭头 / {N}个Panel分步说明 / 时长标注 {duration}s
- 可选包含：运镜方向指示（绿色文字标注）/ 道具位置标记
- 标注字体：{annotation_font}
- 标注位置：Panel 下方说明区
- Panel 映射（共 {N} 格）：
  {panels_map_loop}
- {tail_frame_candidate_note}

## 技术参数
- 分辨率：{resolution}
- 输出比例：{aspect_ratio}
- 边缘处理：{edge_handling}
- 风格一致性：所有Panel保持完全一致的风格和角色设计，同一角色跨Panel种子词不漂移

## 权重控制
- 风格权重：{style_weight}
- 创意度：{creativity}
- 质量：{quality}

## 排除项
{exclusions}

[MODE: {visual_mode_label}]
```

**横屏视频（16:9）— 单行横排（horizontal_strip）**：

```
（同上十段式结构，以下字段不同）
- 输出数量：1个故事板 / 单行横排 {N} 格布局（horizontal_strip）/ 每页{N}个Panel
- Panel 排列：从左到右依次为 Panel 1（第1格·left）→ Panel 2 → ... → Panel N-1 → Panel N（第N格·right）
- 构图方式：水平方向三分法，画面重心优先居中偏左
- info strip：每个 Panel 的右侧竖条，VISUAL_70% / info_30%（水平宽度比例）
- 6 panel 时若单行每格过窄 → fallback 为 grid_2x3（2行×3列，从左到右，从上到下）
```

### 模板字段填充规则

| 字段 | 数据来源 | 默认值 / 示例 |
|------|------|------|
| `{shot_name}` | `p1_script → 镜头名称` | "建立·荒原酒馆" |
| `{核心概括}` | 从 `画面描述` 首句提取 | "深夜荒野中孤零零的小酒馆亮着暖黄灯光" |
| `{platform}` | `project_index → config.platform` | "抖音" |
| `{N}` | `field_14.panel_count` (v2) 或迁移后 (v1) | 3-6，由 panel_complexity 决定 |
| `{shot_id}` | `shot_plan[i].id` | "01" |
| `{total_shots}` | `shot_plan.length` | 11 |
| `{style_main}` | `project_index → config.style` | "Puss in Boots 2022 3D Animation" |
| `{style_reference}` | `project_index → config.style_reference`（可选） | "Puss in Boots: The Last Wish (2022)" |
| `{line_style}` | `config.json → line_style`（可选） | "数字绘画 / 精细线稿" |
| `{line_weight}` | `config.json → line_weight`（可选） | "粗细变化" |
| `{paper_texture}` | `config.json → paper_texture`（可选） | "纯白背景"（AI生图） |
| `{color_mode}` | `config.json → color_mode`（可选） | "全彩 / 暖调胶片感" |
| `{atmosphere}` | 情绪值 + 情绪-色彩方案 | "孤寂冷暖对比"（emo=3）/ "极致紧张"（emo=10） |
| `{protagonist_detail}` | `p2 → characters[主角].seed_word` + 出场角色完整描述 | CHAR_001 夜影: black short-haired cat... |
| `{supporting_characters}` | 该镜 `出场人物` 中除主角外的角色种子词 | CHAR_002 眼镜蛇 + CHAR_003 鬣狗x3 |
| `{scene_description}` | `p2 → scenes.scene_seed` | "rustic wooden tavern interior..." |
| `{key_props}` | 该镜涉及的道具种子词 | "关小洋酒(PRODUCT_001)" |
| `{shot_size}` | `p1_camera_plan → 构图` | "远景→全景" |
| `{camera_angle}` | `p1_camera_plan → 视角`（从构图推导） | "平视" / "仰视" |
| `{focal_length}` | `p1_camera_plan → 景深` 推导 | "广角"（深景深）/ "长焦"（浅景深） |
| `{camera_movement}` | `p1_camera_plan → 运镜` | "慢推 dolly in slow" |
| `{camera_speed}` | 动作速度推导 | "慢" / "中" / "快" |
| `{light_type}` | `p2 → lighting_design.light_sources[0]` | "烛台暖黄点光源 2200K" |
| `{light_intensity}` | 情绪-色彩方案推导 | "柔和"（emo≤3）/ "高对比度"（emo≥7） |
| `{shadow_color}` | 光源色温推导 | "深褐色"（烛光）/ "深蓝色"（月光） |
| `{composition_style}` | `p1_camera_plan` 推导 | "三分法 + 引导线" / "对称构图" |
| `{visual_weight}` | `p1_camera_plan → 位置` | "画面居中" / "画面右1/3" |
| `{panels_action_loop}` | 动态生成：Panel 1 到 Panel N 的动作序列文本 | "Panel 1（第1格）：夜影右手持抹布...\n  Panel 2（第2格）：烛火微弱晃动..." |
| `{action_speed}` | 动作节奏推导 | "正常" / "慢动作"（镜09墨滴） |
| `{shot_rhythm}` | 节拍类型推导 | "缓慢推进"（建立）/ "快速切换"（对峙）/ "一镜到底" |
| `{transition_style}` | `p1 → transition_map` | "切" / "动作连续性" / "情绪反差" |
| `{panel_count}` | `field_14.panel_count` | 3-6 |
| `{duration}` | `shot_plan[i].duration_s` | 6 |
| `{annotation_font}` | `config.json → annotation_font`（可选） | "无衬线体" |
| `{stage_N}` | Panel 阶段名（N≤5时起承转合；N>5时为"第N格"） | "起始" / "第6格" / "第12格" |
| `{panels_map_loop}` | 动态生成：Panel 1 到 Panel N 的映射标注文本 | "Panel 1 → 第1格：夜影剪影在吧台后擦杯子\n  Panel 2 → 第2格：烛火在无风室内微弱晃动" |
| `{resolution}` | `config.json → resolution`（可选） | "4K" |
| `{aspect_ratio}` | `project_index → config.aspect_ratio` | "9:16" |
| `{edge_handling}` | `config.json → edge_handling`（可选） | "清晰边缘" |
| `{style_weight}` | MJ专用，选填 | "N/A（非Midjourney平台）" |
| `{creativity}` | MJ专用，选填 | "N/A" |
| `{quality}` | MJ专用，选填 | "N/A" |
| `{exclusions}` | `config.json → style_exclusions`（可配置，见下方排除项配置） | |
| `{visual_mode_label}` | `visual_mode` | "TEXT_ONLY: 此 prompt_template_filled 仅作格式参考，不实际生图" / "VISUAL_REFERENCE: 可执行生图" |
| `{tail_frame_candidate_note}` | `field_15.continuation_type` + `field_15.tail_frame`（文本字符串） | 当 `continuation_type="split_bridge"` 时：默认最后一个 Panel 为 tail_frame_candidate；若 `tail_frame` 文本语义与某 Panel action 高度匹配则选该 Panel。注释内容：`[TAIL_FRAME_CANDIDATE] 此 Panel 为 split_bridge 预期尾帧构图候选，真实尾帧需在上一段视频生成后截取实际最后一帧并由图片模型高清放大。`；否则空字符串 |

### info strip 比例规则

| panel_count | VISUAL 区 | info strip | 标注风格 |
|:----------:|:---------:|:----------:|---------|
| 3-4 | **70%** | **30%** | 完整标注（帧类型/景别/运镜/时长/镜号） |
| 5-6 | **75-80%** | **20-25%** | 压缩标注（帧类型缩写 + 景别缩写 + 镜号，详细说明写入 prompt 文本） |

> **原则：Panel 越多，画面区优先，文字越短。**

| 画幅 | info strip 位置 |
|:----:|---------------|
| 9:16（竖屏） | 每个 Panel 的**底部横条**（与 Panel 同宽） |
| 16:9（横屏） | 每个 Panel 的**右侧竖条**（与 Panel 同高） |

### 构图保留

在 prompt_template_filled 的「视觉风格」段末尾注入：

> Storyboard sheet 保持目标画幅比例；每个 panel 内部保留原镜头的景别、视角、主体位置、视觉重心、光影方向和构图语义，不强求单格 panel 仍等于原视频画幅比例。每个 panel 画面是在 storyboard 排版框架内对原镜头关键节点的忠实呈现。

在「技术参数」段追加：

> Panel 内构图约束：Panel 内部画面比例由排版决定（单格 panel 不等于原始视频画幅），但主体位置、景别远近、视角高低、光源方向和视觉重心必须与分镜表指定的镜头一致。不因排版需要重新构图或改变机位。

### 排除项配置

排除项**不再硬编码**。由 `config.json` 的 `style_exclusions` 字段动态装配：

```json
{
  "style_exclusions": {
    "forbidden_styles": ["cartoon", "3D rendering", "photorealism", "watercolor", "oil painting"],
    "forbidden_elements": ["extra characters", "irrelevant background elements", "blurry lines", "watermark", "text errors", "deformed anatomy", "unnatural motion"],
    "notes": "以上为通用默认值。动画项目建议移除 'cartoon' 和 '3D rendering'，写实项目建议移除 'photorealism'。"
  }
}
```

模板渲染时，将 `style_exclusions` 的内容展开为：

```
- 不要生成：{forbidden_elements 列表，逗号分隔}
- 禁止风格：{forbidden_styles 列表，逗号分隔}
```

> ⚠️ **不同项目的 style_exclusions 应该不同**：Puss in Boots 风格项目不应禁止"3D渲染"；日系赛璐珞项目不应禁止"卡通"。渲染器从 `config.json` 读取，不内置任何默认禁止词。

### 空值处理

| 字段 | null 时行为 |
|------|------|
| `camera_angle` | 不追加角度描述 |
| `character_action` | 整行 ACTION 在对应 Panel 不输出 |
| `motion_arrow` | 整行 MOTION_ARROW 不输出 |
| `expression_notes` | 从 p1 的「生命反应」字段推导 |

### 视觉模式标注

每条 `prompt_template_filled` 末尾根据 `visual_mode` 自动追加：

- **纯文本模式** (`text_only`)：`[MODE: TEXT_ONLY] 此 prompt_template_filled 仅作格式参考，不实际生图。`
- **视觉参考模式** (`visual_reference`)：`[MODE: VISUAL_REFERENCE] 可执行生图。`

### 输出 JSON 结构

`storyboard_output_mode: structured_panel`（默认）下，每个镜头产出的 JSON 对象结构：

```json
{
  "shot_id": "01",
  "shot_name": "建立·荒原酒馆",
  "duration_s": 6,
  "emotion": 3,
  "beat_type": "开场/建立",
  "panel_count": "{{field_14.panel_count}}（v2；v1 自动迁移后使用统一 panel_count）",
  "complexity_mode": "standard",
  "storyboard_output_mode": "structured_panel",
  "has_tail_frame_candidate": false,
  "panels": [
    {
      "panel_index": 1,
      "stage": "起始",
      "action": "...",
      "composition": "...",
      "lighting": "...",
      "subject": "...",
      "tail_frame_candidate": false
    }
  ],
  "prompt_template_filled": "## 基础信息\n- 主题：...\n## 视觉风格\n- 主风格：...\n...（完整十段式 Prompt 文本）"
}
```

`storyboard_output_mode: prompt_template_only` 下，每个镜头只输出 `prompt_template_filled` 字段（不含 `panels`）：

```json
{
  "shot_id": "01",
  "shot_name": "建立·荒原酒馆",
  "duration_s": 6,
  "emotion": 3,
  "beat_type": "开场/建立",
  "panel_count": "{{field_14.panel_count}}（v2；v1 自动迁移后使用统一 panel_count）",
  "complexity_mode": "standard",
  "storyboard_output_mode": "prompt_template_only",
  "has_tail_frame_candidate": false,
  "prompt_template_filled": "## 基础信息\n- 主题：...\n## 视觉风格\n- 主风格：...\n...（完整十段式 Prompt 文本）"
}
```

> `structured_panel` 模式下，`panels` 和 `prompt_template_filled` 是并行结构：前者供程序化消费（如 Phase 4 seedance-director 读取 Panel 级光影数据），后者供人类审阅或直接粘贴到 AI 生图工具。
> `prompt_template_only` 模式下，只输出 `prompt_template_filled`（完整十段式 Prompt 文本），不含 `panels` 数组，输出更紧凑，适合直接复制给 AI 生图工具。

---

## 组装规则

对 Phase 1/2 输出文件中的每个镜头（优先读取 `shot_plan[i]`，若不存在则从 `assets.shots[i]` 或分镜字段兼容读取）：

1. **场景描述**：从 `shot_plan[i].scene` + `assets.scenes[].seed_words` 拼接
2. **光影方案**：从 `lighting_specs[i]` 提取 `light_source` + `hex_scheme`
3. **角色锚定**：从 `identity_anchors[角色名]` 或 `assets.characters[]` 提取完整种子词
4. **微表情**：从 `expression_notes[i]` 提取 `micro_expressions`（如存在，否则从 p1「生命反应」推导）
5. **空间分隔物**：从 `spatial_layouts[i]` 提取 `barriers`（如存在，否则从 shot_angles 推导）
6. **景别与构图**：从 `scene_direction[i]` 或 Phase 1 镜头语言字段提取 `composition_notes`
7. **运动箭头**：从 `shot_plan[i].motion_arrow` 提取箭头描述（如存在）
8. **★ BACKGROUND VIEW（v0.2 Asset-A）**：优先从 `shot_angles[j].reference_prompt_hint` 读取，匹配规则：`shot_angles[j].shot_ids` 包含当前 `shot_id`。若 `shot_angles` 不可用（旧版项目 `_data_contract_version < "0.2"` 或缺失）→ Fallback：从"画面内容"首句 + 场景 seed_word 拼接
9. **★ REF_PROMPT（v0.2 Asset-A）**：优先从 `action_poses[k].reference_prompt_hint` 读取，匹配规则：`action_poses[k].shot_ids` 包含当前 `shot_id`。若 `action_poses` 不可用（旧版项目）→ Fallback：从"人物动作"字段 + 角色 seed_word 拼接
10. **第14字段故事板策略读取**（v1.7 保留）：从 `p1_script.json` 读取本镜的 `field_14` 对象（第14字段"故事板策略"），**必须先读第14字段，再拆 Panel**。提取 `panel_count = field_14.panel_count`（v2直接，v1迁移）、`layout_hint = field_14.layout_hint`、`panel_detail_level = field_14.panel_detail_level`。**v2.5：panel_count ∈ {3,4,5,6}，L1-7b 校验。v1 旧版自动迁移截断到 3-6。** v1 fallback 下 panel_count 经迁移后限制在 3-6，超出范围的旧值截断至 6。**不再回退 3-5 自适应。
11. **Panels 拆分**：按第14字段确定的 `panel_count` 和语义动作节拍拆分（详见下方「Panel 拆分硬规则」），逐 Panel 填入模板。每个 Panel 的 `panel_index` 从 1 到 `panel_count` 编号。
12. **第15字段续接策略读取**（v1.7 新增）：从 `p1_script.json` 读取本镜的 `field_15` 对象（第15字段"续接策略"）。若 `field_15.continuation_type = "split_bridge"`：读取 `field_15.tail_frame`（文本字符串，描述预期尾帧构图）。**默认选择本镜最后一个 Panel（panel_index = panel_count）**；若 `tail_frame` 文本语义与某个 Panel 的 `action` 高度匹配（如 tail_frame 含"墨滴"且该 Panel action 含"墨滴"），则选择该 Panel；否则仍用最后一个 Panel。将选中 Panel 的 `tail_frame_candidate` 设为 `true`。在 `prompt_template_filled` 的「标注元素」段末尾追加注释：`[TAIL_FRAME_CANDIDATE] 此 Panel 为 split_bridge 预期尾帧构图候选，真实尾帧需在上一段视频生成后截取实际最后一帧并由图片模型高清放大。` 若 `field_15.continuation_type` 为其他值，所有 Panel 的 `tail_frame_candidate = false`。

### Panel 拆分硬规则（⛔ 阻断级）

> **拆分必须基于语义动作节拍，不能基于字符串长度、字符位置或机械截断。**

#### 规则 1：完整句子

每个 `panel.action` 必须是**完整通顺的中文句子**，包含明确的：
- **主体**（谁/什么）
- **动作**（做了什么）
- **对象**（作用于什么）
- **结果/状态**（产生了什么效果或达到了什么状态）

```
✅ 正确："夜影右手持抹布在玻璃杯表面匀速擦拭，左手扶住杯底保持稳定"
❌ 错误："夜影右手持抹布在玻璃杯表"（截半句）
❌ 错误："夜影右手持抹布在玻璃杯表面匀速擦拭，左手扶住杯底保持稳定，接着他又拿起"（包含不属于本 Panel 的后续动作）
```

#### 规则 2：基于动作节拍拆分

拆分边界必须落在一个**完整动作节拍**结束之后、下一个节拍开始之前。识别节拍的方法：

1. **读取「人物动作」字段**中的自然分隔符：`；` `→` `，`（在语义转折处）
2. **读取「画面描述」中**的动作推进节点：镜头变化、角色状态变化、道具出现/消失
3. **读取「衔接手法」和「行为动机链」**：确定每个动作的触发原因和结束条件

```
镜07 示例（N=4）：
  原始动作："眼镜蛇：喝第三杯→身体前倾→竖瞳极度收缩→尾巴重敲三下→嘶声逼问；鬣狗：同时靠拢一步/握刀前倾/刀面反光"
  节拍拆分：
    Panel 1（起始）：眼镜蛇端起第三杯一饮而尽，酒液顺喉而下，酒杯放回台面
    Panel 2（过渡）：眼镜蛇身体大幅前倾逼近吧台，金黄竖瞳开始收缩，尾巴在台面上敲第一下
    Panel 3（爆发）：眼镜蛇竖瞳极度收缩至细线，尾巴重敲三下完成，嘶声逼问"你杀过多少人"，鬣狗同时靠拢握刀前倾
    Panel 4（结尾）：全场陷入死寂，烛火凝住不动，兔子缩进角落，浣熊手悬空冻住
```

#### 规则 3：不足时用补足手段

如果原始动作描述不足以拆成 N 个 Panel，**不允许截断完整句子来凑数**。使用以下补足手段：

| 原始不足原因 | 补足手段 | 示例 |
|------|------|------|
| 该镜动作单一（如固定镜头擦杯子） | 补充**画面状态变化** | Panel 2 补充："烛火在无风室内微弱晃动，杯子表面反光映出夜影的琥珀色眼睛" |
| 该镜情绪主导无大动作 | 补充**情绪递进** | Panel 2 补充："夜影的呼吸节奏保持匀速，瞳孔随烛光微量移动，面部表情无任何变化——极致的冷静" |
| 该镜为推拉摇移等运镜主导 | 补充**镜头推进描述** | Panel 2 补充："镜头缓慢推进，从全景收窄至中景，酒馆招牌和铜铃逐渐退出画面，焦点落在雾气玻璃窗上" |
| 该镜为场景建立无角色动作 | 补充**环境细节递进** | Panel 2 补充："微风吹过，荒草向同一方向倒伏，远处传来一声悠长的狼嚎，铜铃发出两声轻响" |

#### 规则 4：禁止跨 Panel 重复

同一动作不能出现在两个不同的 Panel 中。每个 Panel 覆盖唯一的动作节拍区间。

```
❌ 错误：Panel 2 = "夜影抬眼看了他一眼" + Panel 3 = "夜影抬眼看了他一眼，琥珀色瞳孔闪了一下"
   （"抬眼"重复出现在两个 Panel）
✅ 正确：Panel 2 = "夜影抬眼看了他一眼" + Panel 3 = "琥珀色瞳孔在烛火下闪了一下，烛火倒映在瞳孔中央如两点星火"
```

#### 规则 5：Panel 间动作必须时序承接

Panel N 的结尾状态是 Panel N+1 的起始状态。

```
✅ 承接正确：
  Panel 2 结尾："眼镜蛇喝完第二杯，空杯放在吧台上，与第一只空杯并列"
  Panel 3 起始："吧台上两只空杯并排，眼镜蛇的尾巴在台面上重敲三下，身体前倾"
❌ 承接断裂：
  Panel 2 结尾："眼镜蛇喝完第二杯放下"
  Panel 3 起始："眼镜蛇突然出现在吧台前身体大幅前倾"（"放下→突然前倾"中间缺少过渡）
```

### 模式 A 组装模板（逐镜单帧，未变）

```
[SHOT {shot_id}]
SCENE: {场景描述}, {光影 hex_scheme}, {light_source}
SUBJECT: {角色种子词}, {微表情描述}
ACTION: {角色动作描述}
COMPOSITION: {景别} {构图} {空间分隔物}
MOTION_ARROW: {运动箭头描述}
CAMERA: {运镜}, {镜头角度中文描述}
STYLE: 写实风格，胶片质感，{配色方案}
```

---

## 轻量输入入口（v1.2 新增）

### 定位

当用户**没有完整 p2_assets.json**，但想快速为一组镜头产出故事板提示词时，可以使用轻量输入入口。用户只需提供简化的镜头描述，渲染器自动补全为结构化的分镜提示词。

> ⚠️ **轻量输入是快捷入口，不等同于专业提示词。** 它适用于快速验证创意、内部试看、或 Phase 2 尚未完成时的预览。最终生产级提示词仍应走完整 pipeline（p2_assets.json → storyboard-renderer → seedance-director）。

### 输入格式

用户提供简化 JSON 或自然语言列表，每镜包含以下最小字段：

```json
{
  "lightweight_mode": true,
  "aspect_ratio": "9:16",
  "complexity_mode": "rapid",
  "visual_mode": "text_only",
  "shots": [
    {
      "shot_id": "01",
      "duration_s": 6,
      "description": "深夜荒野，孤零零的木质小酒馆亮着暖黄灯光，招牌歪斜，铜铃轻响",
      "characters": ["黑猫（吧台后剪影擦杯子）"],
      "emotion": 3,
      "scene_type": "exterior_night"
    },
    {
      "shot_id": "02",
      "duration_s": 6,
      "description": "门被猛地推开，眼镜蛇（深绿蛇鳞、金黄竖瞳、黑色西装）滑行进屋，身后三只鬣狗咧嘴转刀，金币袋砸在吧台上散开",
      "characters": ["眼镜蛇", "鬣狗x3", "黑猫"],
      "emotion": 5,
      "scene_type": "interior_night"
    }
  ]
}
```

### 渲染器行为

当检测到 `lightweight_mode: true` 时：

1. **跳过** Level 1-3 数据校验（p2_assets.json 不存在，不做阻断）
2. **从 description 提取**场景描述 → 填入 SCENE 行
3. **从 characters 提取**角色 → 用简短种子词（"{颜色}{物种}"）填入 SUBJECT 行
4. **从 emotion + scene_type 推断**光影方案 → 填入 LIGHTING 行（使用内置默认色板）
5. **complexity_mode 决定** Panel 数上限（rapid→2-3, standard→3-4, detailed→3-5）。`⚠️ 仅轻量模式使用；完整 pipeline 下 Panel 数由 field_14.panel_count 决定；v1 旧字段会自动迁移为统一 panel_count，不再直接使用 estimated_panel_count 作为主规则。`
6. **标注轻量来源**：每条 prompt 末尾追加 `[LIGHTWEIGHT] 此提示词由轻量入口生成，未经完整资产拆解，建议后续替换为 Phase 2 产物。`

### 轻量模式下的默认色板

| scene_type | 默认光影 |
|------|------|
| `interior_night` | 暖黄烛光 `#d4940a`（2200K），侧上方光源，柔和阴影 |
| `exterior_night` | 冷蓝月光 `#1a2a4a`（8000K），顶光，强烈阴影 |
| `interior_day` | 窗入自然光 `#f5f0e8`（5500K），柔光，浅阴影 |
| `exterior_day` | 阳光 `#fff8dc`（5600K），硬光，清晰投影 |
| `studio` | 三点布光，主光 `#ffffff`，轮廓光 `#e0e0e0`，产品质感 |

---

## 数据校验报告输出格式

```markdown
## Storyboard Renderer 数据校验报告

### 综合判定：✅ PASS / ⚠️ WARN / ⛔ BLOCK

### 输入模式：完整 pipeline / 轻量输入

### 视觉模式：纯文本 / 视觉参考
### 复杂度模式：rapid / standard / detailed
### 故事板输出模式：structured_panel / prompt_template_only

### Level 1 阻断检查
| # | 检查项 | 判定 | 备注 |
|---|--------|:--:|------|
| L1-1 | 输入文件存在 | ✅ | project_index.json 已找到 |

### Level 2 警告检查
| # | 检查项 | 判定 | 备注 |
|---|--------|:--:|------|

### Level 3 统计摘要
| 统计项 | 值 |
|--------|----|
| 总镜数 | 11 |
| 故事板数（逐镜） | 11 |
| 总 Panel 数 | 11 × N |
| 视觉模式 | text_only |
| 复杂度模式 | standard |
| 故事板输出模式 | structured_panel |
```

---

## 错误处理

- `project_index.json` 不存在 → ⛔ 报错"项目索引未找到，请先初始化 video-ad-pipeline 项目"
- `phases.p2.status` 不是 `completed` → ⛔ 报错"Phase 2 未完成，无法渲染分镜参考帧"
- `p2_assets.json` 文件不存在 → ⛔ 报错"Phase 2 输出文件未找到，请重新运行 Phase 2"
- `p1_script.json` 文件不存在 → ⛔ 报错"Phase 1 输出文件未找到，请先运行 Phase 1（script-to-storyboard）"
- shot_plan 为空 → ⛔ 报错"shot_plan 数据缺失，无法渲染"
- L2 警告 → ⚠️ 输出警告，继续组装，标注风险字段
- 版本不兼容 → ⛔ 报错，不继续组装
- 轻量输入缺少 `description` 字段 → ⛔ 报错"轻量输入缺少必填字段 description"

## Metrics

每次调用后记录：
- `{skill}: {validation_result}, {l1_fail_count}, {l2_warn_count}, {total_shots}, {total_panels}, {tail_frame_candidate_count}, {visual_mode}, {complexity_mode}, {storyboard_output_mode}, {lightweight_mode}`
- **v2.0 新增**：`route`, `spatial_ref_coverage`, `arrow_storyboard_count`, `object_lock_inherited_count`, `panel_count_distribution`

---

## Gotchas

<!-- 2026-05-24 全链路复盘发现 -->
- **dense_grid 补足手段产生机械补格句**：当 `estimated_panel_count` 较高（>10）而源文本动作节拍不足时，简单的循环/轮询描述句子会产生机械重复（如「镜头画面镜头抵达预设焦点」「整体氛围从中性向中性递进」）。修复：补足手段必须使用**真实画面变化**（烛火状态、光源抖晃）、**情绪递进**（气氛逐格紧张/舒缓）、**道具状态**（玻璃杯反光、酒液晃荡、账本翻页纹理）、**环境细节**（木质纹理、铜铃轻响、荒草摇曳）等具体可感知元素。禁止使用"镜头画面""画面持续推进"等无信息量占位句。每格补足描述必须有唯一可辨识的感官细节。 <!-- 夜行酒馆 Phase 3 r2 复盘 -->
- **dense_grid 高 Panel 数动作池耗尽**：若 `estimated_panel_count` 超过角色动作+画面描述可拆分的节拍数，优先从生命反应（呼吸节奏、瞳孔追踪、鳞片反光变化）和行为动机链（触发原因、连续变化）提取微观细节作为补足源。纯 static 镜头（如建立镜头）从环境音效对应的具象变化（风→荒草→狼嚎→铜铃）逐格展开。 <!-- 夜行酒馆镜09 14P/镜10 10P 验证通过 -->
- **⚠️ (v2.0 新增) 6 panel → 5 panel 降级时未合并动作**：当 field_14 要求 6 panel 但 v4.3 限制为 5 panel 时，必须正确合并 RISE→BUILD 和 FALL→CLOSE，不能直接删除。删除会导致动作不连续。
- **⚠️ (v2.0 新增) no_text_caption_policy 未传播到 prompt**：即使策略设为 true，prompt 中仍可能继承旧模板的文字标注。必须在生成 prompt 的最后一步追加清除指令。
- **⚠️ (v2.0 新增) object_lock_blocks 匹配溢出**：当 object_lock 的 shots_used 包含了当前 shot，但该道具其实只出现在前景模糊中（不应 lock），会导致过度锁定。修复：在 spatial reference 中先确定道具是否在`prop_positions`中，如果不在则不 lock。

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| **v2.0.1** | **2026-05-26** | **★ Hotfix：Storyboard Layout Direction 明确化。每镜新增 layout_direction / layout_direction_zh / layout_direction_en / panel_order_rule / panel_order_rule_zh 五个字段。9:16 默认 top_to_bottom。prompt_en/zh 不得只写"竖排"而无方向。** |
| v2.0 | 2026-05 | ★ 双子路由架构：Route A (Shot Spatial Reference Generator) + Route B (Arrow Storyboard Generator) + Legacy Fallback；新增 p3_shot_spatial_references.json / p3_arrow_storyboards.json 两个新输出文件；Object Lock 继承（asset_locks/deformation_guards/object_lock_state）；no_text_caption_policy + arrow_policy；panel_count v4.3 上限 5（6→5 降级策略）；L1-9 object lock 阻断；L2-9/L2-10 v0.3 警告；L3 新增 4 项统计 |
| v1.7.1 | 2026-05-24 | ★补足手段改进：dense_grid禁止机械补格句，强制使用真实画面变化/情绪递进/道具状态/环境细节；高Panel数动作池耗尽时补充生命反应+行为动机链微观细节；全链路复盘验证通过 |
| v1.7 | 2026-05 | 纠正职责：storyboard-renderer 是 Phase 3 产出者，读取 Phase 1 的 p1_script.json 第14+15字段 + Phase 2 的 p2_assets.json，输出 p3_storyboard.json（不再读 p3 自身输出）；保留第14字段故事板策略规则（Panel 数由第14字段决定，支持 dense_grid 和 16 格上限）；新增第15字段尾帧候选标记规则（split_bridge 时标记 tail_frame_candidate:true）；prompt_template_filled 加入 [TAIL_FRAME_CANDIDATE] 注释 |
| v1.5 | 2026-05 | （已废弃：职责错误，误读 p3_storyboard.json） |
| v1.4 | 2026-05 | 新增 storyboard_output_mode 配置（structured_panel / prompt_template_only）；structured_panel 模式输出 panels + prompt_template_filled（同 v1.3）；prompt_template_only 模式只输出 prompt_template_filled（不含 panels），供用户直接复制粘贴到 AI 生图工具 |
| v1.3 | 2026-05 | 模式 B 模板改为专业AI分镜/故事板生成提示词十段式结构；新增 prompt_template_filled 输出字段；排除项改为 config.json 可配置；Panel 嵌入「动作与节奏」+「标注元素」两段 |
| v1.2 | 2026-05 | 模式 B 重写：段级合并→逐镜多 Panel（一镜一板，3-5 Panel 四阶段推进，v1.7 起已禁用 3-5 自适应）；新增 Panel 数判定规则（rapid/standard/detailed）；新增轻量输入入口 |
| v1.1 | 2026-05 | 新增 preflight() 数据校验步骤（L1/L2/L3） |
| v1.0 | 2026-05 | 初始版本，模式 A 逐镜单帧 + 模式 B 段级多帧故事板 |
