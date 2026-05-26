## Phase 3: 分镜参考帧提示词生成

> 适配 pipeline v4.2.5+
> 🤖 **SubAgent 执行：** 本 Phase 在 SubAgent 中执行，详见 `../subagent-specs.md`。

### ⚠️ 前置条件

进入本Phase前，请确认在 Phase 2 结束时已完成模式判断（参见 Phase 2 末尾的二元判断）。

- **图片模式**（有API key）：Phase 3 提供两个选项：仅出提示词 / 提示词+生图，详见 Step 3.0
- **纯文字模式**（无API key）：跳过本Phase，Phase 4 仅用种子词标签，不上传参考帧
- **⚠️ v3.4 核心变更：** 即使有API key，用户也可主动选择"仅出提示词"，不强制生图

### 核心原则

**格式样本前置，确认后批量。** 先出1个Shot的完整格式样本让用户确认风格/粒度/字段，确认后再批量产出其余Shot。不可没确认格式就直接全量输出。

**v2.1 优化：** 实战发现Phase 3是返工重灾区——格式未对齐就批量写的代价是全部重来。"确认一次，批量N次"是本Phase的最高原则。

### 输入

- Phase 1 分镜脚本
- Phase 2 种子词
- **★ Phase 1 Step 1.5 镜头语言规划表**（构图+运镜+景深+位置信息）
- **★ Phase 2 Step 2.5 预览图**（可视化构图参考）

### 执行步骤

**Step 3.0 — 确认生成模式（v3.4新增选项）**

向用户展示两个选项，由用户主动选择（即使有API key也可以选"仅提示词"）：

| 选项 | 说明 | 适用场景 |
|------|------|---------|
| **A. 仅输出提示词（不调用API）** | 只生成提示词文本，不实际调用 GPT Image 2 | 想先审核提示词质量；想稍后自行生图；API额度紧张 |
| **B. 输出提示词 + 调用API生成图片** | 完整流程：提示词 → 调用 [gpt-image] 生成多面板分镜图 + 单帧参考图 | 有API key且想直接出图 |

额外确认（两个选项都需要）：
1. 画幅尺寸？（9:16竖屏默认 / 16:9横屏）
2. 每组帧数？（3帧竖排 / 4帧2×2网格）

> 💡 **v3.4 变更：** 旧版靠"有无key"被动判断，新版改为主动选择。即使有key，用户也可选A先拿提示词。

**Step 3.0.5 — 格式样本前置确认（v2.1新增 · 关键步骤）**

⚠️ **不可跳过。** 先输出第1个Shot的完整分镜提示词作为格式样本，展示给用户确认：

- ✅ "格式OK，继续" → 继续Step 3.N批量生成其余Shot
- ✏️ "调整xxx" → 按用户要求修改格式，重新展示样本，再次确认
- 🔄 "换个风格" → 按用户指定方向重新设计格式

⛔ **强制确认机制（v4.0新增）：** 必须收到用户明确「格式OK」或「格式确认，继续」指令后才能进入Step 3.N批量生成。禁止在未收到明确确认指令时「自以为理解格式」而跳过确认步骤。违反此规则导致格式错误→全部返工，责任由AI承担。

**格式样本确认后才可批量产出。** 实战验证：跳过此步骤导致6个Shot全部重写——确认1次比返工N次代价低得多。

### Step 3.0.5a — 单镜动作节拍拆解 + Panel 布局（v3.20 — Panel Density v2）

> 🔑 **单镜内按动作序列拆分为多个节拍帧，每帧对应一个 Panel。所有 Panel 合成一张图，不拆组。**
> 🔑 **Panel 由 Phase 1 的 `field_14.panel_count`（3-6）决定，Phase 3 只读取执行。不再使用 0.5s/0.75s/1s 机械采样。**
> 🔑 **Panel 是关键动作节点，不是固定时间切片。**
> 🔑 **🔵主体动作箭头画在 VISUAL 区图面上，🟢运镜箭头放 info strip 文字区。**

#### 画幅 → Panel 形状 + 排列方向（沿长边排列 — v2.6）

| 画幅 | 每个 Panel 形状 | 排列方向 | layout_hint | Panel 内布局 |
|------|------|------|:---:|------|
| **9:16 竖屏** | 全宽横条（约 1080×H） | **单列竖排**（上→下） | `vertical_stack` | 上图 70% + 下 info strip 30% |
| **16:9 横屏** | 全高竖条（约 W×1080） | **单行横排**（左→右） | `horizontal_strip` | 左图 70% + 右 info strip 30% |
| **16:9 横屏 + 6Panel** | 见 fallback | `grid_2x3`（2行×3列） | `grid_2x3` | 左图 70% + 右 info strip 30% |

> **核心原则：Panel 沿长边排列。** 9:16 长边垂直 → 单列竖排。16:9 长边水平 → 单行横排。
> 旧 1x3/2x2/2x3 值兼容映射为以上新布局，不 FAIL，但 ⚠️ WARN。

#### 每镜 Panel 数：由 Phase 1 field_14.panel_complexity 决定

| panel_complexity | panel_count | stage 序列 | 典型场景 |
|:--|:--:|:--:|------|
| `simple` | **3** | OPEN → PEAK → CLOSE | 静态建立、简单问答、收束 |
| `moderate` | **4** | OPEN → BUILD → PEAK → CLOSE | 中等对话、产品亮相、2-3人互动 |
| `complex` | **5** | OPEN → BUILD → PEAK → TURN → CLOSE | 多角色对峙、关键转折、多动作链 |
| `extreme` | **6** | OPEN → BUILD → RISE → PEAK → FALL → CLOSE | 全片高潮、动作爆发+情绪极点+光影剧变 |

> **规则**：
> - 一个镜号的所有 Panel 放同一张图，**不拆组**。分辨率不够时提高参数。
> - `panel_count` 由 Phase 1 (script-to-storyboard) 生成并写入 `field_14.panel_count`，Phase 3 只读取执行。
> - 旧项目如果 field_14 仍是旧 9 key（无 `panel_complexity`），storyboard-renderer 会自动迁移（⚠️ WARN，不阻断）。

#### 拆解方法

对每个镜号，按以下步骤拆解：

1. **提取动作链** — 从分镜表的"画面描述"字段列出所有独立动作
2. **按焦点/景别分组** — 景别或焦点变化处可作为 Panel 切分点
3. **分配帧类型** — 每 Panel 分配 OPEN/BUILD/RISE/PEAK/FALL/TURN/CLOSE（见上表）
4. **确定 Panel 数** — 直接读取 `field_14.panel_count`（Phase 1 已决定），3-6 个
5. **写入提示词** — 每镜一组，所有 Panel 合成为一张图

> ⚠️ **单镜动作节拍拆解依赖人工判断。** 当前需AI根据分镜表的"画面描述"或"操作链"字段手动拆解动作链并分配Panel。
> 🔧 **v2.5 变更**：不再使用 `estimated_panel_count = ceil(duration / interval)` 公式。不再有 0.5s/0.75s/1s 采样间隔。

#### 拆解示例

```
镜04（12s · 操作链：量酒→挤柠→糖冰→花式摇壶→火焰入瞳）：

PANEL 1 [OPEN]  00:14-00:17  量酒
  VISUAL: 俯拍吧台面，橘爪从蓝色金酒瓶向量杯倒酒
  🔵蓝色箭头↘从金酒瓶在吧台面左前方指向量杯在吧台面中央偏左

PANEL 2 [BUILD]  00:17-00:20  挤柠+加冰
  VISUAL: 橘爪按压柠檬挤汁，另一爪夹冰入壶
  🔵蓝色箭头↓压柠 + 🔵蓝色箭头→冰入壶

PANEL 3 [PEAK]  00:20-00:24  花式摇壶
  VISUAL: 橘双爪抱摇壶上下摇动
  🔵蓝色旋转箭头↻绕摇壶指示摇动方向

PANEL 4 [CLOSE]  00:24-00:26  火焰入瞳
  VISUAL: 火焰升腾，映在布偶猫深蓝瞳孔中
  🔵蓝色箭头↑指示火焰上升方向
```

> 技巧：动作链可直接从分镜表的"画面描述"或"操作链"字段提取。

#### 每个 Panel 的内容结构

**9:16 竖屏 — info strip 在底部：**

```
【PANEL N — FRAME_TYPE】
┌─────────────────────────┐
│                         │
│  [VISUAL:               │
│   画面视觉描述。          │
│   🔵蓝色箭头↘从A指向B    │  ← 🔵动作箭头画在VISUAL区的图上
│   指示主体运动方向。       │
│   其他视觉元素描述。]      │
│                         │
├─────────────────────────┤
│  PANEL N | 时间码        │  ← info strip（底部横条）
│  帧类型: OPEN/BUILD/... │
│  景别 (中+英)            │
│  🟢·🟡·🟠 箭头/视线/动作  │
│  EMOTION: X/10 · 节拍    │
└─────────────────────────┘
```

**16:9 横屏 — info strip 在右侧：**

```
【PANEL N — FRAME_TYPE】
┌──────────────────────┬──────────────┐
│                      │ PANEL N      │
│  [VISUAL:            │ 时间码        │
│   画面视觉描述。       │ 帧类型        │
│   🔵蓝色箭头↘A→B     │ 景别          │
│   指示主体运动方向。   │ 运镜          │
│   其他视觉元素描述。]  │ 🟢🟡🟠       │
│                      │ EMOTION: X/10 │
└──────────────────────┴──────────────┘
```

> **info strip 比例：** 3-4 panel 时 VISUAL 70% / info 30%；5-6 panel 时 VISUAL 75-80% / info 20-25%，标注压缩为短标签。原则：Panel 越多，画面区优先，文字越短。

> ⚠️ **VISUAL 区背景描述与 shot_angles 映射需手动验证。** 当前无自动验证逻辑，需AI根据 shot_angles 映射表检查每镜的 BACKGROUND VIEW 是否与实际机位视角一致。
> 🔧 **自动验证工具待开发：** 从 PANEL 的 BACKGROUND VIEW 字段提取视角ID，与 shot_angles 映射表比对，不一致则警告。

#### 箭头渲染位置规则

| 箭头类型 | 颜色 | 渲染位置 | 表示方式 |
|---------|:---:|:--------:|---------|
| 主体/物体运动 | 🔵蓝 | **VISUAL 区图面上** | 自然语言描述位置和指向，如 `🔵蓝色箭头↘从金酒瓶指向量杯` |
| 镜头运动 | 🟢绿 | **info strip 文字区** | emoji 符号 ⬆️⬇️➡️↗ |
| 视线/焦点 | 🟡黄 | **info strip 文字区** | emoji 符号 ⤳ |
| 关键动作 | 🟠橙 | **info strip 文字区** | 简短文字描述 |

> ⚠️ **箭头渲染位置规则较复杂。** 需区分4种箭头类型+2个渲染区域（VISUAL区图面 vs info strip文字区），新手容易混淆。
> 🔧 **简化建议（待开发）：** 考虑将箭头规则封装为"箭头渲染检查清单"，或开发自动渲染工具（根据箭头类型自动决定渲染位置）。

**箭头位置示例图（ASCII art）：**

```
┌─────────────────────────┐
│  [VISUAL:               │
│   画面视觉描述。          │
│   🔵蓝色箭头↘从A指向B    │  ← 🔵主体动作箭头画在VISUAL区
│   ]                     │
├─────────────────────────┤
│  PANEL N | 时间码        │  ← 🟢🟡🟠箭头仅在info strip文字区
│  🟢 镜头运动方向说明       │
│  🟡 视线方向 ⤳           │
└─────────────────────────┘
```

**禁止规则清单：**

| # | 禁止行为 | 说明 |
|---|---------|------|
| ① | 🔵箭头出现在info strip区 | 🔵主体动作箭头必须画在VISUAL区图面上 |
| ② | 🟢🟡🟠箭头画在VISUAL区 | 🟢🟡🟠箭头必须放在info strip文字区 |
| ③ | 使用重影/振动线/运动模糊 | 所有动作用箭头+自然语言描述表示 |
| ④ | 混合箭头位置 | 同一箭头类型必须始终在同一位置 |

#### 底部统一图例 LEGEND

```
🟢 ⬆️/➡️/↗/↕ = CAMERA MOVE 镜头运动（绿色 · info strip文字区）
🔵 →/↓/↗/↘/↻/↑ = SUBJECT MOVE 主体运动（蓝色 · 画在VISUAL区图面上）
🟡 ⤳ = GAZE / FOCUS 视线焦点（黄色虚线 · info strip文字区）
🟠 ○ = ACTION 关键动作（橙色文字 · info strip文字区）
```

> ⚠️ **禁止重影/振动线/运动模糊。** 所有动作用箭头+自然语言描述表示，不用 blur/ghosting/vibration lines。**🟢🟡🟠 箭头仅在 info strip 文字区出现，不在 VISUAL 区渲染。**

**Step 3.0.6 — 动作逻辑推演（v2.1新增）**

格式确认后，批量生成前，对每个Shot的关键帧执行3项推演：

| # | 检查项 | 推演方法 |
|---|--------|---------|
| ① | **动作闭环** | 每个KF的动作起点→终点是否交代完整？（如：冰被按住→冰必须入杯，不能停在吧台上） |
| ② | **道具连续性** | 帧间道具状态是否连续？（如：KF-01杯空→KF-02有冰→KF-03有酒，不能跳变） |
| ③ | **肢体数量约束** | 该Shot最多几个肢体同时出镜？（如：猫=2前爪，人=2手。标注"ONLY N limbs visible"） |

推演发现逻辑断裂→先修正再写提示词，避免写出无法执行的内容。

### Step 3.0.6a — ★ 前景层强制检查（v3.14新增）

纵深检查从"有无前景"升级为"前景有明确归属类别"，确保每组提示词中前景层用于建立空间层次：

```
前景层分类：
├─ 物理遮挡类（建立机位感）：柱子/百叶窗/树枝/肩膀/门框/窗框/椅背/酒杯
└─ 氛围遮挡类（打破真空感）：灰尘/薄雾/雪花/雨丝/丁达尔效应/光柱/镜头光晕

检查规则：
├─ 至少有一类前景层 → ✅ PASS
├─ 两项都没有 → ⚠️ WARN：画面可能缺乏"机位感"和空间层次
├─ 物理遮挡：遮挡物必须与环境逻辑一致（室内不能有树叶、沙漠不能有窗户）
└─ 氛围遮挡：同时具备"发光源"和"受光介质"才生效（仅有"丁达尔光"但无介质描述=无效）
```

> 参考分镜表的场景类型决定前景层选择：室内场景优先物理遮挡（门框/椅背），室外场景可用两种混合。避免凭空添加破坏逻辑。

**Step 3.0.7 — 帧间一致性传递配置（v3.0新增）**

> 🔑 **核心理念：** 纯文字种子词在3+镜头后必然漂移。通过"前一Shot最终帧描述→当前Shot anchor"的链式传递，建立跨Shot视觉连续性。

为每组Shot建立一致性传递链：

```
Shot01 → anchor=None（首镜，仅用种子词）
Shot02 → anchor=Shot01最终帧描述 + 种子词
Shot03 → anchor=Shot02最终帧描述 + 种子词 + reinforcement_prompt（触发漂移阈值）
Shot04 → anchor=Shot03最终帧描述 + 种子词 + reinforcement_prompt + hex色值显式注入
```

**传递规则：**
1. 每个Shot提示词末尾追加 `PREV_SHOT_ANCHOR: [前一Shot最终帧的视觉描述，50字内]`
2. 当Shot编号 ≥ 角色的 `identity_reinforcement_trigger` 时，额外追加 `reinforcement_prompt`
3. 当Shot编号 ≥ 2×`identity_reinforcement_trigger` 时，hex色值显式注入提示词
4. 首镜(Shot01)不加anchor，仅用种子词

**anchor描述格式：**
```
PREV_SHOT_ANCHOR: [角色当前姿态+服装+手持物+位置, 场景关键元素状态, 光线状态]
```

示例：
```
PREV_SHOT_ANCHOR: orange tabby cat standing behind bar in white apron, right paw on bottle, amber pendant light overhead, bar counter with glasses
```

**Step 3.N — 逐组生成分镜图提示词（N=1,2,3...）**

对每一组，按以下步骤执行：

**3.N.1 生成提示词** — 调用 [gpt-image]，基于本组分镜脚本+种子词，生成GPT Image 2多帧分镜图提示词。

提示词格式要求：
- **多面板分镜布局**：3帧→竖排3格，4帧→2×2网格
- **每面板含info strip**：帧类型(OPEN/BUILD/RISE/PEAK/FALL/TURN/CLOSE) + 景别 + 运镜 + 时长
- **★构图参考**：从 Phase 2 Step 2.5 预览图获取构图信息（对称/三分/对角线等），应用到此镜
- **★位置信息**：从 Phase 1 Step 1.5 镜头语言规划表获取人物/物品位置，**选用范围词描述（`画面左1/3处` / `吧台面中央偏下`），必要时辅以对象参照（`酒架上层靠右` / `杯沿上方`），避免使用 `(X%,Y%)` 数值坐标——AI 会将 `%` 误识别为缩放比例**
- **产品尺寸锁死**：每帧重复 "tiny miniature 50ml, only 8cm tall, fits in palm"
- **一致性锚定**：每帧末尾附种子词标签 `[CHAR:xxx]` `[SCENE:xxx]` `[LIGHT:xxx]` `[PRODUCT:xxx]` `[PROP:xxx]`
- **⚠️ 不使用 @引用标签**：见顶部 [@引用铁律](#引用铁律全局规则) — Phase 3 仅用种子词标签，`@Image` 语法是 Seedance 专属，GPT Image 2 不识别
- **竖屏参数**：`--size portrait` (1024×1536) + `--quality high`（GPT Image 2 格式）

**3.N.2 展示提示词** — 将本组完整提示词展示给用户。

**3.N.3 等待用户确认** — 用户可能：
- ✅ "没问题" / "下一组" → 继续下一组
- ✏️ "修改xxx" → 按用户要求修改本组提示词，重新展示，再次确认
- 🔄 "重新生成这组" → 基于相同输入重新编写，再次确认
- ⏭️ "跳过这组" → 标记本组为跳过，继续下一组

**3.N.4 记录确认结果** — 将用户确认的最终版提示词追加到输出文件。

**3.N.5 单帧参考图生成（v3.2新增 · 关键步骤 · 条件执行）**

> ⚠️ **条件执行：** 仅当用户在 Step 3.0 中选择 **选项B（输出提示词+调用API）** 时才执行本步骤。若选A（仅提示词），跳过此步，直接进入 3.N.6。

> 🔑 **问题：** Phase 3 的多面板分镜图是给人看的，但外部图生视频平台通常需要单帧参考图。合成图含多帧画面会严重干扰模型锚定。

多面板分镜图确认后，**额外生成单帧参考图**供外部视频生成使用：

| 生成项 | 说明 | 用途 |
|--------|------|------|
| 角色单帧图 | 白底/纯色背景，角色全身或半身，与种子词一致 | 外部平台 @ImageN 上传用 |
| 场景单帧图 | 空镜 establishing shot | 外部平台 @ImageN 上传用 |
| 产品单帧图 | 白底产品图，尺寸锁死 | 外部平台 @ImageN 上传用 |
| 关键帧单帧图 | 每个Shot的最具代表性画面（非合成图切片） | 图生视频参考 |

**单帧图与多面板图的区别：**

| 维度 | 多面板分镜图 | 单帧参考图 |
|------|------------|-----------|
| 格式 | 3帧竖排/2×2网格 | 单张图片 |
| 受众 | 人类审阅 | Seedance AI 引用 |
| 背景 | 完整场景 | 简洁/白底（角色/产品）或完整场景（场景空镜） |
| 信息密度 | 多帧+info strip | 单帧聚焦，主体占60-80% |
| 保存位置 | 项目根目录 | `references/` 目录 |

**生成规则：**
1. 优先级：角色定妆照 > 产品图 > 场景空镜 > 关键帧参考
2. 单帧图不写 info strip，不加多面板布局指令
3. 单帧图文件命名：`{编号}_{用途}.png`（如 `@Image1_CHAR_BARTENDER.png`）
4. 单帧图数量与 Phase 2 素材引用映射表的 @ImageN 编号严格一一对应

**3.N.6 保存本组产出** — 将用户确认的最终版提示词追加到输出文件。（选项B时，单帧参考图也一并保存）

**3.N.7 ★ 导出本段JSON（v3.7新增 · 自动执行）**

用户确认本组后，自动执行：

1. **创建分镜提示词JSON文件** — 输出到 `{品牌}_分镜提示词库/` 文件夹
2. **文件命名**：`sb_{组}_{镜号}.json`，如 `sb_A_01.json`
3. **JSON内容** — 按 `templates/storyboard-prompt-schema.json` 结构填充：

```json
{
  "segment_id": "sb_A_01",
  "group": "A",
  "shot_number": 1,
  "timecode": "00:00-00:05",
  "duration_sec": 5.0,
  "frame_type": "OPEN",
  "layout": { "aspect_ratio": "9:16", "panel_count": 3, "arrangement": "vertical_strip" },
  
  "required_assets": {
    "seed_words": {
      "character": ["[CHAR:ORANGE_TABBY_BARTENDER]"],
      "scene": ["[SCENE:DARK_BAR]"],
      "lighting": ["[LIGHT:WARM_AMBER_SPOTLIGHT]"],
      "product": ["[PRODUCT:FELIPEGARI_BLUE_GIN_50ML]"],
      "prop": ["[PROP:SILVER_SHAKER]", "[PROP:OLD_FASHIONED_GLASS]"]
    },
    "character_refs": [
      {
        "name": "橘猫酒保",
        "appearance": "orange tabby cat, white apron, amber eyes, standing behind bar",
        "reference_image": "@Image1_CAT_BARTENDER.png",
        "hex_colors": ["#E8923A", "#FFFFFF"]
      }
    ],
    "product_refs": [
      {
        "name": "FELIPEGARI Lovelyred GIN",
        "dimensions": "tiny miniature 50ml, only 8cm tall, fits in palm",
        "reference_image": "@Image3_BLUE_GIN_BOTTLE.png",
        "hex_colors": ["#1E3A8A", "#C0A060"]
      }
    ],
    "prev_shot_anchor": null,
    "additional_refs": []
  },

  "prompt_en": "...",
  "prompt_zh": "...",

  "shot_specs": {
    "shot_size": "medium",
    "camera_movement": "slow push in from bar entrance",
    "subject_action": "cat bartender wiping counter",
    "camera_arrow": "⬆️ push in",
    "subject_arrow": null,
    "gaze_arrow": null
  },

  "emotion": { "value": 6, "beat_type": "info", "beat_label": "信息" },

  "quality": {
    "contact_shadow": true,
    "limb_count_ok": true,
    "light_consistency": true,
    "product_size_locked": true,
    "no_visual_repeat": true,
    "prev_shot_anchor_added": true,
    "drift_reinforcement_added": false,
    "hex_color_injected": false,
    "no_at_syntax": true,
    "warnings": []
  },

  "generation_params": { "size": "portrait", "quality": "high", "model": "gpt-image-2" },
  "output_files": { "storyboard_panel": "", "single_frames": [] },
  "status": "confirmed",
  "generated_at": "2026-05-15T17:35:00+08:00",
  "version": 1
}
```

4. **更新索引文件** — 追加本段记录到 `{品牌}_分镜提示词库/_index.json`：

```json
{
  "project": "FELIPEGARI",
  "phase": 3,
  "pipeline_version": "3.7",
  "total_shots": 5,
  "aspect_ratio": "9:16",
  "generated_at": "2026-05-15T17:35:00+08:00",
  "shots": [
    {"id": "sb_A_01", "group": "A", "timecode": "00:00-00:05", "frame_type": "OPEN", "required_images": ["@Image1", "@Image3"], "status": "confirmed"},
    ...
  ]
}
```

**文件夹结构：**
```
{品牌}_分镜提示词库/
  ├── _index.json                   # 主索引文件
  ├── sb_A_01.json                  # A组镜1 分镜提示词
  ├── sb_B_01.json                  # B组镜1
  ├── sb_C_01.json                  # C组镜1
  ├── sb_D_01.json                  # D组镜1
  └── sb_E_01.json                  # E组镜1
```

### 逐组执行顺序

**选项A（仅提示词）流程：**
```
组A提示词 → 展示 → 用户确认 ✅ → 保存提示词 + ★导出JSON
    ↓
组B提示词 → 展示 → 用户确认 ✅ → 保存提示词 + ★导出JSON
    ↓
...（逐组，不生成图片）
    ↓
全部确认 → Phase 3 完成（输出：提示词文件 + ★JSON文件夹）
```

**选项B（提示词+生图）流程：**
```
组A提示词 → 展示 → 用户确认 ✅ → 调用[gpt-image]生图 → 确认图片 ✅ → 保存提示词+图片 + ★导出JSON
    ↓
组B提示词 → 展示 → 用户确认 ✅ → 调用[gpt-image]生图 → 确认图片 ✅ → 保存提示词+图片 + ★导出JSON
    ↓
...（逐组，每组成图后确认）
    ↓
全部确认 → Phase 3 完成（输出：提示词文件 + 分镜图 + 单帧参考图 + ★JSON文件夹）
```

### 提示词模板（竖屏 9:16 示例 · 单列竖排 vertical_stack）

```
Generate a multi-panel storyboard image for a 9:16 vertical short film.
Panels arranged in a SINGLE COLUMN stacked TOP TO BOTTOM across the portrait canvas.
Each panel is a FULL-WIDTH horizontal strip split TOP (visual 70%) / BOTTOM (info 30%).
Each panel spans the full canvas width with its own bottom info strip.

CANVAS: 9:16 portrait (1080x1920), panels stacked vertically top to bottom, TOP=visual BOTTOM=info.

GLOBAL STYLE: [全局风格描述]

============================================================

【PANEL 1 — TOP】
┌────────────────────────┐
│  [VISUAL: 画面描述]     │  ← 上图（全宽横条）
│                        │
├────────────────────────┤
│  PANEL 1 | 00:00-00:08 │  ← 底部 info strip
│  OPEN | 全景 | 固定     │
│  🟢🟡🟠 箭头/视线/动作  │
└────────────────────────┘

【PANEL 2 — MIDDLE】
┌────────────────────────┐
│  [VISUAL: ...]         │
├────────────────────────┤
│  PANEL 2 | ...         │
└────────────────────────┘

【PANEL 3 — BOTTOM】
┌────────────────────────┐
│  [VISUAL: ...]         │
├────────────────────────┤
│  PANEL 3 | ...         │
└────────────────────────┘

【ANNOTATION LEGEND / 图例说明】
🟢 = CAMERA MOVE (绿) 🔵 = SUBJECT MOVE (蓝)
🟡 = GAZE / FOCUS (黄) 🟠 = ACTION (橙)

PREV_SHOT_ANCHOR: [前一Shot最终帧描述，首镜留空]

--size portrait --quality high
[CHAR:xxx] [SCENE:xxx] [LIGHT:xxx]
```

**横屏 16:9 模式切换（单行横排 horizontal_strip）：**
```
将 "SINGLE COLUMN stacked TOP TO BOTTOM" → "SINGLE ROW arranged LEFT TO RIGHT"
将 "FULL-WIDTH horizontal strip split TOP/BOTTOM" → "FULL-HEIGHT vertical strip split LEFT (visual 70%) / RIGHT (info 30%)"
Panel 标题从 "TOP/MIDDLE/BOTTOM" → "LEFT/CENTER/RIGHT"
Canvas 改为 landscape (1920x1080)
6 panel 时若单行过窄 → 自动 fallback 为 grid_2x3（2行×3列，先左→右，再上→下）
```

### 输出

| 产出 | 说明 | 适用模式 |
|------|------|---------|
| 逐组确认的分镜提示词 | 每组经用户确认的最终版（★含构图+位置信息） | 选项A + 选项B |
| ★ `{品牌}_分镜提示词库/` 文件夹 | 每段独立JSON + `_index.json` 索引，含required_assets资产清单 | 选项A + 选项B |
| 合并文件 | `{品牌}_修正版分镜提示词_V{版本号}.md` | 选项A + 选项B |
| 分镜图文件（多面板） | 每组1张多面板图片，由 [gpt-image] 生成 | **仅选项B** |
| 单帧参考图（v3.2新增） | `references/` 目录下，与素材引用映射表 @ImageN 一一对应的单帧图片 | **仅选项B** |
| **构图参考信息** | ★来自 Phase 2 Step 2.5 预览图，已注入分镜提示词 | 选项A + 选项B |
| （无key时的纯文字模式） | Phase 2 末尾已判断为纯文字模式，直接跳过 Phase 3 | 纯文字模式 |

### 图片生成（仅选项B执行）

> ⚠️ **适用条件：** 仅当用户在 Step 3.0 中选择 **选项B（输出提示词+调用API）** 时执行本步骤。若选选项A，跳过本步骤。

每组提示词确认后（以及单帧参考图提示词就绪后），立即调用GPT Image 2生成对应图片：
1. 将确认后的提示词提交给 [gpt-image]
2. 返回图片后展示给用户
3. 用户检查：角色一致？产品尺寸正确？光影统一？
4. 不满意 → 修改提示词重新生成 / 满意 → 保存文件路径
5. 生成多面板分镜图后，同步完成 3.N.5 的单帧参考图生成

### 质量门控（每组确认时检查）

- [ ] 产品尺寸在每个面板中锁死重复
- [ ] 种子词标签覆盖本组所有出现的角色/场景/道具
- [ ] 帧类型(OPEN/BUILD/RISE/PEAK/FALL/TURN/CLOSE)与叙事节奏匹配
- [ ] 景别与运镜与Phase 1分镜表一致
- [ ] 无视觉重复（本组结束帧≠下组开始帧）
- [ ] **v3.0** 每个Shot（除首镜外）有PREV_SHOT_ANCHOR
- [ ] **v3.0** 超过漂移阈值的Shot有reinforcement_prompt
- [ ] **v3.0** 超过2倍阈值的Shot有hex色值显式注入
- [ ] **v3.2** Phase 3 提示词中不含 @Image/@Video 语法（@引用仅在 Phase 4/7 Seedance 提示词中使用）
- [ ] **v3.2** 单帧参考图与素材引用映射表 @ImageN 一一对应（图片模式）
- [ ] **v3.14** 室内场景已锚定光源宿主（具体灯具/窗户位置，非模糊描述）
- [ ] **v3.14** 前景层已归属类别（物理遮挡/氛围遮挡至少一类）
- [ ] **v3.17** ★构图与 Phase 2 Step 2.5 预览图一致
- [ ] **v3.17** ★位置信息与 Phase 1 Step 1.5 镜头语言规划表一致
- [ ] **v3.19** 每镜 info strip 标注了 BACKGROUND VIEW（机位视角ID）
- [ ] **v3.19** 每镜 info strip 标注了 REF_PROMPT（引用资产提示词编号）
- [ ] **v3.19** VISUAL 区背景描述与 shot_angles 映射一致（相同机位的镜号背景元素统一）
- [ ] **v3.19** 每镜关键动作已在 VISUAL 区体现，且有对应 action_pose 参考提示词

> v4.2.5+ Asset-C：`action_poses.reference_prompt_hint` 可包含 motion_process 关键步骤、body_mechanics.force_chain、prop_contact_points、timing_note，用于让 REF_PROMPT 承接更完整的动作过程信息。

> ⚠️ **质量门控（G4）较复杂。** 需检查16个项目，全部通过才能进入Phase 4，新手容易遗漏其中一项。
> 🔧 **自动门禁检查工具待开发：** 提供质量门控检查清单（含每项检查要点+常见错误），或开发自动检查工具（根据Phase 3输出自动检查门控项）。

### 🔍 生成前自检清单（v2.1新增 · v3.14扩展至8项 · 写入每个Shot提示词前执行）

```
## 生成前自检
- [ ] ① 主体有无接触阴影描述？（如：cat→"shadow pooled beneath body on wood"）
- [ ] ② 俯拍/叠加镜头→纵深可降级，已标注理由？
- [ ] ③ 肢体数量≤生理上限？（如：猫=2前爪，已标注"ONLY N limbs visible"）
- [ ] ④ 物体底部有阴影描述？（如：glass→"soft shadow beneath on counter"）
- [ ] ⑤ 光源方向与阴影方向物理一致？（如：顶光→阴影在物体正下方）

## ★ v3.14 新增3项检查（关联分镜表判断）

- [ ] ⑥ 动机光源判定：室内场景的光源找准"宿主"了吗？
  ❌ 模糊写法："暖光洒在房间"
  ✅ 锚定写法："左侧百叶窗透进的冷色月光" / "桌面暖色复古台灯只照亮半张脸"
  提示：根据分镜表的场景描述，检查光源是否关联到具体实体（灯具/窗户/门缝）

- [ ] ⑦ 前景层归属检查：是"物理遮挡"还是"氛围遮挡"？
  ❌ 无前景："女孩站在森林里"
  ✅ 物理遮挡："隔着一根极度虚化的纹理大理石柱边缘，隐约看到..."
  ✅ 氛围遮挡："空气中漂浮着微尘颗粒，丁达尔光穿透窗玻璃"
  提示：两项都没有 → 画面可能缺乏"机位感"和空间层次
  注意：物理遮挡必须与环境逻辑一致（室内不能有树叶）；氛围遮挡必须有"发光源+受光介质"才生效

- [ ] ⑧ 人物比例参照：图生图场景中有物理参照系吗？
  ❌ 无参照："将图2人物放到图1中"
  ✅ 语义参照："人物高度大约占据画面垂直高度的八分之一，体现渺小感"
  ✅ 区域控制："将图2人物自然放到图1红框处，最后去掉红框"
  提示：根据分镜表的景别判断——近景无需控制，中/全景必须有参照物。口诀："提示词定内容，选框定比例"
```

> 💡 **v2.1教训：** ⑥接触阴影是系统性高频遗漏项（6个Shot全部缺失），将自检前置到Phase 3可避免Phase 5的逐文件修复。
> 💡 **v3.14新增：** 自检清单从5扩展至8项，新增动机光源锚定、前景遮挡分类、人物比例参照三项逻辑检查，均绑定分镜表输入。

### 💡 选项说明

- **选项A（仅提示词）**：不调用 GPT Image 2，只输出提示词文本，适合想先审核质量或API额度紧张的场景。
- **选项B（提示词+生图）**：完整流程，需要 GPT Image 2 API key。
- **纯文字模式**（无API key）：Phase 2 末尾已判断为纯文字模式，Phase 3 整体跳过，直接进入 Phase 4。

> v3.4 起，"仅出提示词"是正式选项，不再依赖"有无key"的被动判断。

**v3.2 纯文字模式协议：**

跳过 Phase 3 时，整个 Pipeline 切换为纯文字模式，影响以下 Phase：

| Phase | 图片模式 | 纯文字模式 |
|-------|---------|-----------|
| Phase 2 | 分配 @ImageN 编号 | **不分配** @ImageN 编号，仅建种子词 |
| Phase 3 | 生成多面板分镜图 + 单帧参考图 + ★构图参考 | 跳过 |
| Phase 4 | @引用+种子词+构图信息 | 仅种子词+★运镜/位置来自镜头语言规划表 |
| Phase 4 | 提示词开头含 `@Image1 @Image3` | 提示词开头**不含** @引用标签，仅用种子词标签 `[CHAR:xxx]` |
| Phase 5 | 检查⑩@引用完整性 | ⑩改为检查种子词标签完整性 |
| 外部生成 | 上传参考帧 + @引用 | 不上传参考帧，纯文生视频 |

**纯文字模式下的替代一致性策略：**
1. 每个Shot提示词中重复完整种子词描述（而非仅标签）
2. 加大 `reinforcement_prompt` 频率（每2镜触发一次，而非默认3镜）
3. 产品尺寸描述每Shot重复3次以上
4. hex色值每Shot显式注入

> ⚠️ **纯文字模式效果显著弱于图片模式。** 没有参考图锚定，3+镜头后漂移率大幅上升。建议优先获取 API key 走图片模式。

---
