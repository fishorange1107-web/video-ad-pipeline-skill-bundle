# Asset Prompt Templates — 资产参考图提示词模板

> Asset-B 模板库。每类含标准版 + 简化版 + 7 项元数据声明块。
> 消费 Asset-A 数据契约（action_poses[] / shot_angles[] / _data_contract_version: "0.2"）。
> 输出文件：`p2_asset_prompts.md`。

---

## 通用约定

### 输出规格

所有模板中的输出参数写为通用格式，不绑定特定工具：

```
aspect: {aspect_ratio}  ← 读取优先级: p2_assets.project → project_index.config → 默认 "9:16"
resolution_hint: 4K
不生图——此提示词为参考文本，如需生图请复制到对应工具
```

### aspect_ratio 读取优先级

1. `p2_assets.json → project.aspect_ratio`
2. `project_index.json → config.aspect_ratio`
3. 默认值 `"9:16"`

> 不读取用户技能目录下的 config.json。

### style_exclusions 读取

模板中的 `{style_exclusions}` 占位符读取自 `config.json → style_exclusions`。若不存在，使用内置最小禁止集：

```json
{
  "forbidden_styles": [],
  "forbidden_elements": ["unrelated text", "watermark", "extra annotations"]
}
```

> 禁止无关文字、水印、额外标注。不禁止产品本身锁定的标签、logo、包装印刷文字。

### 比例参照选择规则

| 资产类型 | 参照方式 |
|---------|---------|
| 场景 | 从 shot_angles.scale_reference 直接引用 |
| 角色 | 角色占每格画面高度 80%（P1 四合一参考板）或 60-70%（动作参考） |
| 瓶/罐/杯（≥5cm） | 画面参照线 + 标注实际高度 |
| 小件（<5cm） | 网格背景 + 标注尺寸 |
| 扁平物品 | 网格背景 + 标注长宽 |
| 未知尺寸 | 标注 "约 {预估}" |

---

## 模板 1：P0 场景机位空景

### 数据来源

| 模板字段 | 来源 | 来源字段 |
|---------|------|---------|
| 机位标识 | shot_angles[i] | `camera_position` / `camera_position_zh` / `view_direction` / `shot_ids` |
| 可见元素 | shot_angles[i] | `visible_elements[].name` / `position` / `state` / `locked` |
| 空间锚点 | shot_angles[i] | `spatial_anchors[]` |
| 光影 | shot_angles[i] | `lighting_anchor.source` / `direction` / `hex_dominant` |
| 比例参照 | shot_angles[i] | `scale_reference` |
| 产品植入区 | shot_angles[i] | `product_placement_zone`（有产品时） |
| 背景锁定 | shot_angles[i] | `background_lock_items[]` |

### 字段 Fallback

| 缺失字段 | Fallback |
|---------|---------|
| `product_placement_zone` | 省略【产品植入区】段 |
| `scale_reference` | "画面比例参照——主体元素占画面约 1/3 高度" |

### 标准版

```markdown
## @Image{N} — P0 · 场景机位空景：{camera_position_zh}

| 用途 | 为机位 {camera_position_zh} 提供纯背景透视参考。供 Phase 3 BACKGROUND VIEW 和角色/道具放置的环境一致性约束 |
| 锁定 | {background_lock_items 逐条列出}；{spatial_anchors 的空间位置}；{lighting_anchor.source} 的方向和色温 |
| 可变 | 大气效果浓度(雾/尘埃)；环境光微调(在锁定色温范围内)；表面反光强度 |
| 禁止 | 任何角色(人物/动物/拟人)；产品(PRODUCT)；运镜标注/字幕；{style_exclusions} |
| 比例 | {scale_reference} |
| 背景 | 纯场景空镜——不含角色/产品/动作。背景类型由 scene environment.type 决定 |
| 输出 | aspect: {aspect_ratio}, resolution_hint: 4K, 生图提示词文本 |

【机位】
- 标识: {camera_position} / {camera_position_zh}
- 视线: {view_direction}
- 镜号: {shot_ids}

【可见元素】
{逐条: name — position — state (locked)}

【空间锚点】
{spatial_anchors 逐条}

【产品植入区】
{product_placement_zone} ← 有产品时显示；无产品时省略整段

【光影】
- 光源: {lighting_anchor.source}
- 方向: {lighting_anchor.direction}
- 主色调: {lighting_anchor.hex_dominant}

【EN】
Reference image for camera {camera_position}. {view_direction} (English).
Visible: {visible_elements 英文简述}. Lighting: {lighting_anchor 英文}.
No characters, no products. {style_exclusions.forbidden_styles} excluded.
```

### 简化版

```markdown
## @Image{N} · P0 场景机位空景：{camera_position_zh}

用途: 纯背景透视参考 | 锁定: {background_lock_items 前3项} | 禁止: 角色/产品/{style_exclusions}

【机位】{camera_position_zh}, {view_direction} → 镜号 {shot_ids}
【元素】{visible_elements 前3项简述}
【锚点】{spatial_anchors 前2项}
【光影】{lighting_anchor.source}, {lighting_anchor.direction}, {lighting_anchor.hex_dominant}
【产品区】{product_placement_zone 简述} ← 有产品时
【EN】Ref: {camera_position}. {visible_elements 英文3词}. No characters.
```

---

## 模板 2：P0 动作参考图

### 数据来源

| 模板字段 | 来源 | 来源字段 |
|---------|------|---------|
| 动作标识 | action_poses[j] | `id` / `action_name` / `shot_ids` |
| 动作过程 | action_poses[j] | `start_pose` / `motion_process[]` / `end_pose` |
| 身体联动 | action_poses[j] | `body_mechanics`（推荐，可能缺失） |
| 涉及道具 | action_poses[j] | `props_involved[]` |
| 角色锚定 | characters[char_id] | `seed_word` / `visual_anchors.must_appear_every_shot` / `color_hex` |
| 背景简化 | 对应 shot_angle | `spatial_anchors` 前 2 项 + `lighting_anchor` |

### 字段 Fallback

| 缺失字段 | Fallback |
|---------|---------|
| `body_mechanics` | 省略【身体联动】段；景别从 action_name 推导（含"挥/扫/跳"→全景，"握/持/倒"→中近景，"指/按/捏"→特写） |
| `props_involved = []` | 不填道具信息 |

### 标准版

```markdown
## @Image{N} — P0 · 动作参考图：{action_name}

| 用途 | 动作姿态参考——{action_name} 的关键瞬间。供 Phase 3 REF_PROMPT 使用，Phase 4 间接受益 |
| 锁定 | 角色({character_id} visual_anchors)；start_pose: {start_pose}；end_pose: {end_pose}；道具: {props_involved} |
| 可变 | 表情微调(在角色锚定范围内)；背景简化程度 |
| 禁止 | 角色身份漂移；道具替换/消失；动作方向反转；新增角色；{style_exclusions} |
| 比例 | 角色全身占画面 60-70% 高度。道具与手部比例以身体联动为参照 |
| 背景 | 简化场景——保留对应 shot_angle 的 spatial_anchors 前 2 项 + 主光源，其余模糊/纯色。目的：聚焦动作姿态 |
| 输出 | aspect: {aspect_ratio}, resolution_hint: 4K, 生图提示词文本 |

【动作】
- ID: {id}
- 角色: {character_id}
- 镜号: {shot_ids}

【过程】
- 起始: {start_pose}
{逐条 motion_process}
- 结束: {end_pose}

【身体联动】
- 主发力: {body_mechanics.primary}
- 辅助: {body_mechanics.secondary}
- 发力链: {body_mechanics.force_chain}
← body_mechanics 缺失时省略整个【身体联动】段

【构图】
- 景别: {由动作范围自动判定}
- 焦点: {body_mechanics.primary 部位，缺失时用 action_name 推导}
- 构图: 主体居中，动作方向留呼吸空间

【背景简化】
- 保留: {spatial_anchors 前 2 项}
- 光影: {lighting_anchor.source}, {lighting_anchor.hex_dominant}

【EN】
Action pose reference: {action_name}. {seed_word}.
{motion_process 核心一步英文}. Simplified bg. {lighting_anchor 英文}.
```

### 简化版

```markdown
## @Image{N} · P0 动作参考图：{action_name}

用途: 动作姿态参考 | 锁定: {character_id}+{start_pose[:40]} | 禁止: 角色漂移/{style_exclusions}

【动作】{id}: {start_pose} → {motion_process 2-3步简写} → {end_pose}
【景别】{自动判定}，主体居中
【背景】简化——{spatial_anchors[0]} + {lighting_anchor.hex_dominant} 光
【EN】Action: {action_name}. {character_id} {motion_process 英文简}. Simplified bg.
```

---

## 模板 3：P1 角色参考板

### 输出颗粒度

每个角色输出 **1 张四合一参考板**（不拆成 4 张独立图）：

```
┌──────────┬──────────┐
│  正面站立  │  侧面站立  │
│  (FRONT)  │  (SIDE)  │
├──────────┼──────────┤
│  背面站立  │ 场景姿态   │
│  (BACK)   │(IN-SCENE)│
└──────────┴──────────┘
```

用户如需独立图，模板末尾标注 `[EXPANDABLE] 可按需拆分为 4 张独立图`。

### 数据来源

| 模板字段 | 来源 | 来源字段 |
|---------|------|---------|
| 角色身份 | characters[char_id] | `character_id` / `name` / `seed_word` |
| 外貌 | characters[char_id] | `appearance` |
| hex 色值 | characters[char_id] | `visual_anchors.color_hex` + `costumes.color_hex` |
| 不可变特征 | characters[char_id] | `visual_anchors.must_appear_every_shot` |
| 标志性道具 | characters[char_id] | `signature_props` |
| 场景姿态 | action_poses[] | 该角色第一个 P0 动作的 `end_pose` |
| 背景简化 | 该角色主场 shot_angle | `spatial_anchors[0:1]` + `lighting_anchor` |

### 标准版

```markdown
## @Image{N} — P1 · 角色参考板：{character_name}

| 用途 | 角色身份锚定参考板——四合一布局(正面/侧面/背面/场景姿态)。供 Phase 3 角色一致性检查参考，Phase 4 间接受益 |
| 锁定 | {must_appear_every_shot 前 4 项}；hex: {color_hex 全部}；配饰: {signature_props}。四格角色身份完全一致 |
| 可变 | 四格排列顺序(默认左上正/右上侧/左下背/右下场景)；场景姿态格的背景简化度 |
| 禁止 | 四格身份不一致；服装/发色/体型漂移；配饰增删；{style_exclusions} |
| 比例 | 四格等大正方形，角色占每格画面高度 80%，头顶留白 10%，脚底留白 10%。场景姿态格中道具以手部为参照 |
| 背景 | 正/侧/背三格: 纯白 #FFFFFF，无阴影/地平面。场景姿态格: 简化——{spatial_anchors[0]} + {lighting_anchor.hex_dominant} 光 |
| 输出 | 四合一参考板，aspect: {aspect_ratio} |

【角色】{character_id} / {character_name}
【锁定特征】
- 发型: {hair_style}，色号 {color_hex.hair}
- 面部: {face_features}，瞳色 {color_hex.eyes}，肤色 {color_hex.skin}
- 体型: {body_type}
- 服装: {costumes.COSTUME_A.description}，色号 {costumes.COSTUME_A.color_hex 全部}
- 配饰: {signature_props}

【四格布局】
左上·正面: 全身正面站立，双手自然垂放，脸部正对镜头，表情中性。背景纯白 #FFFFFF。
右上·侧面: 全身侧立(右侧面向镜头)，双臂自然。背景纯白 #FFFFFF。
左下·背面: 全身背立。背景纯白 #FFFFFF。
右下·场景: {第一个 P0 action_pose 的 end_pose}。简化背景——保留 {spatial_anchors[0]}，{lighting_anchor.source}光({lighting_anchor.hex_dominant})。

【EN】
Character reference sheet: {seed_word}.
2×2 grid: top-left=front view, top-right=side profile, bottom-left=back view, bottom-right={end_pose 英文简} in simplified scene.
Front/side/back on pure white #FFFFFF, no shadows. Scene cell: {spatial_anchors[0] 英文} + {lighting_anchor 英文}.
All 4 cells: exact same character identity. {style_exclusions.forbidden_styles} excluded.
```

### 简化版

```markdown
## @Image{N} · P1 角色参考板：{character_name}

用途: 四合一身份锚定 | 锁定: {must_appear_every_shot 前 3 项} + {color_hex 前 3 项} | 禁止: 四格不一致/{style_exclusions}

【四格】2×2: 正面(纯白) | 侧面(纯白) | 背面(纯白) | 场景({end_pose[:40]}，{lighting_anchor.hex_dominant}光简化背景)
【EN】{seed_word} 2×2 ref sheet: front/side/back on white #FFFFFF, in-scene({end_pose 英文简}). Same identity.
```

---

## 模板 4：P2 道具参考图

### 数据来源

| 模板字段 | 来源 | 来源字段 |
|---------|------|---------|
| 道具身份 | props[i] / products[j] | `prop_id/product_id` / `name` / `hex` / `material` |
| 尺寸 | products[j] | `dimensions`（推荐） |
| 标签文字 | props[i] / products[j] | 如有标签/logo/包装印刷内容，作为锁定项保留 |

### 字段 Fallback

| 缺失字段 | Fallback |
|---------|---------|
| `dimensions` | 标注 "约 {预估尺寸}"；比例参照回退 `relative_to_frame` |

### 标准版

```markdown
## @Image{N} — P2 · 道具参考：{prop_name}

| 用途 | 道具独立参考——{prop_name}的外观/材质/尺寸。供 Phase 3/4 道具在场景中正确放置和比例锚定 |
| 锁定 | 外形；材质({material})；hex({hex})；尺寸({dimensions})；标签/logo/包装文字(如有) |
| 可变 | 排列角度 ±15°；光照柔化程度 |
| 禁止 | 角色/手部出镜；场景背景；外观变更；新增道具；无关文字/水印/额外标注；错误文字；{style_exclusions} |
| 比例 | {按资产类型选——瓶类→参照线+高度，小件→网格，扁平→尺寸标注} |
| 背景 | 中性灰 #808080，俯拍 flat lay(90°)，仅极淡接触阴影(opacity: 10%) |
| 输出 | 一段 flat lay 提示词，aspect: {aspect_ratio} |

【道具】
- ID: {prop_id} / {product_id}
- 名称: {name}
- 材质: {material}
- 关键色: {hex}
- 尺寸: {dimensions} ← 缺失时 "约 {预估}"
- 标签/logo: {如有——"保留瓶身金色标签文字 'BRAND NAME'"} ← 含印刷内容时追加

【EN】
Flat lay product shot of {name}, {material}. {dimensions}. {比例参照 英文}.
Top-down 90°, soft even lighting 5500K. Neutral gray #808080 background.
{如有标签: "Retain existing label text and logo as-is."}
Minimal contact shadow only. No hands, no scene, no unrelated text/watermarks.
```

### 简化版

```markdown
## @Image{N} · P2 道具参考：{prop_name}

用途: 独立道具参考 | 锁定: {hex}, {dimensions} | 禁止: 角色/场景/无关文字

【道具】{name}, {material}, {dimensions}
【参照】{按资产类型选}
【EN】Flat lay {name}({material},{dimensions}). Neutral gray #808080. Top-down 90°.
```

---

## 模板 5：P2 色彩板

### 数据来源

| 模板字段 | 来源 | 来源字段 |
|---------|------|---------|
| 角色色值 | characters[] | `visual_anchors.color_hex` + `costumes.color_hex` |
| 场景色值 | scenes[] | `color_palette.hex` |
| 光影色值 | shot_angles[] | `lighting_anchor.hex_dominant` |
| 产品色值 | products[] | `hex` |
| 道具色值 | props[] | `hex` |

### 标准版

```markdown
## @Image{N} — P2 · 色彩板：{project_name}

| 用途 | 统一色板参考——{N} 个 hex 色值锚定。供 Phase 3/4 跨镜色彩一致性参考 |
| 锁定 | hex 序列；排列顺序；{N} 个颜色 |
| 可变 | 布局方向(横向/纵向/网格) |
| 禁止 | 渐变(纯色块)；色块上文字/标注；阴影/立体效果；{style_exclusions} |
| 比例 | 等大正方形色块，间距 = 色块边长 1/4 |
| 背景 | 纯白 #FFFFFF |
| 输出 | 色板提示词 + hex 汇总，aspect: {aspect_ratio} |

【色板】
{逐类别列出 hex 值}
角色:
- {name} 毛色: {hex}
- {name} 瞳色: {hex}
- {name} 服装: {hex}
场景:
- 主色调 1: {hex}
- 主色调 2: {hex}
光影:
- 主光源: {hex_dominant}
产品:
- {name}: {hex}
道具:
- {name}: {hex}

【EN】
Clean color palette: {N} equal solid squares, single row, pure white #FFFFFF bg.
Colors (L→R): {hex序列，空格分隔}.
No gradients, no text on squares, no shadows. Flat design.
```

### 简化版

```markdown
## @Image{N} · P2 色彩板：{project_name}

用途: 统一色板 | 锁定: {N}色 hex 序列 | 禁止: 渐变/文字/阴影

【色板】{逐色 hex: #xxx → #xxx → ...}
【EN】{N} solid squares: {hex序列}. White bg. No gradients.
```

---

## 附录 A：p2_asset_prompts.md 输出结构

```
# 项目资产提示词：{project_name}

> 生成时间: {timestamp}
> 数据契约: _data_contract_version = "0.2"
> @ImageN 映射: 见 p2_assets.json → image_map[]

---

## @Image1 — P0 · 场景机位空景：{camera_position_zh}
{7项元数据 + 模板正文}

## @Image2 — P0 · 场景机位空景：{camera_position_zh}
...

---

## @Image{N} — P0 · 动作参考图：{action_name}
...

---

## @Image{M} — P1 · 角色参考板：{character_name}
...

---

## @Image{K} — P2 · 道具参考：{prop_name}
...

---

## @Image{L} — P2 · 色彩板：{project_name}
...
```

### @ImageN 编号分配

| 序号范围 | 模板类型 | ref_type | 数量 |
|:--------:|---------|---------|:--:|
| 1..A | P0 场景空景 | scene_angle | len(shot_angles) |
| A+1..B | P0 动作参考 | action_pose | len(action_poses) |
| B+1..C | P1 角色参考板 | character | len(characters) |
| C+1..D | P2 道具参考 | prop | len(props)+len(products) |
| D+1 | P2 色彩板 | color_script | 1 |

### project_index 索引

```json
{
  "files": {
    "p2_asset_prompts": "p2_asset_prompts.md"
  },
  "phases": {
    "p2": {
      "output_file": "p2_assets.json"
    }
  }
}
```

> `phases.p2.output_file` 保持 `p2_assets.json`，不做修改。`p2_asset_prompts.md` 通过 `files.p2_asset_prompts` 索引。

### image_map 同步规则

`p2_asset_prompts.md` 的每个 @ImageN **必须**在 `p2_assets.json → image_map[]` 中有对应条目。ref_type 映射：

| @ImageN 范围 | ref_type |
|:-----------:|---------|
| P0 场景空景 | `scene_angle` |
| P0 动作参考 | `action_pose` |
| P1 角色参考板 | `character_sheet` |
| P2 道具(props) | `prop_reference` |
| P2 道具(products) | `product_reference` |
| P2 色彩板 | `color_palette` |

> 生成 p2_asset_prompts.md 时同步扩展 image_map，确保 image_map.length = @ImageN 总数。
