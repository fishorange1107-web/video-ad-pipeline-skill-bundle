---
name: seedance-director
description: "Seedance 2.0 智能分镜导演 v6.0。输入分镜表 → 判定6类场景（含边界解析规则） → 填入自包含模板 → 5大增模块块注入 → 生成时自检 → 输出双语正向+负面提示词。v6.0 全模板继承 Style Bible / Spatial Reference / Object Lock / Duration Buffer / Negative Protection。"
agent_created: true
version: "6.0.0"
---

# Seedance 2.0 — 智能分镜导演 v6.0

> **v6.0 更新**：全模板注入 5 大增模块块（STYLE_LOCK_BLOCK / SPATIAL_REFERENCE_BLOCK / OBJECT_LOCK_BLOCK / DURATION_BUFFER_BLOCK / NEGATIVE_PROTECTION_BLOCK），继承 Patch A-D 能力。保持 A-F 路由不变。

输入分镜 → 判类型 → 填模板 → 出提示词。

---

## 层1 · 决策

### Quick Start

```
给我分镜：镜号/景别/动作/情绪值/节拍/时长 → 自动判定 A~F → 输出完整提示词
```

### 路由决策树

```
★ 先行判断：画面是否含文字/卡片内容？
  └─ 是 → F. Card
  └─ 否 → 继续判断画面上最大的视觉元素：
      ├─ 场景本身         → A. Atmosphere
      ├─ 产品/道具        → B. Product
      ├─ 角色的脸         → C. Emotion
      ├─ 角色的身体       → D. Action
      └─ 未知/门外/即将揭示 → E. Suspense
```

> **F类重构说明（v5.6）**：F类不是"画面上最大的东西"，而是"唯一的内容类型（文字）"。
> 将文字判断前置，避免与视觉类（A-E）混淆。

### 判定矩阵

| 类型 | 景别 | 动作 | 节拍 | 情绪 | 运镜 | 镜头数 |
|------|------|------|:--:|:--:|------|:--:|
| A | 中景/全景 | 静止/微动 | 信息/缓冲 | ≤4 | 推/拉/摇 | 1 |
| B | 特写/微距 | 操作/展示 | 仪式 | 5-7 | 固定/俯拍 | 1 |
| C | 近景/极特 | 微表情 | 情绪高潮 | ≥7 | 固定/慢推 | 1 |
| D | 中景 | 姿态变化 | 缓冲 | 4-6 | 跟拍/拉远 | 1 |
| E | 中景→POV | 警觉/揭示 | 悬念/反转 | 6-8 | 甩摇+推 | 2 |
| F | 固定 | 无 | 信息收束 | 3-5 | 无 | — |

### ★ 边界解析规则（v5.7 新增）

> 当两个类型的判定条件重叠时，按以下优先级解析。F 类始终最先判断。

| 重叠区间 | 类型 A | 类型 B | 优先级 | 理由 |
|---------|:--:|:--:|:--:|------|
| 情绪值=4, 景别=中景 | A (Atmosphere) | D (Action) | **A > D** | 低情绪更接近氛围而非动作 |
| 情绪值=7, 景别=近景 | C (Emotion) | D (Action) | **C > D** | 高情绪+近景=表情优先于动作 |
| 情绪值=6, 景别=中景 | D (Action) | A (Atmosphere) | **D > A** | 中情绪+中景有动作可能性 |

**通用解析规则**：
1. **F 类最先判断** — 含文字/卡片内容 → F，不继续判断 A-E
2. **情绪值优先于景别** — 情绪≥7 → C或D（近景→C，中景→D）；情绪≤4 → A或D（中景或全景→A，有姿态变化→D）
3. **景别优先于动作** — 特写/近景 → C 或 B（产品→B，表情→C）；全景 → A
4. **边界处按上表解析** — 上表未覆盖的组合，按「画面上最大的视觉元素」原则手动判断

### 输出格式

```json
{"segment":"A","type":"Atmosphere","positive_en":"...","positive_zh":"...","negative_en":"...","negative_zh":"..."}
```

---


---

## 层1.9 · 五大增模块块（v6.0 新增）

> 所有 A-F 模板在生成提示词时，必须在对应位置注入以下 5 个块。这些块从 segment-storyboard 传递的段数据中读取。

### 块①：STYLE_LOCK_BLOCK

注入位置：正向提示词 STYLE 段开头。

来源：`segment.style_injection`

```text
STYLE_LOCK_BLOCK:
Use the exact project style signature:
{style_lock_block}

Main style: {main_style}
Render medium: {render_medium}
Shape language: {shape_language}
Forbidden styles: {forbidden_styles}

Do not drift into any forbidden style. Keep the same render medium, lighting logic, color palette, and shape language throughout the entire shot.
```

中文：

```text
风格锁定：
严格保持项目统一风格：{style_lock_block}
主风格：{main_style}
渲染介质：{render_medium}
造型语言：{shape_language}
禁止风格：{forbidden_styles}
整段视频不得漂移到任何禁止风格，必须保持相同的渲染介质、光影逻辑、色彩倾向和造型语言。
```

### 块②：SPATIAL_REFERENCE_BLOCK

注入位置：正向提示词 ENVIRONMENT / SPATIAL 段。

来源：`segment.spatial_reference`

```text
SPATIAL_REFERENCE_BLOCK:
Camera: {shot_size}, {angle}, {lens}, {camera_position}, {camera_height}, {camera_motion}
Foreground: {foreground items}
Midground: {midground items}
Background: {background items}
Barriers / occluders: {barriers_or_occluders}
Character positions: {character_positions}
Prop positions: {prop_positions}
Left-right relation: {left_right_relation}
Depth layers: {depth_layers}
```

规则：
- 不使用绝对像素坐标
- 使用 left third / center / right third、foreground / midground / background、behind counter、on tabletop
- 人物间有隔断必须明确标注“bar counter separates Character A and B”

### 块③：OBJECT_LOCK_BLOCK

注入位置：正向提示词末尾（在 ACTION 或 PROP 段之后）。

来源：`segment.object_locks_applied` + `segment.spatial_reference.deformation_guards`

**双模式支持**：根据 segment 特征自动选择 `full` 或 `compact` 格式。

#### 普通完整格式（full mode）

适用条件：单镜段 或 object_locks_applied ≤ 2 个。

```text
OBJECT_LOCK_BLOCK:
Locked objects in this shot:
{object_locks_applied}

For each locked object, preserve:
- fixed geometry, fixed material, fixed scale
- label layout / color blocks if applicable
- allowed motion only
- contact points if applicable

Deformation guards:
{deformation_guards}

The object may move only according to the described action. It must not morph, melt, bend, duplicate, grow extra handles, or change silhouette.
```

中文：

```text
物体锁定：
本镜头中的锁定物体：{object_locks_applied}
必须保持每个物体的固定几何形状、固定材质、固定比例、标签布局/色块、允许运动方式和接触点。
防变形要求：{deformation_guards}
物体只能按照动作描述运动，不能变形、融化、弯曲、复制、长出多余把手或改变轮廓。
```

#### 压缩格式（compact mode）

适用条件（满足任一即启用）：
- segment 包含多个 shot（multi-shot segment）
- object_locks_applied 数量 ≥ 3
- positive_en 预计长度 > 240 words
- segment.duration_policy.generation_duration_sec ≥ 10 且动作链复杂

```text
OBJECT_LOCK_BLOCK_COMPACT:
Locked objects: {lock_id + asset_name + risk_level}
Preserve each locked object's silhouette, material, scale, label layout, and allowed motion.
Critical deformation guards: {deduplicated top 3-5 guards}
Do not warp, melt, bend, duplicate, morph, or change asymmetric geometry.
```

中文：

```text
物体锁定压缩版：
锁定物体：{lock_id + asset_name + risk_level}
保持每个锁定物体的轮廓、材质、比例、标签布局和允许运动方式。
关键防变形要求：{去重后的 3-5 条核心规则}
禁止扭曲、融化、弯曲、复制、变形或出现不对称几何。
```

**注**：即使使用压缩格式，object lock 的 `negative_prompt` 仍完整进入 NEGATIVE 段。ADG-2/ADG-4 仍通过 NEGATIVE 段追溯，不会因压缩而降级。`object_lock_block_mode` 字段在 `p4_prompts.json` 中记录为 `"full"` 或 `"compact"`。

### 块④：DURATION_BUFFER_BLOCK

注入位置：正向提示词 CAMERA 段末尾。

来源：`segment.duration_policy`

```text
DURATION_BUFFER_BLOCK:
Narrative duration: {narrative_duration_sec}s
Generation duration: {generation_duration_sec}s
Editorial handle: {editorial_handle_sec}s
Pacing: include a clear beginning pose, main action process, and short settling moment at the end. Do not rush the action. Do not cut before the object or character state is readable.
```

中文：

```text
时长与剪辑余量：
叙事所需时长：{narrative_duration_sec}s
实际生成时长：{generation_duration_sec}s
剪辑余量：{editorial_handle_sec}s
节奏要求：动作必须包含起势、过程和收势，不能过快完成，不要在物体或人物状态尚未清楚时提前结束。
```

注意：`p4_prompts.json` 的实际段长必须使用 `generation_duration_sec`；detailed ≥5s / rapid ≥8s / max ≤15s。

### 块⑤：NEGATIVE_PROTECTION_BLOCK

注入位置：NEGATIVE 段末尾（追加在现有负面词之后）。

来源：style_bible.forbidden_styles + object_lock_blocks[].negative_prompt + spatial_reference.negative_prompt + 旧版 antislop

```text
NEGATIVE_PROTECTION_BLOCK:
{style_forbidden_negative}
{object_lock_negative_prompt}
{spatial_reference_negative_prompt}
{existing_template_negative_prompt}
```

基础必含（所有段）：

```text
no style drift, no forbidden render medium, no object deformation, no warping, no melting, no bending, no duplicated object, no shape morphing, no asymmetric geometry, no layout drift, no character identity drift
```

动物角色追加：

```text
no human hands, no human fingers, no human-like palms, preserve animal paws or claws
```

> **触发时机**：读取分镜表时，逐行解析第15字段"续接策略"JSON。
> 第15字段由 Phase 1 (script-to-storyboard) 生成，包含续接类型及参数。

### 第15字段 JSON Schema（6个固定顶层key）

| Key | 类型 | 说明 |
|-----|------|------|
| `continuation_type` | 枚举字符串 | `none` / `split_bridge` / `one_take` / `indivisible_long_take` / `static_hold` |
| `first_frame_reference_required` | 布尔 | `true` = 需要用上一段尾帧作首帧参考；`false` = 不需要 |
| `split_reason` | 字符串 | 拆分原因（split_bridge 时必填） |
| `tail_frame` | 字符串 | 尾帧钩子点描述（非 none 时必填） |
| `next_first_frame` | 字符串 | 下一段首帧参考需求（split_bridge 时必填） |
| `continue` | 对象 | 延续要素，含5个固定子key：`char_pos`/`action_dir`/`lighting`/`composition`/`scene_anchor` |

### 读取逻辑

| continuation_type | first_frame_reference_required | seedance-director 行为 |
|-----------------|-----------------------------|----------------------------|
| `none` | — | 无需续接，按正常流程生成当前段提示词 |
| `split_bridge` | `true` | **必须使用首帧参考规则**（见下方"首帧参考规则"） |
| `one_take` | `false` | 一镜到底，不需要尾帧参考；提示词中标注"一镜到底" |
| `indivisible_long_take` | `false` | 不可拆长镜头，不需要尾帧参考；提示词中标注"不可拆长镜头" |
| `static_hold` | `false` | 静态定格，不需要尾帧参考；提示词中标注"静态定格" |

### 首帧参考规则（当 continuation_type = "split_bridge" 且 first_frame_reference_required = true 时强制应用）

> **⚠️ 硬约束：首帧参考规则必须写入提示词 `[0-Ns]` 段的开头部分，不得省略或延迟到后续段落。**

> **⚠️ seedance-director 不负责生成图片**：本技能只输出"上一段尾帧需高清放大并作为本段首帧参考图上传"的使用说明，提示词中写入参考规则，由用户/外部流程完成尾帧图生成和上传。

### CONTINUATION_BRIDGE_BLOCK（统一渲染块，v5.9 新增）

> **定义**：所有 A-F 模板在输出正向提示词时，必须在 `[0-Ns]` 段开头位置渲染此块。
> **渲染规则**：
> - 若 `continuation_type = "split_bridge"` 且 `first_frame_reference_required = true` → 块内容 = 下方双语首帧参考规则
> - 其他情况 → 块内容 = 空（不输出任何内容）

**CONTINUATION_BRIDGE_BLOCK 内容模板**（当条件满足时填入）：

```
[EN] The segment starts from a hi-res zoomed-in frame of the previous segment's tail frame.
Maintain character position = {continue.char_pos}
Maintain action direction = {continue.action_dir}
Maintain lighting = {continue.lighting}
Maintain composition = {continue.composition}
Maintain scene anchor = {continue.scene_anchor}
Continue the unfinished action from tail frame: {tail_frame} → {next_first_frame}

[ZH] 本段开头承接上一段尾帧高清放大图。
保持人物位置 = {continue.char_pos}
保持动作方向 = {continue.action_dir}
保持光影 = {continue.lighting}
保持构图 = {continue.composition}
保持场景锚点 = {continue.scene_anchor}
继续尾帧未完成动作：{tail_frame} → {next_first_frame}
```

> **输出说明**（写入正向提示词末尾，不在 `[0-Ns]` 段内）：
> `NOTE: The previous segment's tail frame must be exported as a hi-res image and uploaded as the first frame reference for this segment.`
> `注意：上一段尾帧需高清导出并作为本段首帧参考图上传。`

> **原理**：观众看到"将发未发"的尾帧，会自动脑补"接下来会发生什么"。首帧必须承接尾帧的"将发未发"瞬间，实现无缝续接。

---
## 层2 · 模板（6类自包含）

> **⚠️ 全模板通用：第15字段续接策略判断 + CONTINUATION_BRIDGE_BLOCK 渲染（v5.9 新增）**
> 每个模板生成前，必须先读取当前段第15字段"续接策略"JSON。
> 所有 A-F 模板在输出正向提示词时，必须在 `[0-Ns]` 段开头位置渲染 **CONTINUATION_BRIDGE_BLOCK**（定义见层1.5）。
> CONTINUATION_BRIDGE_BLOCK 渲染规则：若 `continuation_type = "split_bridge"` 且 `first_frame_reference_required = true` → 填入双语首帧参考规则；否则 → 块为空。

### A. Atmosphere

> 无核心动作，氛围即内容。 **铁律：运镜主导。** **时长：4≤N≤15**

```
FORMAT: [N]s / 1 [camera]

{STYLE_LOCK_BLOCK}

SUBJECT:      [CHAR种子词, 仅保留毛色+眼睛+灯光3个hex]
ENVIRONMENT:  [SCENE种子词 + 3硬质物件]
{SPATIAL_REFERENCE_BLOCK}
LIGHTING:     [光源+位置+色温+hex, 大气散射, 光的行为]
MOOD:         [1句话情绪]
CAMERA:       [单一运镜], {DURATION_BUFFER_BLOCK}秒, no cuts, no zoom, 浅景深. [量化推速]
              ⛔ 禁用焦距参数（85mm/50mm/f1.8等——视频模型不识别）
STYLE:        ［写实电影摄影, 暖调胶片感, Arri Alexa质感］
{STYLE_LOCK_BLOCK 中文}

{OBJECT_LOCK_BLOCK}

[0-Ns]        {CONTINUATION_BRIDGE_BLOCK}[画面+运镜, 微动作≤1个]
              ★ 微动作必须有行为动机
[Ns-end]      [画面+运镜]
SFX:          [环境音+关键音效]

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no cartoon, no human, no text, no camera shake, no jump cuts
```

> ⚠️ **A类 Camera 语义冲突防范（v5.4新增）**
> 
> 当 Camera 字段声明"一镜到底/no cuts"同时又写"推近→后拉/摇镜"时：
> - **问题**：Seedance/Kling 将"一镜到底 / one shot"倾向理解为 static camera，与运镜推拉指令冲突，运镜可能被弱化或忽略
> - **✅ 约定措辞**：`Single continuous smooth take: PUSH IN from [X] → smooth natural PULL BACK to [Y]`
> - **❌ 禁用措辞**：`no cuts, no zoom, no movement` 与推拉写在同一段
> - 运镜路径必须用衔接词串联（"推近→顺滑过渡→后拉"），杜绝"切"/"切换到"等硬切换词

### B. Product

> 产品/道具占60%+。 **铁律：只写动作+运镜+时长，不重复产品外观。** **时长：4≤N≤15**

```
FORMAT: [N]s / 1 [camera]
{CONTINUATION_BRIDGE_BLOCK}

{STYLE_LOCK_BLOCK}

PRODUCT:      [PRODUCT种子词, hex, 2特征]
ENVIRONMENT:  [台面材质, 背景虚化]
{SPATIAL_REFERENCE_BLOCK}
SPATIAL:      [瓶位置, 杯位置, 倒酒角度]
ACTION:       [意图+结果, 禁用角度/圈数]
              ★ 动作需有触发原因（例：倒入杯中 → 因重力产生涟漪，而非无因果的位移）
ICE:          [透明度, 气泡, 边缘微融]
LIGHTING:     [反光方向+色温]
CAMERA:       [量化俯拍角度], [慢动作倍率], {DURATION_BUFFER_BLOCK}秒
SFX:          [ASMR音效, 结束渐隐时长]

{OBJECT_LOCK_BLOCK}

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no logo distortion, no label blur, no shape warp, no duplicate, no fake reflections
```

### C. Emotion

> 角色面部占60%+，情绪≥7。
> **铁律① 不写精确时间。铁律② SUBJECT必须完整CHAR种子词。** **时长：4≤N≤15**
> ⛔ **铁律③：C类不适用于POV镜头。** 分镜表中运镜标注为"第一人称POV/主观视角"时强制走E类。

```
FORMAT: [N]s / 1 [camera]
{CONTINUATION_BRIDGE_BLOCK}

{STYLE_LOCK_BLOCK}

SUBJECT:      [CHAR完整=毛色+品种+体型+肉垫+围裙, +状态="睁圆→缓眯"]
              ⚠️ 如果当前镜头涉及"无主体→主体可见"的景别变化，
              不得单写CHAR种子词——应用时间段标签分段描述
ENVIRONMENT:  [深暗虚化, 酒架暖琥珀散景]
{SPATIAL_REFERENCE_BLOCK}
LIGHTING:     [打光方向+质感+hex]
MOOD:         [1词情绪]
CAMERA:       平视, {DURATION_BUFFER_BLOCK}秒, locked focus, no camera movement, 浅景深
              ⛔ 禁用焦距参数（50mm/f2.0等——视频模型不识别）
STYLE:        写实电影摄影, 暖调胶片感
{STYLE_LOCK_BLOCK 中文}
SFX:          [情绪音效+时间点]
reinforcement_prompt: [当角色出场 ≥ identity_reinforcement_trigger 时自动追加]

{OBJECT_LOCK_BLOCK}

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no face drift, no eye deformation, no plastic texture, no cartoon, no human, no text, stable frame
```

### ★ C+ 情绪蒙太奇技法（v5.2新增 · 情绪值≥7时自动弹出）

> ★ C类克制场景增强（v5.6新增 · 适用于宫殿/朝堂/等待/对峙类场景）
>
> 这类场景人物不需要大动作，要靠**微弱生命反应**来增加真实感：
> - 眼神停顿 > 表情变化
> - 手指收紧 > 肢体位移
> - 呼吸起伏带衣袖 > 主动表演
> - 发丝/发饰轻微晃动 > 肢体大动作
>
> 克制场景提示词末尾统一追加：
> `人物不是完全静止，有自然眨眼、轻微呼吸、眼神短暂停顿、手指细小动作，整体动作克制自然，不夸张表演。`

> ⚠️ 情绪值≥7触发C+时，reinforcement_prompt 从角色第3次出场起自动追加（遵守 identity_reinforcement_trigger 阈值）。

根据分镜表的情绪值和环境描述，推荐以下3种蒙太奇手法的其中一种：

```
├─ 推荐算法：
│
├─ 如果环境元素丰富 → 推荐「客观对应物」
│   核心：不用人物表情，用环境投射情绪
│   例："枯萎的盆栽" + "窗外大雨" + "背对镜头" = 失落写满屏幕
│   提示词：Heavy rain on window, withered plant on table, cold blue-gray palette
│
├─ 如果前后镜头情绪反差大 → 推荐「库里肖夫对比」
│   核心：极动接极静，大喜接大悲
│   例：A镜=狂欢派对 → B镜=蜷缩角落
│   提示词：[0-3s] warm neon, dancing, confetti → [3-6s] cold tile, absolute silence
│
└─ 如果当前为静态镜头 → 推荐「视觉聚焦」
    核心：用极致微距特写放大情绪
    例：不是"他在忍耐"，而是"双手攥紧裤料，指关节发白"
    提示词：Macro shot of hands clenching fabric, knuckles white, slight trembling
```

> 选中一种技法后，直接注入到对应段落的提示词中替换或补充 MOOD 描述。

### D. Action

> 角色全身/大半身，姿态变化。 **铁律：动作=意图+结果+行为动机。** **时长：4≤N≤15**
> **多角色规则**：角色≥2时，LIGHTING 从 ENVIRONMENT 拆为独立字段，每 SHOT 各自标注光源方向+色温+hex，防止跨角色光影混乱。

```
FORMAT: [N]s / 1 [camera]
{CONTINUATION_BRIDGE_BLOCK}

{STYLE_LOCK_BLOCK}

SUBJECT:      [CHAR种子词+姿态, 闭眼="眼睑轻合"]
ENVIRONMENT:  [场景背景, 明确空间]
{SPATIAL_REFERENCE_BLOCK}
ACTION:       ★ 根据 action_complexity 选子模式（Asset-C 新增）：
              ├─ simple:    [意图+结果]，≤2 子句
              ├─ moderate:  [起始→过程→结束]，3-4 子句
              └─ complex:   [起始→预备→发力过程→结束]，5+ 子句
              ★ 行为动机链（必填）：触发原因 → 连续变化 → 生命反应
              ★ 身体力学（有 body_mechanics 时追加）
              ★ 节奏（有 timing_note 时追加）
PROP:         [关键道具+材质细节]
LIGHTING:     [延续光, 色温, hex]（多角色时每 SHOT 独立标注光源方向）
MOOD:         [1词情绪]
CAMERA:       [运镜], {DURATION_BUFFER_BLOCK}秒, [量化速度/距离], [机位高度+角度]
SFX:          [动作音]

{OBJECT_LOCK_BLOCK}

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no floating, no jitter, no camera shake, no cartoon, no human, no text
```

### E. Suspense

> 悬念/反转/光变/POV。 **铁律：双光源拆开，CSLV协议。** **时长：4≤N≤15**
> **E类 = 全流水线唯一原生支持POV的模板。** 分镜表中"第一人称POV/主观视角"强制路由至此。

```
FORMAT: [N]s / 2 shots, POV shift
{CONTINUATION_BRIDGE_BLOCK}

{STYLE_LOCK_BLOCK}

SHOT 1 [0-N1s] — 建立POV主体身份
SUBJECT:      [CHAR完整+警觉姿态]
              ⚠️ 此段必须锚定POV主体（谁在看），不可省略。
CONTEXT:      [前序镜头状态衔接]
ENVIRONMENT:  [场景空间]
{SPATIAL_REFERENCE_BLOCK}
CAMERA:       固定中景, {DURATION_BUFFER_BLOCK}秒 → [量化甩摇速度]
              ★ 此段建立警觉反应（眼神/身体微僵），为SHOT 2的POV揭示铺垫

SHOT 2 [N1-Ns] — POV执行
PERSPECTIVE:  [角色]第一视角, [机位高度]
TARGET:       [门/物体, 门外光源类型+可见内容]
LIGHTING:     暖室内[色温+hex] vs 冷室外[色温+hex], 地板冷暖交界线
CAMERA:       POV缓推, [N2]秒, 定格 → [渐黑方式+时长]
SFX:          骤停+嘎吱+猫叫+死寂 → [心跳时间点] → 渐黑

{OBJECT_LOCK_BLOCK}

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no human visible, no messy lighting, no camera shake, no jump cuts
```

### F. Card

> 片尾卡片/文字/LOGO，无角色。静态平面设计。
> **注**：F.Card 为静态卡片类型，SPATIAL_REFERENCE_BLOCK 和 DURATION_BUFFER_BLOCK 可走显式豁免（explicit exemption）——卡片无空间布局需求，静态展示无需剪辑余量；STYLE_LOCK_BLOCK / OBJECT_LOCK_BLOCK / NEGATIVE_PROTECTION_BLOCK 正常注入。

```
FORMAT:       static, [画幅], 竖版3:4
{CONTINUATION_BRIDGE_BLOCK}

{STYLE_LOCK_BLOCK}

BACKGROUND:   深棕至黑渐变(#1A0F0A→#0D0705), 轻微纹理
CARD:         [材质+底色+hex], 边缘轻微不规则磨损, 模拟手工裁切
TYPOGRAPHY:   24pt标题→16pt副标题→14pt配方→12pt步骤→11pt底部
CONTENT:      [排版层级 顶部→标题→副标题→配方→步骤→底部→logo]
DECORATION:   [小型插画装饰]
SYMBOLS:      ⚠️ ■ → 以文字形式出现, AI符号渲染不稳定
STYLE:        干净扁平, 边缘做旧但整体整洁, 无摄影元素
{STYLE_LOCK_BLOCK 中文}

SPATIAL_REFERENCE_BLOCK: [exempt — static title card, no spatial layout required]
DURATION_BUFFER_BLOCK: [exempt — static hold, design has fixed timing]

{OBJECT_LOCK_BLOCK}

NEGATIVE: {NEGATIVE_PROTECTION_BLOCK} no photographic elements, no 3D, no glossy, no text artifacts, no QR code
```

---

## 层2.5 · 生成时自检（v5.8 新增）

> 每段提示词生成后立即执行。FAIL 段重试最多 2 次，不重跑整个 Phase 4。

对应当前段执行以下 7 项检查（对应 prompt-quality-checklist ①-⑦）：

| # | 检查项 | 规则 | 级别 |
|---|--------|------|:--:|
| ① | 日夜景标注 | 第一分句含 day/night/dusk/golden hour/overcast noon 等具体时段词；纯黑/纯色背景且无自然光源 → 可豁免 | ⛔ |
| ② | 主体描述 | SUBJECT 段含具体服装/外貌描述，非模糊概括 | ⛔ |
| ③ | 空间坐标 | ENVIRONMENT 段含 ≥3 个硬质物件具体名称+位置 | ⛔ |
| ④ | 光源方向 | LIGHTING 段含具体方向（left at 45° / overhead 等），非"自然光""柔光""好光线" | ⛔ |
| ⑤ | 接触阴影 | 有人物/物体在平面上时，含地面阴影描述 | ⛔ |
| ⑥ | 质感统一 | 无矛盾材质词；无 smooth/flawless/perfect/retouched 等美颜词 | ⛔ |
| ⑦ | 首帧参考规则 | 若第15字段 continuation_type="split_bridge" 且 first_frame_reference_required=true，提示词 [0-Ns] 段必须含双语首帧参考规则（EN+ZH）及 continue 五要素 | ⛔ |

**重试规则**：
1. 当前段自检全部 PASS → 正常输出该段，继续生成下一段
2. 当前段自检 FAIL → 输出修复建议 + 发出「重新生成该段」指令（最多 2 次）
3. 该段 2 次重试后仍 FAIL → 暂停，展示该段问题给用户，不继续生成后续段
4. 其余段不受影响（仅重试当前段，不重跑整个 Phase 4）

> **beta 能力边界**：只做检测 + 修复建议 + 当前段重生成指令。不承诺独立自动修复引擎。修复由 seedance-director 模板规则重新执行该段生成。

**与 Phase 5.2 的关系**：
- 生成时自检覆盖单段基础格式（①-⑦），防低级遗漏
- Phase 5.2 终检覆盖全量 13 项（含跨段一致性⑬），做最终把关

---

## 层3 · 参考（按需加载）

### 动作安全规则

| ❌ | ✅ | 原因 |
|------|------|------|
| `tilts to 45°` | `bottle tips forward` | 角度=崩 |
| `stirs 3 circles` | `stirs steadily` | 圈数=崩 |
| `eyes widen split-second then close` | `eyes widen, then ease shut` | 速度反转=扭曲 |
| `head whips right` | `head turns — camera whip-pans` | 快动作=运镜承担 |
| `cat paw grips bottle` | `liquid cascades over ice` | 结果替代执行 |

### ★ 多角色时间段标签规则（v5.2新增）

当分镜表中角色数量 ≥ 2 时，自动将提示词从"流水账"格式转为时间段标签格式：

```
❌ 流水账写法（多角色失控）：
"左边的男人在喝咖啡，同时右边的女人在跳舞，接着男人站起来鼓掌"

✅ 时间段标签写法（每个角色独立时间轴）：
[0-3秒] 左侧区域，[CHAR:男]黑色西装坐在椅子上喝咖啡；
         右侧区域，[CHAR:女]红裙正在开心地跳舞
[4-8秒] [CHAR:女]舞蹈动作保持不变；
         [CHAR:男]放下咖啡杯，站起身来开始鼓掌

检查规则：
├─ 每个角色是否有独立的时间段？
├─ 每个时间段内是否有且只有一个核心动作？
├─ 时间段之间是否有逻辑承接（同时/然后/因为→所以）？
└─ 肢体数量约束是否标注了时间窗口？

> ⚠️ **肢体约束时间窗口（v5.4新增）**
> 
> 当 Camera 有景别变化（特写→中景 / 推→拉）时，肢体数量约束**必须标注时间窗口**，禁止全程绝对量词：
> - ❌ `ONLY 2 front PAWS visible`（全程绝对化→推近阶段无爪时 AI 困惑）
> - ✅ `After pull-back: ONLY 2 front PAWS visible on bar edge`
> - ✅ `Throughout close-up: ONLY 1 front PAW visible reaching`（全程景别不变时可保留）
```

### 铁律

| # | 铁律 | 违反 |
|:--:|------|------|
| 1 | 1提示=1镜头+1动作+1运镜 | 多动作→半秒模糊 |
| 2 | 不保护=模型不保护 | 无负面→卡通化/漂移 |
| 3 | 不跨功能区摇镜 | 摇镜跨功能区域→同一角色被识别为两人 <!-- 调酒实验室 2026-05 --> |
| 4 | **A类 Camera 语义自洽**：一镜到底时若写推拉/摇镜，需用 `single continuous smooth take: 推→过渡→拉` 措辞，禁用 `no movement` + 推拉互斥对 | AI 将"一镜到底"理解为 static camera，矛盾指令运镜失效 |
| 5 | **D类 行为动机链必填**：Action 字段必须包含触发原因+连续变化+生命反应，无动机=摆拍 | 动作无原因=像摆拍 |
| 6 | **C类克制场景必加生命反应**：宫殿/等待/对峙类场景，末尾统一追加微弱生命反应描述 | 无生命反应=雕塑感 |

**铁律 3 修复：** match-on-action 硬切——动作最高点切，两段固定机位+CSLV，瓶轨迹高度一致作为跨镜锚点。

### 完整 Gotchas

> 详见 `references/gotchas.md`

### 新增 Gotchas (v5.9.1)

<!-- 2026-05-24 全链路复盘发现 -->
- **行为动机链硬截断 → Action 字段截半句**：Phase 4 模板填充时，若对「行为动机链」字段使用 `[:100]` 硬截断，可能在中文字符中间切断（如「关」→原文是「关注意」）。修复：使用智能断句——在句号 `。` / 分号 `；` / 逗号 `，` 边界处截断，确保截断点落在一个完整语义单元之后。若字段 ≤ 120 字且无需截断，直接保留全文。
- **A/F型镜头 SUBJECT 缺少 CHAR_001 锚定**：Atmosphere / Card 类型模板的 SUBJECT 段若只写 `black cat silhouette` 而未绑定 `CHAR_001`，会导致 Phase 5 PQC「②主体描述」判定 FAIL。修复：A/F 型镜头即使仅出现剪影/侧影，也必须在 SUBJECT 段保留 `CHAR_001` 种子词前缀（如 `CHAR_001 black short-haired cat, only silhouette visible behind misted glass`）。注：silhouette 不意味着省略角色锚定——剪影也是同一角色。
- **C/E型镜头「画面描述」用作环境描述时过长→描述压缩**：Phase 4 模板填入环境描述时若直接用全文画面描述，可能超长导致提示词臃肿。修复：环境描述优先使用 `p2_assets.json → scenes.scene_seed`；若不存在场景种子词，从画面描述提取前 2 句（至第一个句号）作为环境锚定。

### References

- `references/scene-router.md` — 橘猫酒馆9镜路由验证
- `references/7-element-formula.md` — SSCP/CSLV协议
- `references/appendix-camera-language.md` — 运镜速查
- [awesome-seedance-2-prompt](https://github.com/MartiniArt/awesome-seedance-2-prompt) — 17生产案例
- 负面词库已内置于 prompt-quality-checklist antislop 检测，无需外部引用

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v5.9.1 | 2026-05-24 | ★P0微调：行为动机链智能断句（替代硬截断）+ A/F型SUBJECT强制CHAR_001锚定 + C/E型环境描述截取规则；全链路复盘验证通过 |
| v5.9.0 | 2026-05-24 | ★新增第15字段续接策略读取（层1.5）+ 首帧参考规则双语注入模板 + 自检项⑦（阻断级） |
| v5.8.1 | 2026-05-23 | ★P0微调：① 纯黑/纯色背景豁免 + ①④⑥ 举例扩充（overcast noon / 柔光好光线 / retouched） |
| v5.8 | 2026-05-23 | ★生成时自检（Layer 2.5）：每段生成后立即跑①-⑥六项基础格式检查；FAIL段重试≤2次；不重跑Phase 4 |
| v5.7 | 2026-05-23 | ★A-F路由边界解析规则：4条通用规则+3个重叠区间优先级表；修复情绪值6-7/景别中景时C/D/A歧义 |
| v5.6 | 2026-05-20 | ★行为动机链：Action字段增加触发原因+连续变化+生命反应三子项；C类克制场景增强；F类路由前置文字判断；新增铁律6 |
| v5.5 | 2026-05-19 | C模板铁律③不适用POV + C类SUBJECT分段时间段标签 + A/C模板清理焦距参数 + E模板POV主体锚定注记 |
| v5.3 | 2026-05-19 | C模板固化 reinforcement_prompt + C+ 追加强化触发规则 + D模板多角色LIGHTING拆独立字段 |
| v5.2 | 2026-05-19 | 动作三段式扩展 + 多角色时间段标签 + 情绪蒙太奇技法注入 |
| v5.1 | 2026-05-16 | 铁律3(不跨功能区摇镜) + 6类模板头加时长约束4≤N≤15 |
| v4.1 | 2026-05-15 | 六类模板按建议.txt逐条修改，42项量化升级 |
| v4.0 | 2026-05-15 | 6类场景路由替换旧Archetype，社区导演格式 |
| v3.1 | 2026-05-15 | 新增场景路由+模板矩阵 |
| v3.0 | 2026-05-15 | awesome-seedance-2社区格式+负面词强制+铁律#1 |
| v2.1 | 2026-05 | 7元素公式+SSCP/CSLV+LipSync+5层防御 |
