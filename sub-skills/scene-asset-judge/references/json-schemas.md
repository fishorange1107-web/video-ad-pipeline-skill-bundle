# JSON Schema Reference — Scene Asset Judge

> 所有角色、场景、资产、种子词的 JSON 模板与示例。供 hub 中的 Step 2-5 步骤引用。

## 1. Character JSON Schema（角色视觉档案）

``json
{
  "character_id": "CHAR_001",
  "name": "角色名",
  "role_type": "主角/配角/群演",

  "appearance": {
    "age_range": "25-30",
    "gender": "female",
    "body_type": "slim",
    "skin_tone": "fair",
    "face_features": "large almond eyes, beauty mark near left eye",
    "hair_style": "long black wavy hair with side part"
  },

  "visual_anchors": {
    "immutable_traits": ["gender", "body_type", "hair_color", "eye_shape"],
    "color_hex": {
      "hair": "#1A1A2E",
      "skin": "#F5E6D3",
      "eyes": "#3D2B1F"
    },
    "must_appear_every_shot": ["long black wavy hair", "almond eyes", "beauty mark near left eye"],
    "identity_reinforcement_trigger": 3
  },

  "costumes": {
    "COSTUME_A": {
      "scenes": ["S01", "S02", "S03"],
      "description": "white blazer, black trousers, silver necklace",
      "prompt_fragment": "wearing white blazer and black trousers, silver necklace",
      "color_hex": {
        "blazer": "#F5F5F5",
        "trousers": "#1A1A1A",
        "necklace": "#C0C0C0"
      }
    },
    "COSTUME_B": {
      "scenes": ["S04", "S05"],
      "description": "burgundy cocktail dress, gold earrings",
      "prompt_fragment": "wearing burgundy cocktail dress, gold earrings",
      "color_hex": {
        "dress": "#722F37",
        "earrings": "#FFD700"
      }
    }
  },

  "signature_props": ["silver necklace", "black leather bag"],

  "personality_visual": "confident, composed, slight smile",

  "seed_word": "[CHAR:角色名] 28 year old Asian female, slim build, long black wavy hair with side part, large almond eyes, beauty mark near left eye, consistent appearance, same person, maintaining identity",

  "drift_warning": {
    "risk_level": "medium",
    "drift_signs": ["hair color shifts to brown", "eye shape changes", "beauty mark disappears"],
    "reinforcement_prompt": "same person, same face, consistent identity, maintaining exact appearance"
  },

  "action_poses": [
    {
      "id": "AP_001",
      "character_id": "CHAR_001",
      "shot_ids": ["01", "03"],
      "action_name": "倒咖啡",
      "priority": "P0",
      "start_pose": "右手自然垂放身侧，身体正面朝向吧台，目光平视前方",
      "motion_process": [
        "右手抬起至台面高度，五指张开",
        "扣住咖啡壶手柄，手腕内旋15°",
        "提起咖啡壶至杯口上方约10cm",
        "缓慢倾斜壶身，咖啡液注入杯中"
      ],
      "end_pose": "壶身归位台面，右手松开手柄，指尖轻触杯沿",
      "props_involved": ["PROP_001"],
      "reference_prompt_hint": "角色右手持咖啡壶悬停在杯口上方，壶身微倾——捕捉咖啡液刚接触杯底的瞬间",
      "action_goal": "为客人倒一杯热咖啡",
      "body_mechanics": {
        "primary": "右臂、右手腕",
        "secondary": "肩部微沉、左臂自然撑台面",
        "force_chain": "肩→肘→腕→指",
        "center_of_gravity": "轻微前移，左脚支撑"
      }
    }
  ]
}
```

### Character Schema 字段说明

| 字段 | 说明 | 必填 |
|------|------|------|
| `character_id` | 唯一角色编号（CHAR_XXX） | 是 |
| `name` | 角色名称 | 是 |
| `role_type` | 主角 / 配角 / 群演 | 是 |
| `appearance.age_range` | 年龄区间 | 是 |
| `appearance.gender` | 性别 | 是 |
| `appearance.body_type` | 体型描述 | 是 |
| `appearance.face_features` | 面部特征（英文描述） | 是 |
| `appearance.hair_style` | 发型描述（英文） | 是 |
| `visual_anchors.immutable_traits` | 不可变属性列表（跨场次永远不变） | 是 |
| `visual_anchors.color_hex` | 发色/肤色/瞳孔色 Hex 值 | 是 |
| `visual_anchors.must_appear_every_shot` | 每个镜头必须出现的 3+ 项特征 | 是 |
| `visual_anchors.identity_reinforcement_trigger` | 漂移阈值（默认 3） | 是 |
| `costumes` | 服装变化追踪（COSTUME_A/B/C） | 否（单服装可省略） |
| `costumes.<ID>.color_hex` | 每件服装的关键色 Hex | 是（如有服装） |
| `signature_props` | 标志性道具列表 | 否 |
| `personality_visual` | 气质/表情描述（英文） | 否 |
| `seed_word` | 角色一致性种子词（英文） | 是 |
| `drift_warning.risk_level` | 漂移风险等级：low / medium / high | 是 |
| `drift_warning.drift_signs` | 典型漂移信号列表 | 是 |
| `drift_warning.reinforcement_prompt` | 检测到漂移后的强化提示词 | 是 |
| `action_poses[].id` | 动作唯一标识（AP_XXX） | 是 |
| `action_poses[].character_id` | 关联角色编号 | 是 |
| `action_poses[].shot_ids` | 该动作出现的镜号数组 | 是 |
| `action_poses[].action_name` | 简短动作名（缺失时用 id 代替，WARN） | 否（自动补） |
| `action_poses[].priority` | P0=关键动作 / P1=次要动作（缺失默认 P1，WARN） | 否（默认 P1） |
| `action_poses[].start_pose` | 动作起始姿态描述 | 是 |
| `action_poses[].motion_process` | 动作步骤数组（3-5步，每步一个完整句子） | 是 |
| `action_poses[].end_pose` | 动作结束姿态描述 | 是 |
| `action_poses[].props_involved` | 涉及的道具 ID 数组（无道具时 []，缺失默认 []，WARN） | 否（默认 []） |
| `action_poses[].reference_prompt_hint` | 一句话生图提示概括 | 是 |
| `action_poses[].action_goal` | 动作目的/叙事意义（推荐） | 否 |
| `action_poses[].body_mechanics` | 身体联动描述。分级阻断：simple→推荐；moderate→⚠️ WARN；complex→⛔ BLOCK | 分级 |
| `action_poses[].action_complexity` | 动作复杂度：`simple` / `moderate` / `complex`（★ Asset-C 新增，必填） | 是 |
| `action_poses[].prop_contact_points` | 道具接触点 `[{prop_id, body_part, grip_type}]`（★ Asset-C 新增，推荐） | 否 |
| `action_poses[].timing_note` | 动作节奏描述（★ Asset-C 新增，推荐） | 否 |

**关键规则**：
- 服装按场次变化追踪，标注 COSTUME_A / COSTUME_B 编号
- seed_word 必须包含：性别 + 年龄 + 体型 + 发型 + 最显著面部特征 + 一致性锚定词
- 标志性道具跨场次保留
- `visual_anchors` 含不可变属性列表 + hex 色值 + 每帧必须出现的 3 项特征
- `identity_reinforcement_trigger` = 第 N 个镜头后，自动在提示词末尾追加 `reinforcement_prompt`（漂移预警阈值）
- `drift_warning` 标注该角色的典型漂移信号 + 强化提示词
- 服装颜色必须提供 hex 色值，避免 "burgundy" 等模糊描述导致色偏
- **action_poses**：每个角色至少 1 个关键动作。`start_pose` → `motion_process[3-5步]` → `end_pose` 构成完整动作链。`reference_prompt_hint` 描述参考图应捕捉的瞬间

---

## 2. Scene JSON Schema（场景视觉档案）

```json
{
  "scene_id": "SCENE_01",
  "scene_heading": "INT. COFFEE SHOP - DAY",
  "scene_number": 1,

  "environment": {
    "type": "interior",
    "category": "commercial/cafe",
    "location_en": "modern urban coffee shop",
    "spatial": {
      "size": "medium",
      "layout": "open with counter area and seating"
    },
    "key_elements": ["espresso bar", "wooden tables", "exposed brick wall", "pendant lights"],
    "background_elements": ["blurred customers", "menu board"]
  },

  "time": {
    "time_of_day": "morning",
    "season": "autumn",
    "weather": "overcast"
  },

  "lighting": {
    "type": "mixed",
    "natural_source": "diffused daylight from windows",
    "artificial_source": "warm pendant lights",
    "direction": "side lighting from right",
    "intensity": "medium soft",
    "color_temperature": "warm",
    "quality": "soft diffused"
  },

  "color_palette": {
    "dominant": "warm browns, cream",
    "accent": "forest green, copper",
    "hex": {
      "dominant_1": "#8B6914",
      "dominant_2": "#FFF8DC",
      "accent_1": "#228B22",
      "accent_2": "#B87333"
    }
  },

  "visual_anchors": {
    "immutable_elements": ["exposed brick wall", "pendant lights", "wooden tables"],
    "must_appear_every_shot": ["brick wall texture", "warm pendant light glow"],
    "identity_reinforcement_trigger": 3
  },

  "atmosphere": {
    "mood": "cozy, relaxed",
    "mood_keywords": ["warm", "inviting", "urban", "morning calm"]
  },

  "visual_prompt": "interior of modern urban coffee shop, morning soft light through large windows, warm pendant lighting, exposed brick wall, wooden tables, cozy inviting atmosphere, cinematic",

  "seed_word": "[SCENE:COFFEE_SHOP] modern coffee shop interior, warm lighting, brick walls, wooden furniture, morning atmosphere, consistent environment",

  "shot_angles": [
    {
      "id": "SA_001",
      "scene_id": "SCENE_01",
      "shot_ids": ["01", "03", "05"],
      "camera_position": "counter_front",
      "camera_position_zh": "吧台正面",
      "view_direction": "从吧台外正面看向吧台内侧，中景平视",
      "visible_elements": [
        {
          "name": "吧台面",
          "position": "画面下1/3，水平横贯",
          "state": "深色木质，表面有抛光反光",
          "locked": true
        },
        {
          "name": "意式咖啡机",
          "position": "画面中央偏左，吧台面上",
          "state": "银色不锈钢机身，蒸汽嘴悬停",
          "locked": true
        },
        {
          "name": "吊灯",
          "position": "画面上方，等间距排列",
          "state": "暖黄灯光，铜色灯罩",
          "locked": true
        }
      ],
      "spatial_anchors": [
        "吧台面边缘 = 画面底部向上约1/3处",
        "咖啡机底座 = 吧台面上，画面水平30%-50%",
        "吊灯最低点 = 画面顶部向下约1/5处"
      ],
      "scale_reference": "吧台面高度≈画面高度1/3，咖啡机高度≈吧台面到吊灯距离的1/3",
      "lighting_anchor": {
        "source": "吊灯(上方) + 窗入晨光(左上方)",
        "direction": "顶光为主，侧光为辅",
        "hex_dominant": "#d4940a"
      },
      "background_lock_items": [
        "吧台面的位置和高度",
        "咖啡机的位置",
        "吊灯的排列和高度",
        "外露砖墙的纹理"
      ],
      "reference_prompt_hint": "咖啡厅吧台正面空镜——前景吧台面横贯下1/3，中央偏左银色咖啡机，上方暖黄吊灯，背景外露砖墙，无人物"
    }
  ]
}
}
```

### Scene Schema 字段说明

| 字段 | 说明 | 必填 |
|------|------|------|
| `scene_id` | 唯一场景编号（SCENE_XX） | 是 |
| `scene_heading` | 场景标题行（INT./EXT. + 地点 + 时间） | 是 |
| `scene_number` | 场次序号 | 是 |
| `environment.type` | interior / exterior / solid_background | 是 |
| `environment.category` | 场景分类 | 否 |
| `environment.spatial` | 空间尺寸与布局 | 否 |
| `environment.key_elements` | 必须在画面中出现的关键元素 | 是 |
| `environment.background_elements` | 背景元素（可模糊） | 否 |
| `time` | 时段 / 季节 / 天气 | 是 |
| `lighting.type` | natural / artificial / mixed / studio | 是 |
| `lighting.direction` | 主光源方向（from left/right/above） | 是 |
| `lighting.intensity` | 光线强度 | 是 |
| `lighting.color_temperature` | 暖 / 中性 / 冷 | 是 |
| `lighting.quality` | 硬光 / 软光 / 柔光 | 是 |
| `color_palette.hex` | 场景主色调 Hex 值 | 是 |
| `visual_anchors.immutable_elements` | 场景不可变元素列表 | 是 |
| `visual_anchors.must_appear_every_shot` | 每镜头必须出现的场景特征 | 是 |
| `visual_anchors.identity_reinforcement_trigger` | 场景漂移阈值 | 是 |
| `atmosphere` | 氛围与情绪关键词 | 是 |
| `visual_prompt` | 完整场景视觉提示词（英文） | 是 |
| `seed_word` | 场景一致性种子词 | 是 |
| `shot_angles[].id` | 机位唯一标识（SA_XXX） | 是 |
| `shot_angles[].scene_id` | 关联场景编号 | 是 |
| `shot_angles[].shot_ids` | 使用此机位的镜号数组 | 是 |
| `shot_angles[].camera_position` | 机位英文标识 | 是 |
| `shot_angles[].camera_position_zh` | 机位中文名（缺失时用 camera_position 代替，WARN） | 否（自动补） |
| `shot_angles[].view_direction` | 视线方向描述 | 是 |
| `shot_angles[].visible_elements[]` | 可见元素数组（≥3项，每项含 name/position/state/locked） | 是 |
| `shot_angles[].spatial_anchors[]` | 空间锚点数组（≥3个） | 是 |
| `shot_angles[].scale_reference` | 尺度参照描述 | 是 |
| `shot_angles[].lighting_anchor` | 光源锚定（source/direction/hex_dominant） | 是 |
| `shot_angles[].background_lock_items[]` | 此机位不可变元素列表（≥3项） | 是 |
| `shot_angles[].reference_prompt_hint` | 一句话空镜提示概括 | 是 |
| `shot_angles[].product_placement_zone` | 产品植入区描述（仅项目含产品时必填） | 否（条件必填） |

**关键规则**：
- 光线必须标注方向（from left/right/above），同场景所有镜头保持一致
- key_elements 列出必须在画面中出现的道具
- seed_word 用于跨镜头场景一致性锚定
- **shot_angles**：每个场景至少 1 个机位。`visible_elements[]` 每项含 `locked` 标记（跨镜是否锁定）。`spatial_anchors[]` 用画面比例描述关键位置。`background_lock_items[]` 列出此机位下不可变元素

---

## 3. Asset List Table Schema（视觉资产清单）

### 表格模板

| 资产编号 | 资产类型 | 描述 | 用途 | 生成工具 | 优先级 |
|---------|---------|------|------|---------|--------|
| A001 | 角色定妆照 | CHAR_001 COSTUME_A 全身 | Seedance 参考图 | gpt-image | P0 |
| A002 | 角色定妆照 | CHAR_001 COSTUME_B 全身 | Seedance 参考图 | gpt-image | P0 |
| A003 | 场景空镜头 | SCENE_01 咖啡厅全景 | Seedance 参考帧 | gpt-image | P0 |
| A004 | 道具特写 | 银色项链 | 特写镜头 | gpt-image | P1 |
| A005 | 产品图 | FELIPEGARI 蓝色金酒 | 产品同框 | 拍摄/电商图 | P0 |

### 资产类型

- **角色定妆照** — 角色的全身/半身参考图，含服装变化
- **场景空镜头** — 无人物场景全景，作为 Seedance 一致性参考帧
- **道具特写** — 关键道具单独画面
- **产品图** — 品牌/产品白底电商图（非 AI 生成）
- **氛围参考** — 色调/光影风格参考板

### 优先级

- **P0**：必须先生成的锚定资产（角色定妆照 + 场景空镜头）
- **P1**：重要但可后补
- **P2**：锦上添花

---

## 4. Seed Word Table Schema（一致性种子词表）

### 表格模板

| ID | 类型 | 种子词 | 适用场次 |
|----|------|--------|---------|
| CHAR_001 | 角色 | [CHAR:SARAH] 28yo Asian female, slim, long black wavy hair... | S01-S05 |
| SCENE_01 | 场景 | [SCENE:COFFEE_SHOP] modern coffee shop interior, warm lighting... | S01-S02 |
| LIGHT_01 | 光线 | [LIGHT:CAFE_MORNING] mixed lighting, side light from right... | S01-S02 |
| PRODUCT_01 | 产品 | [PRODUCT:FELIPEGARI_GIN] blue glass bottle with gold label... | S01-S05 |

### 种子词类型

| 前缀 | 类型 | 示例 |
|------|------|------|
| `[CHAR:NAME]` | 角色一致性种子词 | `[CHAR:SARAH] 28yo Asian female...` |
| `[SCENE:NAME]` | 场景一致性种子词 | `[SCENE:COFFEE_SHOP] modern cafe...` |
| `[LIGHT:NAME]` | 光线一致性种子词 | `[LIGHT:CAFE_MORNING] mixed lighting...` |
| `[PRODUCT:NAME]` | 产品一致性种子词 | `[PRODUCT:GIN] blue bottle, gold label...` |

### 每个镜头提示词的开头必须包含

1. 出场角色的 CHAR 种子词
2. 当前场景的 SCENE 种子词
3. 当前光线的 LIGHT 种子词

---

## 5. Final Output Structure（最终输出结构）

7 大板块结构化输出：

```
━━━ 项目视觉档案 ━━━

一、项目元数据
   片名 / 总场次 / 总角色数 / 总资产数 / 风格基调

二、风格总设定
   画面风格 / 色彩体系 / 光影风格 / 参考影视作品

三、角色设定库
   JSON 角色档案 × N（含服装变化追踪 + hex 色值 + 种子词 + 漂移预警）

四、场景设定库
   JSON 场景档案 × N（含光线锚定 + hex 色值 + 种子词 + 漂移预警）

五、视觉资产清单
   资产需求表（编号/类型/描述/生成工具/优先级）

六、一致性种子词表
   CHAR + SCENE + LIGHT 种子词汇总
   + 一致性预检结果

七、漂移预警与缓解策略
   每个角色的漂移阈值 + 强化锚定点 + 漂移信号列表
   每个场景的漂移阈值 + 关键元素锚定
```

---

## 6. Usage Example JSON（场景设定示例）

纯黑背景产品广告场景（无人物）：

```json
{
  "scene_id": "SCENE_01",
  "scene_heading": "STUDIO. BLACK BACKGROUND - CONTINUOUS",
  "environment": {
    "type": "solid_background",
    "category": "studio/product",
    "background": "solid black, infinite void",
    "key_elements": ["cocktail glass", "ice", "lemon juice bottle", "stirring spoon"]
  },
  "lighting": {
    "type": "studio",
    "direction": "top-left key light, bottom-right fill",
    "intensity": "high contrast, dramatic",
    "color_temperature": "cool blue accent on product",
    "quality": "hard key, soft fill"
  },
  "seed_word": "[SCENE:BLACK_BG] solid black background, studio lighting, dramatic product photography, consistent void background"
}
```

---

## 7. p2_assets.json Top-Level Structure（Phase 2 产出文件顶层结构）

> v0.2 Asset-A 新增。`_data_contract_version` 用于下游校验兼容性。

```json
{
  "_pipeline_version": "4.2.5",
  "_data_contract_version": "0.2",
  "project": {
    "name": "项目名",
    "aspect_ratio": "9:16",
    "duration_s": 30,
    "platform": "douyin"
  },
  "characters": [ { "...Character JSON Schema..." } ],
  "scenes": [ { "...Scene JSON Schema..." } ],
  "products": [ { "...Product JSON..." } ],
  "props": [ { "...Prop JSON..." } ],
  "seed_words": {
    "char": [ { "id": "CHAR_001", "seed_word": "..." } ],
    "scene": [ { "id": "SCENE_01", "seed_word": "..." } ],
    "light": [ { "id": "LIGHT_01", "seed_word": "..." } ],
    "product": [ { "id": "PRODUCT_001", "seed_word": "..." } ]
  },
  "action_poses": [ { "...action_poses[] Schema..." } ],
  "shot_angles": [ { "...shot_angles[] Schema..." } ],
  "image_map": [
    {
      "ref": "@Image1",
      "priority": "P0",
      "ref_type": "scene_angle",
      "asset_id": "SA_001",
      "description": "吧台正面空景提示词"
    }
  ],
  "consistency_precheck": {
    "status": "PASS",
    "warnings": [],
    "checks": {}
  }
}
```

### 字段必填级别

| 字段 | 必填 | 说明 |
|------|:--:|------|
| `_pipeline_version` | ✅ | pipeline 版本号 |
| `_data_contract_version` | ✅ | 数据契约版本（"0.2"） |
| `characters[]` | ✅ | 角色数组 |
| `scenes[]` | ✅ | 场景数组 |
| `seed_words` | ✅ | 种子词表 |
| `action_poses[]` | ✅ | Asset-A 数据契约——动作参考数组 |
| `shot_angles[]` | ✅ | Asset-A 数据契约——机位视角数组 |
| `image_map[]` | ✅ | @ImageN 引用映射表 |
| `products[]` | ⚠️ | 有产品时必填 |
| `props[]` | ⚠️ | 有道具时必填 |
| `consistency_precheck` | ✅ | 一致性预检结果 |

### 兼容性规则

- `_data_contract_version < "0.2"` 或缺失 → 下游技能识别为旧版项目，触发 Fallback 推导
- `action_poses = []` （空数组） → WARN，不 BLOCK，下游用分镜文本推导
- `shot_angles = []` （空数组） → WARN，不 BLOCK，下游用分镜文本推导

---

## 8. Asset Prompt Output Structure（Asset-B 输出结构）

> 完整模板定义见 `references/asset-prompt-templates.md`。

### p2_asset_prompts.md 输出结构

按 @ImageN 分节，每节对应一张资产参考图提示词：

| 节 | @ImageN 范围 | 模板类型 | 数据来源 | 数量 |
|----|:----------:|---------|---------|:--:|
| P0 场景空景 | @Image1 ~ N₁ | scene_empty | shot_angles[] | = len(shot_angles) |
| P0 动作参考 | @ImageN₁+1 ~ N₂ | action_reference | action_poses[] | = len(action_poses) |
| P1 角色参考板 | @ImageN₂+1 ~ N₃ | character_sheet | characters[] | = len(characters) |
| P2 道具参考 | @ImageN₃+1 ~ N₄ | prop_reference | props[] + products[] | = 道具+产品数 |
| P2 色彩板 | @ImageN₄+1 | color_palette | 全部 hex 值 | 1 |

每节包含 7 项元数据声明块（用途/锁定项/可变项/禁止项/比例参照/背景策略/输出形态）+ 模板渲染正文。

### project_index 索引

```json
{
  "files": {
    "p2_asset_prompts": "p2_asset_prompts.md"
  }
}
```

`phases.p2.output_file` 保持 `p2_assets.json` 不变。

> **image_map 覆盖规则**：`p2_assets.json → image_map[]` 必须覆盖 Asset-B 生成的全部 @ImageN（P0-P2 所有模板类型），不只 P0 资产。ref_type 映射见 `asset-prompt-templates.md` 附录 A。
