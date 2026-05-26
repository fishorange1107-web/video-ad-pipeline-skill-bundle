---
name: script-to-storyboard
version: "2.5.0"
description: "将剧本/脚本转换为13+2字段标准分镜脚本表格 v2.5——video-ad-pipeline 全链路唯一的机器用分镜表产出者。ai-video-script 产出脚本正文后，由本技能将脚本转为13+2字段标准分镜表（含时间码、台词口型、衔接手法、角色三维锚定、行为动机链、生命反应、故事板策略、镜头时长门禁、长段续接协议、Style Bible引用、Duration Buffer策略），直接喂给 seedance-director。基于 marsoyang1 社区验证格式。"
author: eita19 (adapted)
triggers:
  - 剧本转分镜
  - 分镜脚本
  - storyboard
  - 镜头脚本
  - 剧本转换
---

# Script to Storyboard — 13+2字段标准分镜表格 v2.4

> **v2.4 职责声明**：本技能是 video-ad-pipeline 全链路**唯一的机器用分镜表产出者**。
> `ai-video-script` 只产出脚本正文（人类可读叙事文本），不再产出分镜表。
> 所有下游技能（scene-asset-judge / seedance-director / scene-logic-judge）的分镜数据**必须**来自本技能的输出。
> **v2.4 字段规范**：输出为 **13+2 字段**标准分镜表，第14字段="故事板策略"，第15字段="续接策略"。

> 将剧本文本解析为结构化分镜，输出直接喂给 seedance-director 生成7元素视频提示词。
> 格式基于 marsoyang1/awesome-seedance-prompts 社区验证标准。

## 职责边界

| 职责 | ai-video-script (v2.1) | script-to-storyboard (v2.4·本技能) |
|------|:--:|:--:|
| 产出脚本正文（叙事文本） | ✅ 唯一产出者 | ❌ |
| 产出机器用分镜表 | ❌ | ✅ 唯一产出者 |
| 时间码 `[MM:SS-MM:SS]` | ❌ | ✅ |
| 镜号/景别/运镜 | ❌ | ✅ |
| 13+2 字段标准格式（含故事板策略+续接策略） | ❌ | ✅ |
| 衔接手法（6 种） | ❌ | ✅ |
| 行为动机/生命反应 | ❌ | ✅ |
| 角色三维锚定声明 | ❌ | ✅ |

## Setup

Read `config.json` for runtime preferences.
If config.json is missing, ask:
- 默认视频总时长？(15s/30s/60s)
- 默认画幅？(16:9/9:16)
- 需要角色锚定声明吗？(yes/no)
Save to config.json.

---

## 输出格式：13+2字段分镜表（v2.4新增续接策略）

| 时间码 | 镜号 | 镜头名称 | 景别+运镜 | 画面内容 | 人物动作 | 出场人物 | 台词/口型(语气) | 场景 | 音效 | 衔接手法 | 行为动机 | 生命反应 | 故事板策略 | 续接策略 |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| [00:00-00:05] | 01 | 开篇引入 | 中景/慢推 | ... | ... | 主角 | "(语气)内容" | 客厅 | BGM起 | 动作连续性 | 男子低声说话（触发开场） | — | {"schema_version":"panel_density_v2","panel_complexity":"moderate","panel_count":4,"layout_hint":"2x2","read_order":"从左到右，从上到下","panel_detail_level":"normal","reason":"开篇引入，节奏平缓，4个关键节点：全景建立→推近角色→动作展开→收束留白"} | null |

### 字段速查

| # | 字段 | 说明 |
|---|------|------|
| 1 | **时间码** | `[MM:SS-MM:SS]` 精确控制每个镜头时长分布 |
| 2 | **镜号** | 顺序编号 01, 02, 03... |
| 3 | **镜头名称** | 叙事功能名（开篇引入/产品亮相/高潮爆发/黑场结束） |
| 4 | **景别+运镜** | 远景/全景/中景/近景/特写 + 推/拉/摇/移/跟/环绕 |
| 5 | **画面内容** | 主要视觉元素，含光影细节 |
| 6 | **人物动作** | 动作的完整过程：起始姿态→动作过程→结束姿态。简单动作一句式（≤40字），复杂动作三段式（≤120字）。有道具时含握持/接触方式和道具位置变化。复杂动作建议含发力部位/重心变化/动作路径/节奏速度。作为跨镜头行为锚点和下游 action_poses 的提取源 |
| 7 | **出场人物** | 该镜头出现的角色 |
| 8 | **台词/口型(语气)** | `"(撒娇音)欸你走快一点啦！"` — 语气+口型+内容 |
| 9 | **场景** | 拍摄地点和环境 |
| 10 | **音效** | 环境音+动作音+重点音+BGM |
| 11 | **衔接手法** | 本镜→下镜的衔接方式（见下文6种手法） |
| 12 | **行为动机** | 此镜头中动作的触发原因（什么事件/声音/情绪触发了这个动作） |
| 13 | **生命反应** | 此镜头中人物的无意识生命反应（呼吸/眨眼/手指/发丝/重心，克制场景必填） |
| 14 | **故事板策略** | 本镜头的故事板组织策略。v2 (新项目): schema_version/panel_complexity/panel_count/layout_hint/read_order/panel_detail_level/reason。v1 (兼容): scene_complexity/storyboard_mode/panel_interval_s/estimated_panel_count/max_panels_per_page/layout_hint/read_order/panel_detail_level/reason。Phase 1 判断并填写，Phase 3 只读取执行 |
| 15 | **续接策略** | 本镜头续接类型及参数JSON（continuation_type/split_reason/tail_frame/next_first_frame/continue/first_frame_reference_required），含续接类型·拆分原因·尾帧钩子点·下一段首帧参考·延续要素·首帧参考信号；continuation_type=none时允许填null |

---

## 角色三维锚定声明

> 分镜表之前先输出角色锚定块。每个角色从三个维度锁定，确保跨镜头一致。

```markdown
## 【角色锚定】

### {角色名}
- **外貌**：{发型/肤色/特征}
- **服装**：{上衣+下装+配饰}
- **气质+语音**：{性格+说话方式}
- **行为锚点**：{1个贯穿全片的特征动作}
```

---

## 6种镜头衔接手法

分镜表"衔接手法"列从以下6种中选择：

| # | 手法 | 适用 | 触发词 |
|---|------|------|--------|
| ① | **动作连续性** | SSCP/CSLV | 自然衔接、顺滑过渡 |
| ② | **情绪反差** | CSLV | 硬切、表情突变、戏剧反转 |
| ③ | **VFX桥梁** | SSCP/CSLV | 粒子过渡、光轨牵引、烟雾散开 |
| ④ | **物理遮挡** | CSLV | 遮挡镜头、画面被覆盖、黑场 |
| ⑤ | **POV切换** | CSLV | 主观视角、第一人称、观众视角 |
| ⑥ | **节奏密度切换** | SSCP/CSLV | 加速快切、慢镜定格、节奏骤降 |

---

## Storyboard Strategy（故事板策略 v2.5 — Panel Density v2 核心章节）

> **Phase 1 职责**：本技能（script-to-storyboard）在生成13+2字段分镜表时，**必须**为每个镜头判断并填写第14字段"故事板策略"。
> **Phase 3 职责**：storyboard-renderer **只读取**第14字段执行，不再重新判断策略。
> **v2.5 重大变更**：从机械时间采样(0.5s/1s间隔→4-16Panel)切换到动作复杂度驱动(3-6Panel)。旧 v1 9 key 格式仍被 storyboard-renderer 兼容读取，但新项目必须使用 v2。

### 第14字段 v2 格式（Panel Density v2 — 新项目必须使用）

```json
{
  "schema_version": "panel_density_v2",
  "panel_complexity": "simple | moderate | complex | extreme",
  "panel_count": 3,
  "layout_hint": "1x3",
  "read_order": "从左到右，从上到下",
  "panel_detail_level": "normal | detailed",
  "reason": "静态建立镜头，无角色动作，3个关键节点：全景→推近→画外音钩子"
}
```

> **⚠️ 硬约束 v2**：新项目第14字段必须包含 `schema_version` / `panel_complexity` / `panel_count` / `layout_hint` / `read_order` / `panel_detail_level` / `reason` 共 **7 个 key**。`schema_version` 固定为 `"panel_density_v2"`。`panel_count` 必须为 3-6 的整数。
> Phase 1 生成分镜表时即必须输出完整 v2 JSON。

### panel_complexity → panel_count 映射（核心规则）

| panel_complexity | panel_count | 适用场景 |
|:--|:--:|------|
| `simple` | **3** | 静态建立/简单问答/收束/无角色动作或单一重复动作的镜头 |
| `moderate` | **4** | 中等对话/产品亮相/有1-2个角色互动的镜头 |
| `complex` | **5** | 多角色对峙/关键转折/多动作链镜头 |
| `extreme` | **6** | 全片高潮/高编排度动作/动作爆发+情绪极点+光影剧变同时发生 |

> **`panel_count` 不是公式算出来的，是 complexity 直接查表。**

### Phase 1 判断规则（panel_complexity 判定树）

```
输入：分镜表的"人物动作" + "景别+运镜" + "出场人物" + "画面内容"

panel_complexity = simple  当：
  - 该镜无角色动作或只有1个简单重复动作(如擦杯子/走路)
  - 景别无切换，单景别贯穿整个镜头
  - 出场人数 ≤ 1
  - 情绪无剧烈变化

panel_complexity = moderate  当：
  - 有1-2个明显动作节拍 + 1个对话节拍
  - 景别可能有1次切换
  - 出场人数 2-3
  - 情绪有渐进变化

panel_complexity = complex  当：
  - 有3+个动作节拍 或 多角色互动
  - 景别切换 ≥ 2次
  - 出场人数 ≥ 3
  - 情绪有明显转折

panel_complexity = extreme  当：
  - 全片情绪最高点/节奏断点
  - 动作爆发 + 情绪极点 + 光影剧变同时发生
  - 多角色同步反应
  - 有慢动作或帧率切换等特殊技法
```

### 布局推荐（双画幅 — v2.6）

#### 9:16 竖屏

| panel_count | layout_hint | 说明 |
|:--:|:--:|------|
| 3 | `vertical_stack` | 单列竖排，从上到下 |
| 4 | `vertical_stack` | 单列竖排，从上到下 |
| 5 | `vertical_stack` | 单列竖排，从上到下 |
| 6 | `vertical_stack` | 单列竖排，从上到下 |

> **9:16 长边垂直 → 单列竖排。** 每个 Panel 为全宽横条，不水平分割成窄条。

#### 16:9 横屏

| panel_count | layout_hint | 说明 |
|:--:|:--:|------|
| 3 | `horizontal_strip` | 单行横排，从左到右 |
| 4 | `horizontal_strip` | 单行横排，从左到右 |
| 5 | `horizontal_strip` | 单行横排，从左到右 |
| 6 | `horizontal_strip` 或 `grid_2x3` | 单行过窄时 fallback 为 2行×3列 |

> **16:9 长边水平 → 单行横排。** 每个 Panel 为全高竖条，不垂直分割成矮条。6 panel 时若单行每格 < 240px 宽，fallback 到 `grid_2x3`（2行×3列，先左→右，再上→下）。`grid_2x3` 是受控 6 格布局，不是 dense_grid 回归。

#### layout_hint 枚举

| layout_hint | 适用画幅 | 说明 |
|:--:|:--:|------|
| `vertical_stack` | 9:16 | 单列竖排，从上到下。3-6 panel |
| `horizontal_strip` | 16:9 | 单行横排，从左到右。3-6 panel优先 |
| `grid_2x3` | 16:9 | 2行×3列。仅 6 panel 且单行过窄时 |

#### 旧 layout_hint 兼容

| 旧值 | 9:16 解释 | 16:9 解释 |
|:--:|:--:|:--:|
| `1x3` | `vertical_stack` | `horizontal_strip` |
| `2x2` | `vertical_stack` | `horizontal_strip` |
| `2x3` | `vertical_stack` | `horizontal_strip`（或 6panel→`grid_2x3`） |

> 旧值不直接 FAIL，由 storyboard-renderer ⚠️ WARN 自动解释。新项目 Phase 1 优先写新值。

#### read_order

| layout_hint | read_order |
|:--:|:--:|
| `vertical_stack` | `"从上到下"` |
| `horizontal_strip` | `"从左到右"` |
| `grid_2x3` | `"从左到右，从上到下"`

### Phase 3 执行说明

`storyboard-renderer` 读取第14字段后：

1. **先检查 `schema_version`**：`"panel_density_v2"` → 走新路径；缺失或 v1 → 走 fallback 自动迁移
2. 根据 `panel_count` (3-6) 分配 stage 序列（OPEN/BUILD/PEAK/CLOSE 等）
3. 根据 `layout_hint` 和 `read_order` 布局
4. 根据 `panel_detail_level` 决定每个 Panel 的描述详细程度
5. Panel 是**关键动作节点**，不是固定时间切片

---

### 附录：v1 兼容说明（旧 9 key — deprecated，仅向后兼容）

> **新项目禁止使用以下格式。** 以下仅用于 storyboard-renderer 读取旧项目时的兼容参考。

<details>
<summary>展开 v1 格式（storyboard-renderer 自动迁移，不阻断）</summary>

```json
{
  "scene_complexity": "simple | medium | complex",
  "storyboard_mode": "frame_sampling | sequence_storyboard | dense_grid",
  "panel_interval_s": 1.0,
  "estimated_panel_count": 6,
  "max_panels_per_page": 16,
  "layout_hint": "2x3",
  "read_order": "从左到右，从上到下",
  "panel_detail_level": "normal",
  "reason": "..."
}
```

**v1 自动迁移规则**（由 storyboard-renderer 执行）：
- `scene_complexity=simple → panel_complexity=simple, panel_count=3`
- `scene_complexity=medium → panel_complexity=moderate, panel_count=4`
- `scene_complexity=complex → panel_complexity=complex, panel_count=5`
- 若 `estimated_panel_count ≥ 10` 或 `storyboard_mode=dense_grid` 或 `max_panels_per_page=16 且 estimated_panel_count ≥ 8` → 提升为 `panel_complexity=extreme, panel_count=6`
- `layout_hint` 降级：4×4→2×3, 3×4→2×3
- 追加 reason 后缀：`[AUTO-MIGRATED from v1]`

v1 项目不会 FAIL，storyboard-renderer 以 ⚠️ WARN 继续执行。

</details>

---

## 镜头时长门禁（v2.4 新增）

> **门禁触发时机**：Phase 1 生成分镜表时，每分配完一个镜头的时间码后立即检查。
> 若触发门禁，必须在当前镜头内补充声明或拆镜，不允许带着超长镜头进入下一轮。

### 门禁规则（v2.5 更新：集成 Duration Buffer）

> **v2.5 更新**：门禁现在同时检查 `narrative_duration` 和 `generation_duration`。两者都需满足 Seedance 硬限制。

| 镜头时长 | 门禁动作 | 输出要求 |
|---------|---------|---------|
| **≤ 4s (narrative)** | ⛔ 阻断 | 必须合并到相邻镜头或按 Duration Buffer 规则扩展。detailed 模式下 `generation_duration` 不得低于 5s；rapid 模式不得低于 8s |
| **4s-8s (narrative, detailed)** | ⚠️ 警告 | 自动应用 Duration Buffer：`generation_duration = narrative + (1~2s)` |
| **≤ 8s (narrative, rapid)** | ⛔ 阻断 | rapid 模式下限 8s，narrative 不足 8s 的需要延长 |
| **8-15s (narrative)** | ⚠️ 警告 | 必须二选一：① 拆成多个镜头（推荐）；② 声明 continuation_type = "one_take" |
| **> 15s (narrative)** | 🛑 阻断 | 必须拆分多个镜头，除非明确标记 continuation_type = "indivisible_long_take"（需用户签字确认） |

### 8-15s 处理流程

1. **优先推荐拆镜**：找到自然动作断点（呼吸/转身/道具交接/视线转移），在此处拆成两个镜头
2. **若用户/剧情要求不拆**：在第15字段中设置 continuation_type = "one_take" + 不拆理由 + 续接策略JSON（见下方"长段续接协议"）
3. **输出格式**：第15字段需包含 continuation_type = "one_take" 声明 + 不拆理由 + 续接策略JSON

### > 15s 处理流程

1. **必须拆分**：找到最合理的拆分点（动作将发未发瞬间），拆成 N 个镜头
2. **4s ≤ 子段时长 ≤ 12s**（留缓冲，不卡15s死线，也不短于4s避免碎片）
3. **若确实不可拆**（如"30s长镜头记录调酒全过程"）：
   - 设置 continuation_type = "indivisible_long_take"
   - 需要用户/总导演明确确认
   - 输出 `长段续接协议`（见下方）
4. **阻断机制**：若 > 15s 且未设置 continuation_type = "indivisible_long_take" 也未拆分，Phase 1 不得进入下一步

### 时长计算规则

- 时长 = `时间码[End] - 时间码[Start]`，单位秒
- 跨段镜头按**实际占用时长**计算
- 静止镜头（如"定格3秒"）按实际时长计算，但需在第15字段中设置 continuation_type = "static_hold"

---

## ★ Style Bible 引用（v2.5 新增）

> **v4.3 新增**：Phase 1 必须读取 `p0_style_bible.json`（由 Phase 0.5 生成），将 Style Bible 引用写入 `p1_script.json`。

### 写入位置

在 `p1_script.json` 的根级添加全局字段：

```json
{
  "style_bible_ref": "p0_style_bible.json",
  "style_summary": {
    "main_style": "Film_Noir_Cinematic",
    "render_medium": "3D_CGI_fur_shader",
    "shape_language": "slightly_stylized_non_realistic_proportions",
    "style_lock_block": "SHOT_STYLE: Film Noir puss-in-boots-2 hybrid, ...no cartoon, no claymation, no human hands...Every frame must match this style signature."
  }
}
```

在每个镜头的 field_14 中添加：

```json
{
  "schema_version": "panel_density_v2",
  "panel_complexity": "moderate",
  "panel_count": 4,
  "layout_hint": "vertical_stack",
  "read_order": "从上到下",
  "panel_detail_level": "normal",
  "reason": "...",
  "style_bible_ref": "p0_style_bible.json",
  "style_tags": ["main_style", "render_medium", "lighting_rules"]
}
```

### 读取规则

1. Phase 1 启动时，先检查 `project_index.json → files.p0_style_bible` 是否存在
2. 若存在 → 读取 `p0_style_bible.json`，提取 `main_style` / `render_medium` / `shape_language` / `style_lock_block` / `forbidden_styles` / `lighting_rules`
3. 写入 `p1_script.json → style_summary`
4. 每个镜头的 field_14 写入 `style_bible_ref` + `style_tags`
5. 若 `p0_style_bible.json` 不存在 → Fallback（见兼容性部分）

---

## ★ Duration Buffer / 剪辑余量策略（v2.5 新增）

> **v4.3 新增**：Phase 1 在生成分镜表时必须应用 Duration Buffer 策略，为每个镜头计算 `generation_duration`（实际生成时长）和 `editorial_handle`（剪辑余量）。

### 策略定义

```json
{
  "duration_buffer_policy": {
    "enabled": true,
    "editorial_handle_sec": [1, 2],
    "avoid_fragmentation": true,
    "cut_by_behavior_unit": true
  }
}
```

### 模式映射规则

| 模式 | minimum_generation_duration | preferred_short_shot | preferred_normal_shot | complex_action_shot | maximum_segment |
|:----:|:--------------------------:|:--------------------:|:---------------------:|:-------------------:|:---------------:|
| detailed | 5s | 5-6s | 6-8s | 8-10s | 15s |
| rapid | 8s | 8-10s | 8-12s | 10-15s | 15s |

### narrative_duration → generation_duration 映射表（detailed 模式）

| narrative_duration | generation_duration | editorial_handle | 说明 |
|:-----------------:|:------------------:|:----------------:|------|
| ≤3s | 5-6s | 2-3s | 短不足 5s 的下限，2 个短镜应合并 |
| 4s | 5-6s | 1-2s | 常见调酒动作，延到 5-6s 有剪辑余量 |
| 5s | 6-7s | 1-2s | 正常动作 |
| 6s | 7-8s | 1-2s | 标准中景 |
| 7-8s | 8-10s | 1-2s | 复杂动作或对话 |
| 9-14s | 保留 narrative | 0-1s | 已接近上限，少量余量 |
| 15s | 15s | 0s | Seedance 硬上限，不留余量 |

### narrative_duration → generation_duration 映射表（rapid 模式）

| narrative_duration | generation_duration | editorial_handle | 说明 |
|:-----------------:|:------------------:|:----------------:|------|
| ≤6s | 8s | 2s+ | rapid 模式下限 8s |
| 7-8s | 8-10s | 1-2s | 正常 |
| 9-14s | 9-15s | 0-1s | 少量余量 |
| 15s | 15s | 0s | Seedance 硬上限 |

### 写入 p1_script.json

每个镜头新增以下字段：

```json
{
  "narrative_duration_sec": 4,
  "generation_duration_sec": 6,
  "editorial_handle_sec": 2,
  "duration_policy_reason": "4s narrative action extended to 6s for smoother editing and model stabilization"
}
```

### 与 Seedance 4-15s 硬限制的关系

| 规则 | 兼容说明 |
|------|---------|
| Seedance 最低 4s | ✅ 所有 generation_duration ≥ 5s (detailed) 或 ≥ 8s (rapid)，满足 4s 硬限制 |
| Seedance 最高 15s | ✅ maximum_segment 设为 15s，不留余量 |
| 镜号语义 | ✅ 按行为单元切分，每镜即一个 Seedance 段，不产生超短镜 |

### 完整行为单元切分规则（G1-12）

这是防碎片化的关键规则，详见 G1-12。

1. 不允许把一个连续行为拆成多个 1-3s 微镜头
2. 不允许为了凑镜头数量而切碎动作
3. 优先按完整行为单元切分
4. 每个行为单元都必须有 **起势 → 过程 → 收势**
5. 例如：「拿起摇壶并合上」是一个行为单元；「抛起摇壶并接住」是一个行为单元
6. 「左手拿起摇壶」和「右手合上摇壶盖」如果发生在同一时空连续，应合并为一个行为单元

### critical_prop_candidates 候选字段

> 本轮 Patch A 不实现正式 object_lock_ids，仅新增候选字段供 Patch B 消费。

在每个镜头的 field_15 中新增可选的候选字段：

```json
{
  "continuation_type": "...",
  "first_frame_reference_required": true/false,
  // ... 其余现有 6 个固定顶层 key 不变
  "critical_prop_candidates": [
    {
      "prop_name": "cocktail shaker",
      "reason": "rigid object, high deformation risk, appears in action"
    },
    {
      "prop_name": "product_bottle",
      "reason": "label must remain readable, cylindrical body must not warp"
    }
  ]
}
```

或简化为：

```json
{
  "requires_object_lock_candidates": ["product_bottle", "cocktail_shaker", "jigger"]
}
```

> 正式 `object_lock_ids` 留到 Patch B，由 Phase 2 (scene-asset-judge) 根据 products[] / props[] / action_poses[] 自动生成。

---

## 续接策略统一 Schema（v2.4 升级）

> **协议触发时机**：每个镜头在镜头时长门禁检查后，必须输出第15字段"续接策略"JSON（continuation_type=none 时允许填 `null`）。
> 第15字段覆盖五种续接类型：none（无需续接）/ split_bridge（拆分续接）/ one_take（一镜到底）/ indivisible_long_take（不可拆长镜头）/ static_hold（静态定格）。

### continuation_type 枚举值（5种）

| 值 | 含义 | 触发条件 | first_frame_reference_required |
|-----|------|---------|-----------------------------|
| `none` | 无需续接 | 镜头时长 ≤ 8s，无拆分计划 | —（第15字段填 `null`） |
| `split_bridge` | 拆分续接 | 8-15s 拆镜 / >15s 必须拆，拆成多段 | `true`（Phase 4 需用尾帧作首帧参考） |
| `one_take` | 一镜到底 | 8-15s 用户/剧情要求不拆，声明为一镜到底 | `false` |
| `indivisible_long_take` | 不可拆长镜头 | >15s 确实不可拆，需用户/总导演确认 | `false` |
| `static_hold` | 静态定格 | 静止镜头（如"定格3秒"） | `false` |

### 第15字段 JSON Schema（6个固定顶层key，continue 含5个固定子key）

> **⚠️ 硬约束：第15字段不得省略，也不得用"独立文档"代替。**
> 每个镜头的"续接策略"必须是分镜表第15列的值，格式为 JSON（continuation_type=none 时填 `null`）。
> 禁止输出为独立 `continuation_protocol.json` 文件，禁止在分镜表外单独附加续接文档。

```json
{
  "continuation_type": "none | split_bridge | one_take | indivisible_long_take | static_hold",
  "first_frame_reference_required": true/false,
  "split_reason": "拆分原因（split_bridge 时必填，其余类型填空字符串 \"\"）",
  "tail_frame": "尾帧钩子点（所有非 none 类型必填）",
  "next_first_frame": "下一段首帧参考需求（split_bridge 时必填，其余类型填空字符串 \"\"）",
  "continue": {
    "char_pos": "人物位置（split_bridge 时必填，其余类型可填 \"\"）",
    "action_dir": "动作方向（split_bridge 时必填，其余类型可填 \"\"）",
    "lighting": "光影（split_bridge 时必填，其余类型可填 \"\"）",
    "composition": "构图（split_bridge 时必填，其余类型可填 \"\"）",
    "scene_anchor": "场景锚点（split_bridge 时必填，其余类型可填 \"\"）"
  }
}
```

### 各类型 JSON 示例

#### none（无需续接）→ 第15字段填 null

```json
null
```

#### split_bridge（拆分续接）

```json
{
  "continuation_type": "split_bridge",
  "first_frame_reference_required": true,
  "split_reason": "呼吸间隙，主角从说完台词到等待反应的自然停顿",
  "tail_frame": "尾巴刚抬起正要敲第二下，尚未落下",
  "next_first_frame": "尾巴敲第二下，镜头从尾巴拉到眼镜蛇面部",
  "continue": {
    "char_pos": "吧台前前倾30°",
    "action_dir": "尾巴向下敲",
    "lighting": "烛火在蛇鳞上光斑不变",
    "composition": "尾巴特写→拉到面部",
    "scene_anchor": "吧台木质/烛火/酒瓶"
  }
}
```

#### one_take（一镜到底）

```json
{
  "continuation_type": "one_take",
  "first_frame_reference_required": false,
  "split_reason": "",
  "tail_frame": "调酒师持续倒酒，镜头从手部特写拉到全身（一镜到底）",
  "next_first_frame": "",
  "continue": {
    "char_pos": "",
    "action_dir": "",
    "lighting": "",
    "composition": "",
    "scene_anchor": ""
  }
}
```

#### indivisible_long_take（不可拆长镜头）

```json
{
  "continuation_type": "indivisible_long_take",
  "first_frame_reference_required": false,
  "split_reason": "",
  "tail_frame": "30s长镜头记录调酒全过程，尾帧为成品鸡尾酒特写",
  "next_first_frame": "",
  "continue": {
    "char_pos": "",
    "action_dir": "",
    "lighting": "",
    "composition": "",
    "scene_anchor": ""
  }
}
```

#### static_hold（静态定格）

```json
{
  "continuation_type": "static_hold",
  "first_frame_reference_required": false,
  "split_reason": "",
  "tail_frame": "定格3秒，画面完全静止",
  "next_first_frame": "",
  "continue": {
    "char_pos": "",
    "action_dir": "",
    "lighting": "",
    "composition": "",
    "scene_anchor": ""
  }
}
```

### 尾帧选择原则（⚠️ 核心）

> **尾帧必须选择"动作即将发生但未完成"的瞬间，而不是"动作完全结束"的瞬间。**

| ❌ 错误尾帧（动作已完成） | ✅ 正确尾帧（动作将发未发） |
|------------------------|------------------------|
| 尾巴已敲完台面，静止在台面上 | 尾巴刚抬起正要向下敲，尚未接触台面 |
| 酒杯已放回吧台，静止 | 酒杯刚离手正要下落，尚未触台 |
| 门已完全打开 | 门正要被推开到一半，手仍在门把上 |

**原理**：观众看到"将发未发"的尾帧，会自动脑补"接下来会发生什么"，实现无缝续接。如果尾帧是"已完成"，观众的认知节奏就断了，续接感消失。

### 硬约束与字段名校验规则

> **⚠️ 硬约束：第15字段 JSON 必须包含以下6个固定顶层 key（含 `continue` 对象，其含5个固定子key），缺一不可**
> - `continuation_type`（续接类型，枚举字符串：none/split_bridge/one_take/indivisible_long_take/static_hold）
> - `first_frame_reference_required`（首帧参考信号，布尔值：true/false）
> - `split_reason`（拆分原因，字符串，split_bridge 时必填，其余类型填空字符串）
> - `tail_frame`（尾帧钩子点，字符串，非 none 时必填）
> - `next_first_frame`（下一段首帧参考需求，字符串，split_bridge 时必填，其余类型填空字符串）
> - `continue`（延续要素，对象，含5个固定子key：`char_pos` / `action_dir` / `lighting` / `composition` / `scene_anchor`，split_bridge 时必填，其余类型可填空字符串）
>
> **字段名校验规则**：第15字段只接受上述6个固定顶层key，`continue` 只接受5个固定子key。出现拼写错误（如 `continuation_type` 写成 `type`）或缺失任一key均视为 **FAIL**，必须修正。
> 禁止只写部分字段，禁止用省略号或注释代替未填字段。
> Phase 1 生成分镜表时即必须输出完整JSON；若某字段暂时无法判断，填入最合理的默认值，不得留空或省略。
> 若 `continuation_type = "none"`，第15字段填 `null`（不需要完整JSON）。

### Phase 4 执行信号说明

| first_frame_reference_required | Phase 4 (seedance-director) 行为 |
|------------------------------|-----------------------------------|
| `true` | 必须使用"上一段尾帧高清放大作为下一段首帧参考"提示词规则；读取 `tail_frame` 生成尾帧参考图；读取 `next_first_frame` 和 `continue` 生成下一段首帧提示词 |
| `false` | 不需要尾帧参考；按正常流程生成当前段提示词 |


## 转换流程

1. **声明角色锚定** — 从剧本提取角色的外貌+服装+气质+行为锚点
2. **切分镜头边界** — 按叙事节奏和镜头指示词切分
3. **分配时间码** — 根据总时长和节奏分配每个镜头的时间
4. **镜头时长门禁检查** — 逐镜头检查时长：≤8s放行；8-15s警告（拆镜或设置 continuation_type = "one_take"）；>15s阻断（必须拆分或设置 continuation_type = "indivisible_long_take"）
5. **生成第15字段统一Schema** — 为每段生成第15字段JSON（continuation_type/first_frame_reference_required/split_reason/tail_frame/next_first_frame/continue），continuation_type=none时填`null`
6. **填充13+2字段** — 逐镜头填写所有字段（含行为动机+生命反应+故事板策略+续接策略）
7. **选择衔接手法** — 为每对相邻镜头标注衔接类型
8. **填写行为动机链** — 逐镜头标注触发原因，确保相邻镜动机链接续
9. **检测克制场景生命反应** — 宫殿/等待/对峙类场景必须补充无意识反应
10. **判断故事板策略** — 逐镜头判断 Panel 密度：根据人物动作/景别/出场人物判定 `panel_complexity`(simple/moderate/complex/extreme)，填入第14字段 v2（新项目）或 v1（兼容旧 skill 读取）
11. **输出完整分镜表** — 角色锚定块 + 13+2字段分镜表（含第14字段故事板策略 + 第15字段续接策略）

---

## 示例：产品调酒广告（15秒）

### 【角色锚定】

#### 调酒师
- **外貌**：黑色短发，冷白皮，手指修长
- **服装**：白色衬衫+黑色围裙，袖口卷至小臂
- **气质+语音**：专注沉稳，全程无台词仅手部出镜
- **行为锚点**：右手持瓶时小指微翘

### 13+2字段分镜表

| 时间码 | 镜号 | 镜头名称 | 景别+运镜 | 画面内容 | 人物动作 | 出场人物 | 台词/口型 | 场景 | 音效 | 衔接手法 | 行为动机 | 生命反应 | 故事板策略 | 续接策略 |
|--------|------|---------|----------|---------|---------|---------|----------|------|------|---------|----------|----------|----------|----------|
| [00:00-00:03] | 01 | 氛围建立 | 中景/慢推 | 深色大理石吧台，一瓶蓝色金酒静置冰桶中 | — | — | — | 深色大理石吧台 | 低频环境音 | 动作连续性 | — | — | {"schema_version":"panel_density_v2","panel_complexity":"simple","panel_count":3,"layout_hint":"1x3","read_order":"从左到右，从上到下","panel_detail_level":"normal","reason":"静态氛围镜头，无角色动作，3个关键节点：全景→推近→画外音钩子"} | null |
| [00:03-00:07] | 02 | 调酒展示 | 近景/推近 | 调酒师手部特写，倾斜瓶身倒酒 | 右手持瓶倾斜45°，左手扶杯 | 调酒师 | — | 吧台后方 | 倒酒水声、冰块碰撞 | 动作连续性 | 冰块碰撞声触发手部动作 | 手指随瓶身倾斜微调力度 | {"schema_version":"panel_density_v2","panel_complexity":"moderate","panel_count":4,"layout_hint":"2x2","read_order":"从左到右，从上到下","panel_detail_level":"normal","reason":"手部动作特写，4个关键节点：倾斜→注入→抬杯→微转"} | null |
| [00:07-00:10] | 03 | 产品特写 | 极特写/环绕 | 蓝色酒液注入冰杯，气泡上升 | 持杯轻摇一圈 | 调酒师 | — | 吧台 | 液体流动、气泡声 | VFX桥梁 | 酒液倒入产生气泡物理反应 | 杯壁凝结水珠随摇动滑落 | {"schema_version":"panel_density_v2","panel_complexity":"simple","panel_count":3,"layout_hint":"1x3","read_order":"从左到右，从上到下","panel_detail_level":"normal","reason":"产品特写环绕，3个关键帧：注入→气泡→杯壁水珠"} | null |
| [00:10-00:13] | 04 | 成品展示 | 中景/拉远 | 成品鸡尾酒与蓝色金酒瓶并排 | — | — | — | 纯黑背景 | 音效渐弱 | 节奏密度切换 | 动作完成触发静帧展示 | — | {"schema_version":"panel_density_v2","panel_complexity":"simple","panel_count":3,"layout_hint":"1x3","read_order":"从左到右，从上到下","panel_detail_level":"normal","reason":"静态成品展示，3帧覆盖成品角度变化：产品→并排→退远"} | null |
| [00:13-00:15] | 05 | 黑场结束 | — | 画面渐黑 | — | — | — | — | 心跳声收束 | — | — | — | {"schema_version":"panel_density_v2","panel_complexity":"simple","panel_count":3,"layout_hint":"1x3","read_order":"从左到右，从上到下","panel_detail_level":"compact","reason":"黑场结束，3帧展示渐黑过程：画面收窄→画幅黑边→全黑"} | null |

---

## Phase 1→4 字段映射

分镜表各字段直接填充 seedance-director 的7元素公式：

| 分镜表 → | 7元素 |
|----------|-------|
| 时间码 | → Camera `[00:00-00:05]` |
| 景别+运镜 | → Camera |
| 画面内容 | → Subject + Environment |
| 人物动作 | → Action |
| 出场人物 + 角色锚定 | → Subject |
| 台词/口型(语气) | → Audio:LipSync |
| 场景 | → Environment |
| 音效 | → Audio |
| 衔接手法 | → SSCP/CSLV 协议选择 |
| **行为动机** | → **Action 字段的"触发原因"子项（v2.1新增）** |
| **生命反应** | → **Action 字段的"生命反应"子项（v2.1新增）** |
| **故事板策略** | → **Phase 3 (storyboard-renderer) 直接读取第14字段，不再重新判断。新项目使用 field_14 v2（panel_density_v2）；旧9 key仅兼容。** |
| **续接策略** | → **Phase 4 (seedance-director) 使用第15字段生成"上一段尾帧高清放大作为下一段首帧参考"提示词。包含：continuation_type/first_frame_reference_required/split_reason/tail_frame/next_first_frame/continue（char_pos/action_dir/lighting/composition/scene_anchor）** |

---

## Gotchas

<!-- 2026-05 对标社区发现 -->
- **6字段旧格式缺时间码** → AI自由分配时间→节奏失控。修复：13字段格式强制每个镜头标注 `[MM:SS-MM:SS]`
- **缺角色行为锚点** → 第3镜开始角色动作跳变。修复：角色锚定声明中必须定义1个贯穿特征动作
- **缺台词语气标注** → 生成的口型机械、无情绪。修复：`"(撒娇音)内容"` 格式标注语气
- **缺衔接手法** → 镜头间逻辑断裂。修复：每对相邻镜头必须从6种手法中选择
- **v2.1新增 缺行为动机链** → 动作无原因像摆拍。修复：每个镜头必须标注触发原因，确保相邻镜动机链接续
- **v2.1新增 克制场景无生命反应** → 人物静止像雕塑。修复：宫殿/等待/对峙类场景必须补充1-2项无意识反应
- **v2.5更新 第14字段故事板策略校验规则（原v2.3规则已随v2.5升级）** → 新项目使用 v2 格式（panel_density_v2），第14字段必须包含以下7个key：`schema_version` / `panel_complexity` / `panel_count` / `layout_hint` / `read_order` / `panel_detail_level` / `reason`。`panel_count` 是 v2 正式字段（范围3-6），不是错误字段。旧 v1 9 key（`scene_complexity`/`storyboard_mode`/`panel_interval_s`/`estimated_panel_count`/`max_panels_per_page`等）仅作为兼容格式，storyboard-renderer 会 ⚠️ WARN 自动迁移。只有既不是 v2 7 key、也不是 v1 旧9 key 的未知格式，才视为 FAIL（L1-7）。拼写错误和缺失 key 仍视为结构不完整，必须修正。
- **v2.4新增 镜头时长门禁未触发** → >15s 镜头未拆分也未设置 continuation_type = "indivisible_long_take"，Phase 1 应阻断但放行了。修复：Phase 1 生成分镜表后必须执行镜头时长门禁检查，>15s 且未设置 continuation_type = "indivisible_long_take" 的镜头必须拆分或标记，否则不得进入 Phase 2
- **v2.4新增 长段续接协议尾帧错误** → 尾帧选了"动作已完成"瞬间（如尾巴已敲完台面静止），而非"将发未发"瞬间（尾巴刚抬起正要敲）。修复：尾帧必须是动作即将发生的瞬间，让观众脑补"接下来会发生什么"，实现无缝续接
- **v2.4新增 第15字段续接策略缺key** → Phase 4读取时缺少续接参数，尾帧/首帧参考丢失。修复：第15字段必须包含全部6个固定顶层key（continuation_type/first_frame_reference_required/split_reason/tail_frame/next_first_frame/continue，continue含5个固定子key），缺任一key视为结构不完整，必须补齐
- **v2.4新增 第15字段续接策略字段名拼写错误** → Phase 4读取时JSON解析失败或参数错位。修复：第15字段只接受6个固定顶层key（continuation_type/first_frame_reference_required/split_reason/tail_frame/next_first_frame/continue，continue含5个固定子key），出现拼写错误（如`split_reason`写成`reason`）或别名均视为FAIL，必须修正
- **v2.4新增 转换流程顺序错误** → "镜头时长门禁"未在"分配时间码"后立即执行，或"续接策略生成"未在"填充字段"之前执行。修复：转换流程必须按11步骤顺序执行（声明角色锚定→切分镜头边界→分配时间码→镜头时长门禁检查→生成续接策略→填充13+2字段→选择衔接手法→填写行为动机链→检测克制场景生命反应→判断故事板策略→输出完整分镜表）
- **v2.4新增 示例表格未更新为13+2** → 示例分镜表只到14字段，缺少第15字段"续接策略"，读者会以为输出格式仍是13+1。修复：示例必须展示完整13+2字段（含第15字段"续接策略"列，即使值为null）

## References

- 完整13+2字段模板 + 6种衔接手法: `references/storyboard-format.md`

## Metrics

每次调用后追加:
- `{skill}: {shot_count}, {has_character_anchor}, {transition_types_used}, {field_completeness}, {storyboard_strategy_complete_rate}, {continuation_strategy_complete_rate}`

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v2.4 | 2026-05 | 新增"镜头时长门禁"（≤8s放行/8-15s警告>15s阻断，静态定格除外）；升级"长段续接协议"（拆分原因/尾帧钩子点/下一段首帧参考需求/延续要素：人物位置·动作方向·光影·构图·场景锚点）；尾帧原则：必须选择"动作将发未发"瞬间而非"动作已完成"瞬间 |
| v2.3 | 2026-05 | 13+1字段分镜表，新增第14字段故事板策略（含scene_complexity/storyboard_mode/panel_interval_s/estimated_panel_count/max_panels_per_page/layout_hint/read_order/panel_detail_level/reason）；Phase 1 判断并写入第14字段，Phase 3 只读取执行；Storyboard Strategy 章节明确判断规则（含frame_sampling/sequence_storyboard/dense_grid三模式及dense_grid启用条件/参数计算/超页处理/布局推荐表） |
| v2.2 | 2026-05 | 13字段标准分镜表，含行为动机链+生命反应；6种衔接手法；角色三维锚定声明；Phase 1→4字段映射 |

---

_输出可直接喂给 seedance-director 生成7元素视频提示词（含行为动机链）_
