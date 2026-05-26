---
name: scene-asset-judge
version: "4.0.0"
description: "脚本→视觉资产拆解引擎 v4.0（v4.3 Pipeline · 数据契约 v0.3）。将剧本文本智能拆解为角色设定、场景设定、资产清单、一致性种子词、7层Asset Prompt Layers、Object Lock Blocks。含角色跨镜头服装追踪、场景光影锚定、一致性预检、漂移预警机制。"
author: awa (adapted from Gitnapp script-to-video-prompts)
triggers:
  - 脚本转资产
  - 剧本拆解
  - 角色设定提取
  - 场景分析
  - 资产清单
  - 一致性种子词
  - scene asset
  - 视觉资产
---

# Scene Asset Judge — 脚本→视觉资产拆解引擎

> 将剧本文本智能拆解为角色设定、场景设定、资产清单、一致性种子词，输出直接喂给 GPT Image 2 生图和 Seedance 2.0 生视频。

### v4.3 更新：产出写入 p2_assets.json（数据契约 v0.3）

本技能产出写入项目文件 `p2_assets.json`，顶层含 `_data_contract_version: "0.3"` 供下游校验兼容性。

**v0.2 字段全部保留**，新增以下模块：

| 产出 | p2_assets.json 路径 |
|------|------|
| 角色/场景/产品/道具资产清单（保留） | `characters[]` / `scenes[]` / `products[]` / `props[]` |
| 6 层身份锚点（保留） | `characters[].visual_anchors` |
| 漂移监控配置（保留） | `characters[].drift_warning` / `scenes[].visual_anchors` |
| 动作参考数据 (★ Asset-A)（保留） | `action_poses[]` |
| 机位视角数据 (★ Asset-A)（保留） | `shot_angles[]` |
| @ImageN 引用映射表（保留） | `image_map[]` |
| 一致性预检结果（保留） | `consistency_precheck` |
| 风格基准图提示词（★ 新增 v0.3） | `style_reference_prompts[]` |
| 场景空镜图提示词（★ 新增 v0.3） | `empty_scene_plates[]` |
| 角色设定图提示词（★ 新增 v0.3） | `character_sheet_prompts[]` |
| 产品/道具设定图提示词（★ 新增 v0.3） | `product_prop_sheet_prompts[]` |
| 动作参考图提示词（★ 新增 v0.3） | `action_pose_reference_prompts[]` |
| 单镜空间参考 stub（★ 新增 v0.3，Patch C 消费） | `shot_spatial_reference_stubs[]` |
| 箭头故事板参考 stub（★ 新增 v0.3，Patch C 消费） | `arrow_storyboard_reference_stubs[]` |
| 物体防变形锁定块（★ 新增 v0.3） | `object_lock_blocks[]` |
| 7 层资产提示图层索引（★ 新增 v0.3） | `asset_prompt_layers{}` |

同时更新 `project_index.json → phases.p2`：
- `status: "completed"`
- `output_file: "p2_assets.json"`
- `data_contract: "0.3"`
- `stats.action_pose_count` / `stats.shot_angle_count`
- `stats.object_lock_count` / `stats.layer_count`

> ⚠️ 旧版 `{project_slug}_state.json` 已废弃，本技能不再写入该文件。

---

## 核心能力

- **角色跨镜头服装追踪**：按场次变化标注 COSTUME 编号 + hex 色值
- **场景光影锚定**：光线方向/色温/质量统一，防止同场景跳变
- **一致性种子词生成**：CHAR + SCENE + LIGHT 三类种子词
- **漂移预警系统**：阈值触发 + 强化锚定 + 漂移信号检测
- **结构化输出**：7 大板块，可直接喂给 `gpt-image` / `seedance-director`

## 与其他 Skill 的协作定位

```
剧本文本
  ↓
  scene-asset-judge ← 本skill：拆解角色/场景/资产/种子词
  ↓
  ├→ gpt-image：用角色/场景设定生成参考定妆照/空镜头
  ├→ seedance-director / seedance2-prompt：用分镜提示词+种子词生成视频
  └→ prompt-quality-checklist：生成前质量预检
```

**不负责**：生图/生视频/分镜表格（由其他 skill 处理）

## 工作流程（9 步流水线）

### Step 1：剧本解析

从剧本文本提取：
- 场次列表（场景编号、INT./EXT.、地点、时间）
- 对白与动作指示
- 情绪曲线（低沉/平淡/升温/高潮/回落）
- 画面密度（每场次预估镜头数：少=1-2 / 中=3-5 / 多=6+）

**输出格式**：

| 场次 | 场景标题 | INT/EXT | 情绪 | 画面密度 | 预估镜头 |
|------|---------|---------|------|---------|---------|
| S01 | ... | INT. | 升温 | 中 | 3-4 |

### Step 2：角色设定提取

为每个角色建立完整视觉档案，包含 `appearance` / `visual_anchors` / `costumes` / `drift_warning`。

> 完整 JSON Schema 见 `references/json-schemas.md` → Character JSON Schema

**关键规则**：
- 服装按场次变化标注 COSTUME 编号
- seed_word 含性别+年龄+体型+发型+面部特征+一致性锚定词
- `visual_anchors` 含不可变属性 + hex 色值 + 每帧 3 项特征
- `identity_reinforcement_trigger` 默认 3，超阈值自动追加 `reinforcement_prompt`
- 服装颜色必须提供 hex 值，避免模糊色名导致色偏

### Step 3：场景设定分析

为每个场景建立完整视觉档案，包含 `environment` / `time` / `lighting` / `color_palette` / `atmosphere`。

> 完整 JSON Schema 见 `references/json-schemas.md` → Scene JSON Schema
> 光线/时段参数表见 `references/lighting-reference.md`

**关键规则**：
- 光线必须标注方向（from left/right/above），同场景所有镜头保持一致
- key_elements 列出必须在画面中出现的道具
- seed_word 用于跨镜头场景一致性锚定

### Step 4：视觉资产清单生成

> 表格模板见 `references/json-schemas.md` → Asset List Table Schema

| 资产编号 | 资产类型 | 描述 | 用途 | image_prompt_zh | image_prompt_en | 优先级 |
|---------|---------|------|------|----------------|-----------------|--------|
| A001 | 角色定妆照 | CHAR_001 COSTUME_A 全身 | Seedance 参考图 | 中文GPT Image 2生图提示词 | English GPT Image 2 prompt | P0 |
| A002 | 场景空镜头 | SCENE_01 全景 | Seedance 参考帧 | ... | ... | P0 |
| A003 | 产品图 | 品牌白底 | 产品同框 | 建议用实拍图 | Suggest real photo | P0 |

**资产类型**：角色定妆照 / 场景空镜头 / 道具特写 / 产品图 / 氛围参考
**优先级**：P0=锚定资产 / P1=重要可后补 / P2=锦上添花
**image_prompt 规则**：
- 每个资产必须写中英双语生图提示词，可直接喂给 GPT Image 2
- 产品图（如酒瓶白底）优先用实拍，提示词仅作备选
- 提示词需包含：主体描述、场景/背景、光影、构图、禁止项
- 格式对标 GPT Image 2 Gallery No.57 (JSON-style) + No.59 (商业摄影)

### Step 5：动作参考需求分析 — 生成 action_poses[]（★ Asset-A 新增）

> 数据契约：`references/json-schemas.md` → Character JSON Schema → `action_poses[]`

**输入**：Phase 1 分镜表的"人物动作"字段 + "画面内容"字段
**处理逻辑**：
1. 遍历每个角色的每镜出场，提取动作描述
2. 将动作描述拆解为完整动作链：`start_pose → motion_process[3-5步] → end_pose`
3. 去重——同一角色在不同镜号中的相同动作只保留1条，合并 shot_ids
4. **★ 判定 action_complexity（Asset-C 新增）**：
   - `simple`：1-2 步 motion_process，单部位动作，无道具或简单接触
   - `moderate`：3-4 步，2-3 部位联动，有道具交互
   - `complex`：5+ 步，全身协调，含重心转移/发力链/多道具
5. 按动作复杂性判定 priority：涉及核心剧情/产品互动的动作为 P0；辅助动作为 P1
6. **★ 增强 reference_prompt_hint（Asset-C 新增）**——必须压缩进以下信息，使 storyboard-renderer 不改代码也能吃到更强的动作参考：
   - motion_process 的关键步（取中间 1-2 步）
   - body_mechanics.force_chain（如"肩→肘→腕链"）
   - prop_contact_points（如"五指全握瓶颈"）
   - timing_note（如"缓慢控制"）

**输出**：写入 `p2_assets.json → action_poses[]`

**必填字段阻断规则**：
- `id` / `character_id` / `shot_ids` / `start_pose` / `motion_process` / `end_pose` / `reference_prompt_hint` / `action_complexity` 缺失 → ⛔ BLOCK
- `action_name` 缺失 → 用 `id` 自动补，⚠️ WARN
- `priority` 缺失 → 默认 `P1`，⚠️ WARN
- `props_involved` 缺失 → 默认 `[]`，⚠️ WARN
- `action_goal` → 推荐填写，缺失不阻断
- `body_mechanics` → 分级阻断：simple→推荐（缺失不阻断）；moderate→⚠️ WARN；complex→⛔ BLOCK
- `prop_contact_points` / `timing_note` → 推荐填写，有道具交互或复杂动作时建议补充（缺失不阻断）

### Step 6：机位视角映射 — 生成 shot_angles[]（★ Asset-A 新增）

> 数据契约：`references/json-schemas.md` → Scene JSON Schema → `shot_angles[]`

**输入**：Phase 1 分镜表的"景别+运镜"字段 + "场景"字段 + 镜头语言规划表
**处理逻辑**：
1. 按场景分组，扫描该场景下所有镜号的景别和运镜信息
2. 归并相同机位——多个镜号共用同一视角时合并为1个 shot_angle，shot_ids 为数组
3. 为每个独特机位确定：`camera_position` / `view_direction` / `visible_elements[]`（≥3项，每项标注 locked）
4. 从场景设定中提取 `spatial_anchors[]`（≥3个）和 `scale_reference`
5. 锁定光影方案 `lighting_anchor`（source / direction / hex_dominant）
6. 标注 `background_lock_items[]`（≥3项）——此机位下不可变的元素
7. 若有产品植入：填写 `product_placement_zone`
8. 为每个机位生成 `reference_prompt_hint`（一句话空镜概括）

**输出**：写入 `p2_assets.json → shot_angles[]`

**必填字段阻断规则**：
- `id` / `scene_id` / `shot_ids` / `camera_position` / `view_direction` / `visible_elements[]` / `spatial_anchors[]` / `scale_reference` / `lighting_anchor` / `background_lock_items[]` / `reference_prompt_hint` 缺失 → ⛔ BLOCK
- `camera_position_zh` 缺失 → 用 `camera_position` 代替，⚠️ WARN
- `product_placement_zone` → 仅项目有产品时必填；无产品时省略

### Step 7：一致性种子词表

> 表格模板见 `references/json-schemas.md` → Seed Word Table Schema

汇总 CHAR + SCENE + LIGHT（+ PRODUCT）种子词。

**每个镜头提示词开头必须包含**：
1. 出场角色的 CHAR 种子词
2. 当前场景的 SCENE 种子词
3. 当前光线的 LIGHT 种子词

### ★ 自动输出：reinforcement_prompt 触发点映射表（v3.1新增）

在 seed_word 表输出后，自动计算每个角色的触发映射：

```
## reinforcement_prompt 触发点映射表

| 角色 | identity_reinforcement_trigger | 首次触发镜号 | 触发后追加内容 | 应用镜号范围 |
|------|:----:|:---------:|--------------|:----------:|
| CHAR_001 橘 | 3 | 镜03 | same orange tabby cat, same face, same amber eyes, same black bow tie | 镜04起 |
| CHAR_002 老友 | 2 | 镜02 | same grey tabby cat, same fluffy build, same hazel eyes | 镜03起 |

**应用规则**：
- 每角色出现次数达到 trigger 阈值后的下一镜开始追加
- 同一 seg 内有多个角色时，各自独立触发
- 触发后每镜 STYLE 段落末尾追加 reinforcement_prompt 文本
```

此表直接供 Phase 4 seedance-director 引用，避免手动遗漏。

### Step 8：一致性预检

**角色一致性**：
- [ ] 同角色跨场次发型发色是否一致
- [ ] 服装变化是否有 COSTUME 编号标注
- [ ] 标志性特征是否在每个镜头种子词中保留
- [ ] 角色体型描述是否前后矛盾

**场景一致性**：
- [ ] 同场景光线方向是否一致（不出现左→右跳变）
- [ ] 关键道具是否在每个同场景镜头中列出
- [ ] 空间布局是否前后矛盾
- [ ] 色温是否与时间设定匹配

**跨镜头连贯性**：
- [ ] 角色进入/离开场景是否有逻辑
- [ ] 时间线是否连贯（不出现早上→深夜→中午）
- [ ] 服装换装是否有剧情依据

**漂移预警检查**：
- [ ] 每个角色的 `identity_reinforcement_trigger` 是否已设定（默认 3）
- [ ] 超过阈值的镜头是否已追加 `reinforcement_prompt`
- [ ] hex 色值是否覆盖所有关键视觉元素
- [ ] `must_appear_every_shot` 是否列出 3 项以上不可变特征
- [ ] `drift_warning.drift_signs` 是否列出典型漂移信号

**Asset-A 数据契约检查（v0.2 保留）**：
- [ ] `action_poses[]` 已生成且非空，所有必填字段均已填写
- [ ] `shot_angles[]` 已生成且非空，所有必填字段均已填写
- [ ] `_data_contract_version` 已写入（v0.3 项目为 "0.3"；旧项目兼容 "0.2"）

**Asset Prompt Layers 检查（v0.3 新增）**：
- [ ] `asset_prompt_layers` 存在且 schema = "asset_prompt_layers_v1"
- [ ] 7 层顺序完整：STYLE_REFERENCE / EMPTY_SCENE_PLATE / CHARACTER_SHEET / PRODUCT_PROP_SHEET / ACTION_POSE_REFERENCE / SHOT_SPATIAL_REFERENCE_STUB / ARROW_STORYBOARD_REFERENCE_STUB
- [ ] `empty_scene_plates[]` 不含人物、动物、手、脸、动作、临时道具
- [ ] `character_sheet_prompts[]` background_policy = plain_or_simple_background_only
- [ ] `product_prop_sheet_prompts[]` 含 orthographic_prompt

**Object Lock 检查（v0.3 新增）**：
- [ ] 所有 `products[]` 都有对应的 `object_lock_blocks[]`
- [ ] 所有高风险硬质 `props[]` 都有对应的 `object_lock_blocks[]`
- [ ] `object_lock_blocks[].shots_used` 非空
- [ ] `object_lock_blocks[].negative_prompt` 包含基础防变形词
- [ ] `lock_id` 格式符合 `OBJECT_LOCK_{type}_{id}` 规则

**Layer 6/7 边界检查（v0.3 新增）**：
- [ ] `shot_spatial_reference_stubs[]` 仅含 stub 数据，不包含 Phase 3 最终产物
- [ ] `arrow_storyboard_reference_stubs[]` 仅含 stub 数据，不包含 Phase 3 最终产物
- [ ] `no_text_caption_policy = true`

**预检输出**：PASS / WARN(具体问题) / FAIL(必须修改)

> Step 8 预检完成后，将结果写入 `p2_assets.json → consistency_precheck`。G2-1 项对应角色 hex 锚定完整性、G2-2 对应 drift_threshold_shot、G2-3 对应 identity_reinforcement_trigger。

### Step 9：生成资产参考图提示词（★ Asset-B 新增）

> 模板定义见 `references/asset-prompt-templates.md`
> 输出文件：`p2_asset_prompts.md`

**输入**：
- `p2_assets.json`（action_poses / shot_angles / characters / scenes / props / products / 全部 hex 值）
- `project_index.json`（config.aspect_ratio，用作比例回退）
- config.json（style_exclusions，缺失时用内置最小禁止集）

**处理**：
1. 遍历 `shot_angles[]` → 渲染 P0 场景机位空景模板（标准版）
2. 遍历 `action_poses[]` → 渲染 P0 动作参考图模板（标准版）
3. 遍历 `characters[]` → 渲染 P1 角色参考板模板（每角色 1 张四合一参考板，标准版）
4. 遍历 `props[]` + `products[]` → 渲染 P2 道具参考图模板（标准版）
5. 汇总全部 hex 色值 → 渲染 P2 色彩板模板（标准版）
6. 按 @ImageN 编号规则组装，每段含 7 项元数据声明块
7. 写入 `p2_asset_prompts.md`

8. **★ 同步扩展 `p2_assets.json → image_map[]`**——生成 p2_asset_prompts.md 时，必须将全部 @ImageN 写入 image_map。每项含 `ref` / `priority` / `ref_type` / `asset_id` / `description`。ref_type 按模板类型映射：

| 模板类型 | ref_type |
|---------|---------|
| P0 场景机位空景 | `scene_angle` |
| P0 动作参考图 | `action_pose` |
| P1 角色参考板 | `character_sheet` |
| P2 道具参考 | `prop_reference`（props）或 `product_reference`（products） |
| P2 色彩板 | `color_palette` |

> image_map 必须覆盖 Asset-B 生成的全部 @ImageN，不只 P0 资产。

**@ImageN 编号规则**：1..A=场景空景, A+1..B=动作参考, B+1..C=角色参考板, C+1..D=道具参考, D+1=色彩板。详见 `asset-prompt-templates.md` 附录 A。

**写入 project_index**：
```json
{
  "files": {
    "p2_asset_prompts": "p2_asset_prompts.md"
  }
}
```

> `phases.p2.output_file` 保持 `p2_assets.json` 不变。`p2_asset_prompts.md` 通过 `files.p2_asset_prompts` 索引。

**简化版策略**：标准版为默认输出。若项目处于 rapid 模式或用户明确要求简化，使用简化版模板替换对应节。

**旧项目兼容**：若 `action_poses` / `shot_angles` 缺失（旧版 Fallback），从分镜文本推导简易模板，不输出 7 项元数据声明块，末尾追加 `[LEGACY]` 标记。

---

## Step 10：Asset Prompt Layers — 7 层资产提示图层（★ v4.3 · 数据契约 v0.3 新增）

> **目的**：将原有的单一"资产参考图提示词"升级为 7 层标准化基准流程，每层有明确依赖关系和禁用规则。
> **命名统一**：使用 `asset_prompt_layers`（非 `asset_layers[]`），杜绝命名混用。

### 10.1 层索引映射表

```json
{
  "asset_prompt_layers": {
    "schema": "asset_prompt_layers_v1",
    "layer_count": 7,
    "output_order": [
      "STYLE_REFERENCE",
      "EMPTY_SCENE_PLATE",
      "CHARACTER_SHEET",
      "PRODUCT_PROP_SHEET",
      "ACTION_POSE_REFERENCE",
      "SHOT_SPATIAL_REFERENCE_STUB",
      "ARROW_STORYBOARD_REFERENCE_STUB"
    ],
    "layer_dependency": {
      "STYLE_REFERENCE": [],
      "EMPTY_SCENE_PLATE": ["STYLE_REFERENCE"],
      "CHARACTER_SHEET": ["STYLE_REFERENCE"],
      "PRODUCT_PROP_SHEET": ["STYLE_REFERENCE"],
      "ACTION_POSE_REFERENCE": ["CHARACTER_SHEET", "PRODUCT_PROP_SHEET"],
      "SHOT_SPATIAL_REFERENCE_STUB": ["EMPTY_SCENE_PLATE", "CHARACTER_SHEET", "PRODUCT_PROP_SHEET", "ACTION_POSE_REFERENCE"],
      "ARROW_STORYBOARD_REFERENCE_STUB": ["SHOT_SPATIAL_REFERENCE_STUB"]
    }
  }
}
```

### 10.2 Layer 1：STYLE_REFERENCE — 风格基准图

**来源**：`p0_style_bible.json`
**依赖**：无

```json
{
  "layer": "STYLE_REFERENCE",
  "layer_order": 1,
  "style_bible_ref": "p0_style_bible.json",
  "prompt_en": "",
  "prompt_zh": "",
  "style_lock_block": "",
  "forbidden_styles": []
}
```

**规则**：
- 必须把用户风格参考拆成视觉特征，不允许只写作品名
- 必须引用 `style_lock_block`
- 必须继承 `forbidden_styles`
- 示例：`Puss in Boots 2 style` → `stylized cinematic 3D animation, painterly hand-painted texture, expressive animal proportions, strong rim lighting, warm amber palette`

### 10.3 Layer 2：EMPTY_SCENE_PLATE — 场景空镜图

**来源**：`scenes[]` + `lighting_specs[]` + `p0_style_bible.json`
**依赖**：`STYLE_REFERENCE`

```json
{
  "layer": "EMPTY_SCENE_PLATE",
  "layer_order": 2,
  "scene_id": "",
  "scene_seed": "",
  "prompt_en": "",
  "prompt_zh": "",
  "allowed_elements": {
    "environment_fixtures": [],
    "architecture": [],
    "permanent_furniture": [],
    "lighting_sources": []
  },
  "forbidden_elements": [
    "characters",
    "people",
    "humans",
    "animals",
    "hands",
    "faces",
    "temporary_action_props",
    "active_motion",
    "performance",
    "posing"
  ],
  "empty_plate_policy": "environment only, no characters, no bodies, no hands, no temporary action props"
}
```

**核心规则（空镜无人物）**：
- **禁止**：角色、人、动物、手、脸、背影、影子
- **禁止**：临时动作道具（正被拿着的摇壶、正在使用的量杯）
- **允许**：永久环境物件（吧台、酒架、固定灯、窗户、桌椅、招牌、壁炉）
- 必须明确区分 `environment_fixtures` 和 `temporary_action_props`
- 动物角色项目中 `animals` 必须加入 `forbidden_elements`（避免 AI 在空镜中插入动物角色）
- `empty_plate_policy` 作为明确的约束文本写入 prompt

### 10.4 Layer 3：CHARACTER_SHEET — 角色设定图

**来源**：`characters[]` + `p0_style_bible.json`
**依赖**：`STYLE_REFERENCE`

```json
{
  "layer": "CHARACTER_SHEET",
  "layer_order": 3,
  "character_id": "",
  "character_name": "",
  "prompt_en": "",
  "prompt_zh": "",
  "background_policy": "plain_or_simple_background_only",
  "required_views": ["front", "side", "back", "face_closeup", "hand_or_paw_detail"],
  "identity_anchors": [],
  "drift_warning": [],
  "forbidden_elements": [
    "complex_scene_background",
    "unrelated_props",
    "extra_characters",
    "human_hands_if_animal_character"
  ]
}
```

**规则**：
- 角色设定使用纯背景或简单背景，不污染正式场景
- 动物角色必须明确手/爪结构（猫爪不能生成人手）
- 角色设定图只锁定角色，不做正式分镜动作
- `identity_anchors` 继承自 Step 2 的 `visual_anchors`

### 10.5 Layer 4：PRODUCT_PROP_SHEET — 产品/道具设定图

**来源**：`products[]` + `props[]` + `p0_style_bible.json`
**依赖**：`STYLE_REFERENCE`

```json
{
  "layer": "PRODUCT_PROP_SHEET",
  "layer_order": 4,
  "asset_id": "",
  "asset_type": "product_or_prop",
  "asset_name": "",
  "prompt_en": "",
  "prompt_zh": "",
  "orthographic_prompt": "",
  "required_views": ["front", "side", "top", "scale_reference"],
  "material_description": "",
  "geometry_description": "",
  "label_text_policy": {
    "exact_label_required": false,
    "label_readability_priority": "shape_and_color_first",
    "fallback_visual_label": ""
  },
  "background_policy": "plain_neutral_background"
}
```

**规则**：
- 酒瓶、摇壶、量杯、杯子、产品包装等必须生成 `orthographic_prompt`（正交参考图提示词）
- 不要把产品/道具提前放入复杂场景
- 标签文字策略：若不是必须精确可读，优先锁定颜色、形状、版式和图形块
- 广告产品必须保留品牌视觉锚点，但要区分"精确文字"和"视觉标签布局"

### 10.6 Layer 5：ACTION_POSE_REFERENCE — 动作参考图

**来源**：`action_poses[]` + `characters[]` + `products[]` + `props[]` + `critical_prop_candidates`
**依赖**：`CHARACTER_SHEET` + `PRODUCT_PROP_SHEET`

```json
{
  "layer": "ACTION_POSE_REFERENCE",
  "layer_order": 5,
  "action_pose_id": "",
  "character_id": "",
  "shot_ids": [],
  "action_name": "",
  "prompt_en": "",
  "prompt_zh": "",
  "action_complexity": "simple_or_moderate_or_complex",
  "body_mechanics": "",
  "prop_contact_points": [],
  "timing_note": "",
  "background_policy": "plain_or_minimal_reference_background",
  "forbidden_elements": [
    "complex_scene_background",
    "unrelated_props",
    "extra_characters"
  ]
}
```

**规则**：
- 动作参考图不是最终场景图，重点是姿态、身体力学、手/爪与道具接触点
- 仅使用在 Layer 4 中已经定义过的道具
- 继承 `action_poses[].prop_contact_points` 写入 `prop_contact_points[]`

### 10.7 Layer 6：SHOT_SPATIAL_REFERENCE_STUB — 单镜空间参考 stub

**来源**：`shot_plan[]` + `shot_angles[]` + `scenes[]` + `characters[]` + `products[]` + `props[]` + `action_poses[]` + `object_lock_blocks[]`
**依赖**：`EMPTY_SCENE_PLATE` + `CHARACTER_SHEET` + `PRODUCT_PROP_SHEET` + `ACTION_POSE_REFERENCE`

```json
{
  "layer": "SHOT_SPATIAL_REFERENCE_STUB",
  "layer_order": 6,
  "shot_id": "",
  "prompt_stub_en": "",
  "prompt_stub_zh": "",
  "required_spatial_fields": [
    "foreground",
    "midground",
    "background",
    "barriers_or_occluders",
    "character_positions",
    "prop_positions",
    "left_right_relation",
    "depth_layers",
    "camera_position",
    "lens",
    "angle"
  ],
  "asset_locks_required": [],
  "deformation_guards_required": []
}
```

**⚠️ 重要边界**：Patch B 仅生成 stub（含数据结构和提示词片段），不生成最终 `p3_shot_spatial_references.json`。stub 必须提供所有必填字段的占位数据，使 Patch C 可以直接读取和执行。

**required_spatial_fields 验收标准**：List 中所有 11 个字段必须在 `prompt_stub` 中都有对应占位。

### 10.8 Layer 7：ARROW_STORYBOARD_REFERENCE_STUB — 箭头故事板参考 stub

**来源**：`shot_plan[]` + `action_poses[]` + `shot_spatial_reference_stubs[]` + `object_lock_blocks[]`
**依赖**：`SHOT_SPATIAL_REFERENCE_STUB`

```json
{
  "layer": "ARROW_STORYBOARD_REFERENCE_STUB",
  "layer_order": 7,
  "shot_id": "",
  "prompt_stub_en": "",
  "prompt_stub_zh": "",
  "panel_count_policy": "3_to_5_only",
  "no_text_caption_policy": true,
  "arrow_policy": {
    "keep_arrows": true,
    "arrow_style": "clean high-contrast blue arrows with white outline",
    "arrow_meaning": "object or body motion trajectory only",
    "forbidden_arrow_usage": [
      "UI annotation",
      "bottom caption",
      "shot number label",
      "explanatory text"
    ]
  },
  "consistency_required": [
    "same scene across panels",
    "same character identity across panels",
    "same prop geometry across panels",
    "same object_lock_ids across panels"
  ]
}
```

**⚠️ 重要边界**：Patch B 仅生成 stub，不生成最终 `p3_arrow_storyboards.json`。stub 必须确保所有 `consistency_required` 约束继承到 Patch C。

**no_text_caption_policy = true**：底部文字说明禁止进入图像提示词。箭头只表示运动轨迹，不表示 UI 说明。

### 10.9 写入规则

1. 所有 7 层 asset prompt 写入 `p2_assets.json`
2. 层索引 `asset_prompt_layers` 写入 `p2_assets.json` 根级
3. 各层的 `prompt_en` / `prompt_zh` 在确定输出层顺序后按 `output_order` 排列
4. Layer 1-5 的 prompt 为完整生图提示词
5. Layer 6-7 的 prompt 为 stub（`prompt_stub_en/zh`），后续 Patch 扩展为完整产物

---

## Step 11：Object Lock Blocks — 物体防变形锁定机制（★ v4.3 · 数据契约 v0.3 新增）

> **目的**：防止酒瓶、摇壶、量杯、杯子、产品包装等硬质物体在跨镜生成中发生变形。
> **生成位置**：Phase 2（scene-asset-judge 内）
> **消费位置**：Phase 3（单镜空间参考 + 故事板）、Phase 4（negative 注入）、Phase 5（防变形检查）

### 11.1 生成对象判定

必须为以下对象生成 `object_lock_blocks[]`：

| 来源 | 判定规则 |
|------|---------|
| `products[]` | 全部生成（默认所有产品需要几何稳定） |
| `props[]` | 按材质和用途判定：金属/玻璃/硬塑料/陶瓷/带标签容器 → 生成；布料/纸张/液体/食材 → 可选 |
| `critical_prop_candidates` | 匹配到 products/props 时强制生成 |
| `action_poses[].prop_contact_points` | 动作中接触的道具提高 risk_level |

**硬质高风险道具列表**：
酒瓶、饮料瓶、产品包装、摇壶、量杯、杯子、刀具、锅具、手机、盒子、金属器皿、玻璃器皿、带标签的容器

### 11.2 字段定义

```json
{
  "lock_id": "OBJECT_LOCK_PROP_001",
  "asset_id": "PROP_001",
  "asset_type": "prop_or_product",
  "asset_name": "",
  "risk_level": "low_or_medium_or_high",
  "fixed_geometry": "",
  "fixed_material": "",
  "fixed_scale": "",
  "color_hex": [],
  "label_text_policy": {
    "exact_label_required": false,
    "preserve_layout": true,
    "preserve_color_blocks": true,
    "text_legibility_priority": "low_medium_or_high",
    "fallback_if_text_unreadable": ""
  },
  "contact_points": [],
  "allowed_motion": [],
  "forbidden_deformation": [
    "no warping",
    "no melting",
    "no bending",
    "no extra handles",
    "no duplicate object",
    "no shape morphing"
  ],
  "persistence_rule": "",
  "negative_prompt": "",
  "shots_used": [],
  "source_fields": {
    "from_products": false,
    "from_props": false,
    "from_action_poses": [],
    "from_critical_prop_candidates": []
  },
  "confidence": "low_or_medium_or_high"
}
```

### 11.3 risk_level 推导

| 条件 | risk_level |
|------|:----------:|
| 该对象是 `products[]` 且为带标签容器 | `high` |
| 该对象是硬质 `props[]` 且出现在≥3 个镜号中 | `high` |
| 该对象出现在 `critical_prop_candidates` 中 | `high` |
| 该对象为硬质 props 且出现在 1-2 个镜号中 | `medium` |
| 该对象材质为易变形容器（金属/玻璃/硬塑料/陶瓷） | `medium` |
| 软质道具（布料/纸张）或被定义为非高风险 | `low` |

### 11.4 shots_used 自动推导

```python
shots_used = set()
# 来源1：从 action_poses[].shot_ids 反查
for pose in action_poses:
    if lock.asset_id in pose.get('props_involved', []):
        shots_used.update(pose.shot_ids)
# 来源2：从 shot_plan[] 扫描
for shot in shot_plan:
    if lock.asset_id in shot.get('props', []) or lock.asset_id in shot.get('products', []):
        shots_used.add(shot.shot_id)
# 来源3：从 products/props 引用关系
for product in products:
    if lock.asset_id == product.id:
        shots_used = all_shot_ids  # 产品可能出现在所有镜头中，保守标记
```

### 11.5 negative_prompt 生成规则

基础防变形词（所有 object lock 必须包含）：

```text
no warping, no melting, no bending, no duplicated object, no shape morphing, no asymmetric geometry
```

按物体类型追加：

| 类型 | 追加词 |
|------|--------|
| bottle | `no warped bottle, no changing bottle shape, no label drift` |
| glass (cup) | `no warped rim, no impossible refraction, no melted glass` |
| shaker | `no extra handles, no crushed metal, no twisted cap` |
| jigger | `no warped measuring cup, no oval rim distortion` |
| knife | `no bent blade, no changing blade length` |
| package | `no changing package silhouette, no label layout drift` |
| metal utensil | `no deformed metal, no irregular reflection, no bent surface` |

### 11.6 lock_id 稳定性规则

`lock_id` 必须稳定可复现，格式：`OBJECT_LOCK_{products|props}_{asset_id}`

```
OBJECT_LOCK_PRODUCT_001    → 产品 asset_id = PRODUCT_001
OBJECT_LOCK_PROP_001       → 道具 asset_id = PROP_001
```

不允许每次生成随机变化。

### 11.7 写入规则

- `object_lock_blocks[]` 写入 `p2_assets.json` 根级
- 按 `risk_level` 降序排列（high → medium → low）
- 同一 asset 只生成 1 条 object lock，多来源合并

| 问题 | 原因 | 解决方案 | 漂移预警 |
|------|------|---------|---------|
| 角色脸变 | 特征描述不具体 | 增加面部细节词，加强种子词 | drift_signs: ["face shape changes"] |
| 发型改变 | 发型描述权重不够 | 发型放种子词最前面 + hex 色值 | drift_signs: ["hair color shifts"] |
| 服装色变 | 颜色描述不精确 | 用 hex 色值替代模糊色名 | color_hex 强制注入 |
| 场景元素消失 | 关键元素未强调 | must_appear_every_shot 列出 | immutable_elements 标注 |
| 光线方向跳变 | 未指定光源方向 | 明确标注方位 | 不可变属性锁定 |
| 整体风格跳 | 风格词不一致 | 统一风格关键词组 | reinforcement_prompt 追加 |
| 第 3+ 镜角色漂移 | 种子词衰减 | 追加 reinforcement_prompt | identity_reinforcement_trigger=3 |
| 产品尺寸缩放 | 尺寸描述权重不够 | 每帧 3 次重复 + hex 色值标注 | must_appear_every_shot 标注尺寸 |

## 漂移缓解策略

| 镜头位置 | 策略 | 具体操作 |
|---------|------|---------|
| 第 1-N 镜 | 基础种子词 | 仅用 `seed_word` 锚定 |
| 第 (N+1) 镜起 | 强化锚定 | 自动追加 `reinforcement_prompt` |
| 第 (2N) 镜起 | 双重锚定 | 种子词 + 前一 Shot 最终帧描述作为 anchor |
| 检测到漂移 | 紧急修复 | hex 色值显式注入 + `must_appear_every_shot` 全部列出 |

## 特殊场景处理

### 无人物场景（产品广告）
- 跳过 Step 2（角色设定提取）
- 资产清单只保留：场景空镜头 + 产品图 + 道具
- 种子词只含 SCENE + LIGHT + PRODUCT

### 产品植入场景
- 产品作为特殊资产类型标注（PRODUCT）
- 产品图要求白底电商图或品牌官方图，不从 AI 生成
- 产品种子词格式：`[PRODUCT:NAME] ... consistent product appearance`

### 纯黑/纯色背景
- 场景设定 `environment.type = "solid_background"`
- 不需要场景空镜头资产
- 光线设定为 `studio lighting, [direction] key light`
- 种子词简写：`[SCENE:BLACK_BG] solid black background, studio lighting`

## References

- **JSON Schema 定义**：`references/json-schemas.md` — 角色/场景 JSON 模板、资产清单/种子词表模板、输出结构、使用示例
- **资产提示词模板**：`references/asset-prompt-templates.md` — 5 类资产参考图提示词模板（P0 场景空景 / P0 动作参考 / P1 角色参考板 / P2 道具参考 / P2 色彩板），每类含标准版+简化版+7项元数据声明块
- **光照与环境参数表**：`references/lighting-reference.md` — 光线时段速查、运镜术语、色温标注、氛围关键词、光线质量参数

## Setup

1. 读取 `config.json` 获取当前版本号和默认配置
2. `config.json` 中的偏好设置可在运行时动态覆写：
   - `output_format`：输出格式（默认 `"markdown"`）
   - `drift_threshold_shot`：漂移预警触发阈值（默认 `3`）
   - `language`：输出语言（默认 `"zh"`）
3. 所有 JSON Schema 定义位于 `references/json-schemas.md`，新增字段时必须同步更新该文件
4. 光线/时段/运镜参数变更时必须同步更新 `references/lighting-reference.md`

## Metrics

插件执行时可记录以下质量指标：

| 指标 | 说明 | 目标值 |
|------|------|--------|
| `character_count` | 提取的角色数 | 与剧本角色数一致 |
| `scene_count` | 提取的场景数 | 与剧本场次数一致 |
| `asset_count` | 生成的资产条数 | 每角色 ≥1 定妆照 + 每场景 ≥1 空镜头 |
| `seed_word_count` | 种子词条数 | ≥ 角色数 + 场景数 |
| `drift_risk_distribution` | 漂移风险分布 (low/medium/high) | low≥50%, high<10% |
| `hex_color_coverage` | hex 色值覆盖的视觉元素比例 | ≥80% |
| `consistency_precheck_pass_rate` | Step 8 预检 PASS 比例 | ≥90% |
| `immutable_traits_per_character` | 每角色不可变属性数 | ≥3 |
| `must_appear_items_per_entity` | 每实体 must_appear 项数 | ≥3 |
| `asset_prompts_count` | 生成的资产提示词段数（P0-P2 合计） | ≥ shot_angle 数 + action_pose 数 + 角色数 + 1 |
| `object_lock_count` | 生成的 object lock 块数 | ≥ products 数 + 高风险 props 数 |
| `asset_layers_complete` | 7 层 asset prompt layers 是否完整 | true |
| `empty_scene_plate_compliance` | 空镜无人物合规性 | true |
| `product_object_lock_coverage` | 产品 object lock 覆盖率 | 100% |
