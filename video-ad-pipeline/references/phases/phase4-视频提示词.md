## Phase 4: 视频提示词生成

> 适配 pipeline v4.2.5+
> 🤖 **SubAgent 执行：** 本 Phase 在 SubAgent 中执行，详见 `../subagent-specs.md`。

### 核心原则

**逐组生成，逐步确认。** 每组视频提示词写完后必须等用户确认/修改，再继续下一组。

### 输入

Phase 1 分镜脚本 + Phase 2 种子词 + Phase 3 参考帧路径（如有）

### 执行步骤

**Step 4.0 — 场景路由确认 + 确认模式选择 + 镜头模式选择（v3.1优化）**

为所有组分配场景原型，向用户展示路由表并确认：

| 组 | 原型 | 理由 | 推荐镜头模式 |
|----|------|------|-------------|
| A | Atmosphere | ... | 一镜到底/多切 |
| B | Atmosphere | ... | 一镜到底/多切 |
| C | Impact | ... | 多切 |
| D | Atmosphere | ... | 一镜到底 |
| E | Reveal | ... | 一镜到底 |

用户确认路由 → **询问确认模式 + 镜头模式：**

> "N组提示词，逐组确认还是我一次出完你统一审？另外，哪些组要一镜到底（单镜头不切），哪些要多切镜？"

- "逐组" → 按 Step 4.N 逐组生成确认（默认，适合精细调整）
- "批量" → 一次性生成全部组，统一展示后批量确认（适合≤5组的项目，效率更高）
- "一镜到底" → 该组启用SSCP（单镜头连贯性协议），提示词格式调整
- "多切镜" → 该组启用CSLV（跨镜逻辑验证），每个切点后强制逻辑锚定

> 💡 **v3.1建议：** 产品展示/氛围镜头优先一镜到底（运镜自然连贯），动作/高潮镜头用多切镜（冲击力强）。

**Step 4.N — 逐组生成视频提示词（N=1,2,3...）**

对每一组，按以下步骤执行：

**4.N.0 七元素完整性预检（v4.0新增）** — 在生成提示词前，自动检查7元素完整性：

| # | 元素 | 检查内容 | 触发条件 |
|---|------|---------|---------|
| ① | Subject | 是否填写？是否含不可变特征+种子词标签？ | 始终检查 |
| ② | Action | 是否填写？是否单一核心连贯动作？ | 始终检查 |
| ③ | Environment | 是否填写？是否含空间位置+画面边界+3个硬质锚点？ | 始终检查 |
| ④ | Camera | 是否填写？景别+运镜+速度是否明确？一镜到底时是否有SSCP衔接词？ | 始终检查 |
| ⑤ | Lighting | 是否填写？是否含三层光结构（源+行为+色调）？是否含hex色值？ | 始终检查 |
| ⑥ | Style | 是否填写？是否含画质+美学风格+胶片质感？ | 始终检查 |
| ⑦ | Audio | 是否填写？是否含环境音+动作音+重点音？ | 始终检查 |

检查不通过 → 阻塞进入4.N.1，先修正缺失元素。

**4.N.1 生成提示词** — 调用 [seedance-director]，生成本组双语JSON提示词：

- **7元素公式：** Subject → Action → Environment → Camera → Lighting → Style → Audio
- **@引用规则：** 见顶部 [@引用铁律](#引用铁律全局规则) — 图片模式下每个Shot提示词开头必须包含本Shot引用的@素材标签
- **EN提示词** — 7元素内联格式
- **ZH提示词** — 对应中文版，≤1800字符
  > ⚠️ **ZH提示词有硬限制。** Seedance 2.0 要求 ZH 提示词 ≤1800 字符，超出会导致生成失败。
  > 🔧 **自动截断工具待开发：** 检测 ZH 提示词长度，超长时自动裁剪（保留7元素核心信息，优先保留 Subject/Action/Environment）。
- **时间戳标注** — 每个镜头切换点标注 `[MM:SS]`

**7元素提示词结构（v3.1替代旧3段式）：**

```
@Image1 @Image3 @Image4
Subject: [主体精准描述，含不可变特征+种子词标签]
Action: [单一核心连贯动作，含物理细节]
Environment: [空间位置+画面边界+3个硬质锚点]
Camera: [景别+运镜+速度，一镜到底时加SSCP衔接词]
Lighting: [三层光结构：源+行为+色调，含hex色值]
Style: [画质+美学风格+胶片质感]
Audio: [环境音+动作音+重点音]
```

> ⚠️ **7元素结构较复杂。** 需同时填写7个元素，每个元素有特定格式要求，新手容易遗漏。
> 🔧 **模板工具待开发：** 提供7元素填写模板（含每个元素的格式示例+常见错误），或开发自动填充工具（从Phase 3提示词自动提取元素）。

**旧3段式映射（兼容）：**
| 旧段 | 对应新元素 |
|------|-----------|
| Style & Mood | Camera + Lighting + Style |
| Dynamic Description | Subject + Action + Camera |
| Static Description | Environment + Lighting |

**★ ACTION_POSES 增强（v4.2.5+ Asset-C 新增）** — Seedance D 类 ACTION 读取 segment-storyboard 传入的 `ACTION_POSES`（含 `action_complexity`）：

- `simple` 动作：只写意图 + 结果，必要时写 `PACE: {timing_note}`
- `moderate` 动作：起始 → 过程 → 结束，追加 `BODY: {force_chain} drives {方向}` + `PACE: {timing_note}`
- `complex` 动作：起始 → 预备 → 发力过程 → 结束，追加 `BODY` / `PACE` / `MOTION_CAMERA`
- 无 `action_poses` 时：回退为 `[意图→过程→结果三段式]`，不追加新行，不阻断

4.N.1a 自动优化（v3.0 · v3.14扩展至5项 · 无需用户确认自动执行）

生成提示词后，立即自动应用以下优化，不问用户：

| # | 优化项 | 操作 | 理由 | 触发条件 |
|---|--------|------|------|---------|
| ① | **antislop清洗** | 移除antislop列表中的词（beautiful, stunning, masterpiece等） | Seedance不敏感甚至反效果 | 始终执行 |
| ② | **contact shadow注入** | Environment段末尾追加接触阴影描述 | 实战6/6 Shot系统性缺失 | 始终执行 |
| ③ | **双重对比验证** | 检查每个切点的景别+运镜是否同时变化（仅多切镜模式） | 不通过则自动调整运镜描述 | 始终执行 |
| ④ | **★ 首帧保留声明** | Lighting/Style段追加"保持首帧画面的视觉风格和光影结构完全不变" | 避免风格词稀释动作权重 | 仅图生视频模式 |
| ⑤ | **★ 时间线分段检查** | 检测提示词中同时≥3个独立动作 → 自动转换为[0-Ns]/[N-Ms]时间段格式 | 避免动作稀释，算力精准投放 | 当动作数量≥3时 |

> ⚠️ **第⑤项触发条件说明：** "动作数量≥3" 包括"同一时间轴内的多个连续动作"。例如：猫连续执行"取瓶→敲台→摇壶"=3个动作，满足触发条件。

自动优化后，如果③验证不通过，自动调整后再验证一次。最多自动调整2次，仍不通过则标记⚠️展示给用户。

**4.N.1b 漂移强化注入（v3.0 · 自动执行）**

根据Phase 2的漂移预警配置：
- 当前Shot编号 ≥ 角色的 `identity_reinforcement_trigger` → 自动追加 `reinforcement_prompt`
- 当前Shot编号 ≥ 2×`identity_reinforcement_trigger` → 自动追加 `reinforcement_prompt` + hex色值显式注入
- 每个Shot（除首镜外）→ 自动追加 `PREV_SHOT_ANCHOR`

**4.N.1c @引用完整性检查（自动执行）**

> 见顶部 [@引用铁律](#引用铁律全局规则)。

**图片模式：** 自动检查提示词开头是否有@引用标签，引用的@ImageN是否对应本Shot内容，同一角色跨Shot是否每次重新引用。缺失 → 自动补入。

**纯文字模式：** 自动检查提示词中是否有完整种子词描述、产品尺寸是否重复3次以上、hex色值是否显式注入。缺失 → 自动补入。

⚠️ **SSCP/CSLV协议自动检测+自动修复工具待开发（v4.1）。** 当前需AI根据经验判断应用SSCP/CSLV协议。自动检测+自动修复功能将在v4.1中集成。

**4.N.1d SSCP/CSLV协议执行（v3.1新增 · 自动执行）**

根据Step 4.0确认的镜头模式：

**一镜到底模式（SSCP激活）：**
- ✅ Prompt开头声明：`一镜到底运镜，全程无剪辑断点`
- ✅ 路径导航式运镜：`推近至特写 → 顺滑过渡环绕 → 自然衔接后拉至全景`
- ✅ 每处运镜变化点使用衔接词：`自然衔接` / `顺滑过渡` / `流畅衔接`
- ✅ 速度约束：`全程运镜丝滑连贯、速度均匀不卡顿`
- ✅ 物理约束：`人物比例符合现实世界物理规律`
- ✅ 动作-运镜耦合：每个运镜变化有叙事动机（角色动作触发镜头运动）

**多切镜模式（CSLV激活）：**
- ✅ 每个切点后3项锚定：空间重锚（谁在哪朝哪）+ 道具状态 + 光源确认
- ✅ 180°规则强制：切前后运动方向一致
- ✅ 因果词连接：切后动作是切前动作的逻辑后果
- ✅ 双重对比验证通过

**4.N.1e ★ 运镜方向唯一性校验（v3.14新增 · 自动执行）**

生成提示词后，自动扫描运镜词汇检测对立冲突：

```
冲突检测表：
├─ "手持晃动" + "平滑推轨"    → ❌ 冲突 → 提示用户二选一
├─ "快速摇镜" + "极其缓慢"    → ❌ 冲突 → 提示用户二选一
├─ "极速运动" + "慢动作升格"  → ❌ 冲突 → 提示用户二选一
├─ "无人机环绕" + "固定机位"  → ❌ 冲突 → 提示用户二选一
└─ "肩扛拍摄" + "轨道滑行"    → ❌ 冲突 → 提示用户二选一

降级规则：无运镜描述的静态镜头 → 跳过；明确多阶段时间线分段（如[0-2s]手持/[2-5s]推轨）→ 不视为冲突
```

> 运镜冲突是系统性翻车源，原文§50指出"强行中和→生成平庸PPT式运镜"。

**4.N.2 双重对比验证** — 检查本组内每个切点：
- 景别是否变化？
- 运镜是否变化？
- 两者必须同时变化才算通过

> 注：此验证已在4.N.1a自动执行过一次。此处为最终确认。

**4.N.3 展示提示词** — 将本组完整双语JSON + 双重对比验证结果展示给用户。

**4.N.4 等待用户确认** — 用户可能：
- ✅ "没问题" / "下一组" → 保存本组，继续下一组
- ✏️ "修改xxx" → 按用户要求修改本组提示词，重新展示，再次确认
- 🔄 "重新生成这组" → 基于相同输入重新编写，再次确认
- ⏭️ "跳过" → 标记本组为跳过

**4.N.5 记录确认结果** — 将用户确认的最终版提示词追加到输出文件。

**4.N.6 ★ 导出本段JSON（v3.7新增 · 自动执行）**

用户确认本组后，自动执行：

1. **创建段提示词JSON文件** — 输出到 `{品牌}_提示词库/` 文件夹
2. **文件命名**：`seg_{组}_{镜号}.json`，如 `seg_A_01.json`
3. **JSON内容** — 按 `templates/segment-prompt-schema.json` 结构填充：

```json
{
  "segment_id": "seg_A_01",
  "group": "A",
  "shot_number": 1,
  "timecode": "00:00-00:05",
  "duration_sec": 5.0,
  "scene_prototype": "Atmosphere",
  "mode": "one_shot",
  "required_assets": {
    "at_images": [
      {"ref_tag": "@Image1", "filename": "@Image1_CAT_BARTENDER.png", "content": "角色定妆照：橘猫酒保正面全身", "source": "phase3_single_frame"},
      {"ref_tag": "@Image3", "filename": "@Image3_BLUE_GIN_BOTTLE.png", "content": "产品图：FELIPEGARI蓝金酒50ml白底", "source": "phase3_single_frame"}
    ],
    "at_video": null,
    "at_audio": "@Audio1",
    "seed_words_summary": ["[CHAR:ORANGE_TABBY_BARTENDER]", "[PRODUCT:BLUE_GIN_50ML]", "[SCENE:DARK_BAR]"]
  },
  "prompt_en": "@Image1\nSubject: ...",
  "prompt_zh": "主体: ...",
  "references": { "at_images": ["@Image1", "@Image3"], "at_audio": "@Audio1" },
  "seven_elements": { "subject": {...}, "action": {...}, ... },
  "emotion": { "value": 7, "beat_type": "emotional", "beat_label": "情绪" },
  "quality": { "antislop_clean": true, "contact_shadow": true, ... },
  "status": "confirmed",
  "generated_at": "2026-05-15T17:30:00+08:00",
  "version": 1
}
```

**4. 更新索引文件** — 追加本段记录到 `{品牌}_提示词库/_index.json`：

```json
{
  "project": "FELIPEGARI",
  "pipeline_version": "3.7",
  "total_segments": 5,
  "total_duration_sec": 30.0,
  "generated_at": "2026-05-15T17:30:00+08:00",
  "segments": [
    {"id": "seg_A_01", "group": "A", "timecode": "00:00-00:05", "mode": "one_shot", "status": "confirmed"},
    {"id": "seg_B_01", "group": "B", "timecode": "00:05-00:10", "mode": "one_shot", "status": "confirmed"},
    ...
  ]
}
```

**文件夹结构：**
```
{品牌}_提示词库/
  ├── _index.json              # 主索引文件
  ├── seg_A_01.json             # A组镜1
  ├── seg_B_01.json             # B组镜1
  ├── seg_C_01.json             # C组镜1
  ├── seg_D_01.json             # D组镜1
  └── seg_E_01.json             # E组镜1
```

### 逐组执行顺序

```
场景路由表 + 镜头模式（一镜到底/多切镜）→ 用户确认 ✅
    ↓
组A双语JSON + SSCP/CSLV + @引用 + 7元素验证 → 展示 → 用户确认 ✅ → 保存 + ★导出JSON
    ↓
组B双语JSON + SSCP/CSLV + @引用 + 7元素验证 → 展示 → 用户确认 ✅ → 保存 + ★导出JSON
    ↓
组C双语JSON + SSCP/CSLV + @引用 + 7元素验证 → 展示 → 用户确认 ✅ → 保存 + ★导出JSON
    ↓
组D双语JSON + SSCP/CSLV + @引用 + 7元素验证 → 展示 → 用户确认 ✅ → 保存 + ★导出JSON
    ↓
组E双语JSON + SSCP/CSLV + @引用 + 7元素验证 → 展示 → 用户确认 ✅ → 保存 + ★导出JSON
    ↓
全部确认 → 生成7元素完整性总表 + @引用映射表 + SSCP/CSLV合规表 + ★JSON索引 → Phase 4 完成
```

**可选辅助工具：**

| 工具 | 用途 |
|------|------|
| [seedance2-prompt] | 7大专业模板 + 负向词库 + 运镜速查表 |
| [seedance-assistant] | fast/pro/debug模式 + 诊断 |
| [prompt-architect] | 通用提示词优化（27框架） |

### 输出

- 5组双语JSON提示词（逐组确认的最终版）
- ★ `{品牌}_提示词库/` 文件夹 — 每段独立JSON + `_index.json` 索引
- 场景原型路由表 + 镜头模式表（一镜到底/多切镜）
- 双重对比验证总表（含时间戳，仅多切镜组）
- 7元素完整性总表（v3.1）
- @引用映射表（v3.1）
- SSCP/CSLV合规表（v3.1）
- 种子词速查表
- 合并文件：`{品牌}_Seedance2视频提示词_V{版本号}.md`

### 质量门控

- [ ] ZH提示词≤1800字符
- [ ] 每个切点双重对比验证通过（仅多切镜组）
- [ ] 时间戳覆盖所有镜头切换点
- [ ] 产品尺寸在每个出现段中锁死
- [ ] **v3.0** antislop列表词已清除
- [ ] **v3.0** 每段Environment有contact shadow描述
- [ ] **v3.0** 超过漂移阈值的Shot有reinforcement_prompt
- [ ] **v3.0** 每个Shot（除首镜外）有PREV_SHOT_ANCHOR
- [ ] **v3.1** 7元素完整（Subject/Action/Environment/Camera/Lighting/Style/Audio）
- [ ] **v3.1** 图片模式下每个Shot提示词开头有@引用标签；纯文字模式下每个Shot有完整种子词描述
- [ ] **v3.1** 一镜到底组SSCP 5规则全部满足
- [ ] **v3.1** 多切镜组CSLV 4验证全部通过

> ⚠️ **质量门控（G5）较复杂。** 需检查12个项目，全部通过才能进入Phase 5，新手容易遗漏其中一项。
> 🔧 **自动门禁检查工具待开发：** 提供质量门控检查清单（含每项检查要点+常见错误），或开发自动检查工具（根据Phase 4输出自动检查门控项）。

---

## 12大场景模板索引（P1.3 · dexhunter 2.6 完整收录）

> 基于 dexhunter/seedance2-skill 的 12 类核心场景模板。
> Phase 4 编写提示词时，按当前组场景原型选用对应模板。
>
> ⚠️ v3.10: 场景 #2-#5, #12 依赖 Phase 6 视频生成执行能力，相关协议已归档至 graveyard。

| # | 场景名称 | 核心用途 | 模板文件 |
|---|----------|---------|---------|
| 1 | 角色一致性场景 | 通过锚定参考图片保持多镜头下角色形象统一 | [sscp-cslv.md](../protocols/sscp-cslv.md) |
| 2 | 运镜精准复刻场景 | 参考现有视频的运镜效果生成同运镜的新视频 | 📋 [graveyard/continuation-extension.md](../../prompt_library/graveyard/continuation-extension.md) |
| 3 | 创意/特效复刻场景 | 复刻参考视频的转场、广告创意、视觉特效 | 📋 [graveyard/video-editing.md](../../prompt_library/graveyard/video-editing.md) |
| 4 | 视频延长场景 | 向前/向后延长已有视频的时长 | 📋 [graveyard/continuation-extension.md](../../prompt_library/graveyard/continuation-extension.md) |
| 5 | 视频编辑（修改已有视频） | 保留原视频大部分内容，定向修改特定元素 | 📋 [graveyard/video-editing.md](../../prompt_library/graveyard/video-editing.md) |
| 6 | 音乐卡点场景 | 实现画面与音频节奏的精确同步 | [style-quality-modifiers.md](../resources/style-quality-modifiers.md) |
| 7 | 对话与声音演绎场景 | 包含角色对话、情绪、声音表现的视频创作 | [style-quality-modifiers.md](../resources/style-quality-modifiers.md) |
| 8 | 一镜到底场景 | 生成连续无剪辑的长镜头视频 | [sscp-cslv.md](../protocols/sscp-cslv.md) |
| 9 | 电商/产品展示场景 | 产品广告、360度展示等电商类视频创作 | [camera-presets.md](../resources/camera-presets.md) |
| 10 | 科普/教育内容场景 | 医学科普、知识讲解类可视化视频创作 | — |
| 11 | AI短剧/漫改场景 | 漫画分镜演绎、短剧分镜头脚本生成 | — |
| 12 | 视频融合/续写场景 | 多视频衔接融合、内容续写 | 📋 [graveyard/continuation-extension.md](../../prompt_library/graveyard/continuation-extension.md) |

### 6类通用提示词模版（来自模板库）

| # | 模版名称 | 适用时长 | 模板文件 |
|---|----------|---------|---------|
| T1 | 15秒产品广告片模版 | 15s | [camera-presets.md](references/resources/camera-presets.md) |
| T2 | 15秒短剧片段模版 | 15s | — |
| T3 | 13秒舞蹈视频模版 | 13s | — |
| T4 | 15秒风光卡点剪辑模版 | 15s | [style-quality-modifiers.md](references/resources/style-quality-modifiers.md) |
| T5 | 15秒仙侠/奇幻模版 | 15s | — |
| T6 | 15秒科普动画模版 | 15s | — |

---

## 角色一致性专项模板（P1.4 · dexhunter 2.6.1 + seedanceai.cc）

> 仅依赖文字种子词时，角色/产品在 3+ 镜头后必然漂移。
> 本模板提供多层防御体系，替代单一的 `PREV_SHOT_ANCHOR`。

### 防御层级（4层）

| 层级 | 技术 | 适用 | 强制级别 |
|------|------|------|-----------|
| L1 | **锚点主图方法** | 有参考图时 | P0 |
| L2 | **@Image 引用强制** | 图片模式 | P0 |
| L3 | **reinforcement_prompt** | Shot ≥ drift_trigger | P1 |
| L4 | **hex 色值显式注入** | Shot ≥ 2×drift_trigger | P1 |

### 锚点主图方法（L1）

```
角色一致性锚点主图设置：
- 上传角色定妆照（正面全身）作为 @Image1
- 上传角色操作姿态图作为 @Image2
- 每段提示词开头强制引用：@Image1 @Image2
- 无参考图时：Subject 段重复完整外观描述（≥2次）
```

### 身份漂移排查表（出现不一致时执行）

| 检查项 | 常见问题 | 修复 |
|---------|---------|------|
| 面部特征 | 眼睛颜色/脸型变化 | 追加 `facial features: [具体描述]` |
| 服装颜色 | hex 色值未注入 | Subject 段显式写 `hex:#xxxxxx` |
| 体型比例 | 镜头畸变导致 | Camera 段加 `physical proportions maintained` |
| 道具绑定 | 角色手持物跳变 | Action 段显式描述手持物状态 |

### 与 Phase 2 种子词的配合

| Phase 2 输出 | Phase 4 用法 |
|-------------|-------------|
| `CHAR_xxx` 种子词 | 每段 Subject 段末尾追加标签 |
| `visual_anchors` | 提取不可变属性，注入 Subject 段 |
| `drift_warning` | 超过阈值时自动追加 `reinforcement_prompt` |
| `identity_reinforcement_trigger` | 自动判断追加时机（默认 Shot 3） |

---

## 6步标准化创作工作流（P1.5 · dexhunter 2.8）

> 替代"直接生成提示词"的盲目做法。
> 每个组的提示词生成，严格按这 6 步执行。

| 步骤 | 名称 | 具体操作 | 输出 |
|------|------|---------|------|
| ① | **明确目标** | 确认本组视频类型（广告/短剧/MV/科普） | 场景原型确认 |
| ② | **了解素材** | 确认已上传图片/视频/音频的数量、类型、尺寸 | 素材清单 |
| ③ | **分配角色** | 为每个素材指定用途（首帧/尾帧/角色参考/运镜参考/BGM） | @引用映射表 |
| ④ | **构建提示词** | 按 7 元素公式填写：Subject→Action→Environment→Camera→Lighting→Style→Audio | 完整提示词草稿 |
| ⑤ | **检查约束** | 对照约束清单（文件数≤12、无写实人脸、时长4-15s） | 合规检查表 |
| ⑥ | **优化打磨** | 消除歧义，确保每个@引用都有明确作用说明，无冲突指令 | 最终提示词 |

### Step ④ 详细：提示词构建规范

```
@Image1 @Image3 @Image4
Subject: [主体描述，含不可变特征 + 种子词标签，重复2次]
Action: [单一核心连贯动作，含物理细节，≤3个动作]
Environment: [空间位置 + 画面边界 + 3个硬质锚点]
Camera: [景别 + 运镜 + 速度，一镜到底时加SSCP衔接词]
Lighting: [三层光结构：源 + 行为 + 色调，含hex色值]
Style: [画质 + 美学风格 + 胶片质感]
Audio: [环境音 + 动作音 + 重点音，BGM参考 @Audio1]
```

### Step ⑤ 详细：约束检查清单

| # | 检查项 | 硬限制 | 失败处理 |
|---|---------|---------|---------|
| 1 | 总文件数 | ≤12 | 删减非关键参考图 |
| 2 | 写实人脸 | 不可上传 | 换为动漫风/素描风参考 |
| 3 | 单段时长 | 4-15s | 拆分段或合并 |
| 4 | ZH 提示词 | ≤1800 字符 | 裁剪冗余描述 |
| 5 | 7 元素完整性 | 缺一不可 | 补完再提交 |
| 6 | @引用完整性 | 每段开头必须有 | 自动补入 |

---

> 完整版本历史见 changelog.md
