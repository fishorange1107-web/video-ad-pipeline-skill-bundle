## Phase 2: 资产拆解

> 适配 pipeline v4.2.5+
> 🤖 **SubAgent 执行：** 本 Phase 在 SubAgent 中执行，详见 `../subagent-specs.md`。

### 输入

Phase 1 输出的分镜脚本 + 产品信息

### 执行步骤

调用 [scene-asset-judge]，执行：

1. **角色设定** — 提取所有人物，生成CHAR_xxx种子词（外貌/服装/体型）
2. **场景设定** — 提取所有场景，生成SCENE_xxx种子词（空间/光线/氛围）
3. **产品设定** — 提取所有产品，生成PRODUCT_xxx种子词（外观/尺寸/标签）
4. **道具清单** — 提取所有道具，生成PROP_xxx种子词
5. **★动作参考需求分析（v4.2.5 Asset-A 补丁落地）** — 从分镜表提取每镜关键动作，拆解为完整动作链，生成 `action_poses[]`，写入 `p2_assets.json` 根级（由 scene-asset-judge Step 5 执行）
6. **★机位视角映射（v4.2.5 Asset-A 补丁落地）** — 按镜头语言规划表归并相同机位，生成 `shot_angles[]`，写入 `p2_assets.json` 根级（由 scene-asset-judge Step 6 执行）
7. **资产清单** — 列出需要生成的参考帧提示词（场景机位/动作参考/角色/道具/色彩）
8. **一致性预检** — 检查跨镜头一致性风险
9. **漂移预警配置（v3.0新增）** — 为每个角色/场景设定漂移阈值+强化锚定点

**v3.0 角色定义升级要点：**
- 角色JSON必须包含 `visual_anchors`：不可变属性 + hex色值 + 每帧必须出现的3项特征
- 角色JSON必须包含 `drift_warning`：典型漂移信号 + 强化提示词
- 角色JSON必须包含 `identity_reinforcement_trigger`：第N镜后自动追加reinforcement_prompt
- 服装颜色必须提供hex色值（避免"burgundy"等模糊描述导致色偏）
  > ⚠️ **hex色值需手动获取。** 当前无自动取色工具，需AI从产品图/角色参考图中手动提取主色hex值。
  > 🔧 **自动取色工具待开发：** 从参考图中自动提取主色hex值（可用 color-thief 等算法）。
- 场景JSON必须包含 `visual_anchors`：不可变元素 + 每帧必须出现的2项特征

**v4.2.5+ Asset-A 数据契约要点：**
- `p2_assets.json` 根级新增 `action_poses[]`（10必填+2推荐字段），由 scene-asset-judge Step 5 生成，storyboard-renderer 读取并填入 REF_PROMPT
- `p2_assets.json` 根级新增 `shot_angles[]`（11必填+1条件字段），由 scene-asset-judge Step 6 生成，storyboard-renderer 读取并填入 BACKGROUND VIEW
- `p2_assets.json` 顶层含 `_data_contract_version: "0.2"`，下游 L2-8 据此判断是否进入 Fallback
- ★ Asset-C 新增：`action_complexity`（simple/moderate/complex，必填）；`body_mechanics`（分级阻断——simple→推荐/moderate→WARN/complex→BLOCK）；`prop_contact_points` / `timing_note`（推荐）；`reference_prompt_hint`（增强版——压缩进 force_chain + prop_contact + timing 信息）

**详细格式见 [scene-asset-judge] v2.0 角色JSON模板**

**展示结果 → 用户确认**

将种子词+资产清单+一致性预检结果展示给用户，等待确认：
- ✅ "没问题" → 进入 Step 2.5 生成资产提示词
- ✏️ "修改xxx种子词" → 按要求修改，重新展示
- ⚠️ 一致性预检有WARN → 向用户说明风险，确认是否接受

**Step 2.4 — @引用编号分配（关键步骤）**

> ⚠️ 注意：请使用标准 @引用编号 格式（@ImageN / @SCENE_N / @CHAR_N / @PRODUCT_N / @PROP_N）

**模式判断（二元）：**
- 有 API key / 会生图 → **图片模式**：分配 @ImageN 编号，建立素材引用映射表
- 无 API key 且不会生图 → **纯文字模式**：不分配 @ImageN，仅建种子词

**图片模式 — 素材引用映射表模板：**
```
@Image1  | P0 | scene_angle    | behind_bar     | 吧台后空景提示词
@Image2  | P0 | scene_angle    | entrance_pov   | 入口POV空景提示词
@Image3  | P0 | scene_angle    | front_of_bar   | 吧台前空景提示词
@Image4  | P0 | scene_angle    | overhead       | 俯拍空景提示词
@Image5  | P0 | action_pose    | 取瓶敲台        | 动作参考提示词
@Image6  | P0 | action_pose    | 双爪摇壶        | 动作参考提示词
...
@Image10 | P1 | character      | 橘三视图        | 角色定妆照提示词
@Image11 | P1 | character      | 橘擦杯          | 角色姿态提示词
...
@Image14 | P2 | prop           | 调酒器具        | 道具提示词
@Image15 | P2 | color_script   | 色彩渐变        | 色板提示词
```

**分配规则（简要）：**
- ref_type 取值：`scene_angle` / `action_pose` / `character` / `prop` / `color_script`
- 优先级 P0：场景机位 + 动作参考（Phase 3 急需的背景和动作参考）
- 优先级 P1：角色参考（角色一致性锚定）
- 优先级 P2：道具 + 色彩参考（辅助完善）
- 每个角色 1 张四合一参考板；编号分配后不可变更；映射表写入 `p2_assets.json → image_map[]`

**展示映射表 → 用户确认**
- ✅ "没问题" → 继续Step 2.5
- ✏️ "调整编号/增加参考" → 按用户要求调整

**Step 2.5 — 资产参考图提示词生成**

> 旧版 v3.19 自由文本资产提示词流程已由 Asset-B 五类模板替代，当前执行以新版 Step 2.5 为准。

---

## Step 2.5: 资产参考图提示词生产（v4.0 合并入 Phase 2）

> 按 Asset-B 五类模板（P0场景空景 / P0动作参考 / P1角色参考板 / P2道具参考 / P2色彩板）产出资产参考图提示词。
> **所有产出均为提示词文本**，不调用API生图。提示词存入项目，后续可根据需要切换为生图模式。

### 输入

- 镜头语言规划表（Phase 1 Step 1.5 产出）
- 种子词 + action_poses + shot_angles（Phase 2产出）
- @引用编号分配表（Phase 2 Step 2.4产出）

### 执行步骤

**Step 2.5.1 — 格式样本前置确认**

先输出第1个场景机位空景提示词作为格式样本，展示给用户确认：
- ✅ "格式OK，继续" → 继续批量产出
- ✏️ "调整xxx" → 按要求修改格式，重新展示

**Step 2.5.2 — P0 场景机位空景提示词（批量）**

> 完整模板见 `scene-asset-judge/references/asset-prompt-templates.md` 模板 1。旧版 v3.19 自由格式模板已废弃。
>
> 数据来源：`shot_angles[]`（camera_position / visible_elements / spatial_anchors / lighting_anchor / scale_reference / background_lock_items / reference_prompt_hint）。

> ⚠️ **相同机位可能冗余。** 若多个镜号共用同一机位（如镜01+镜03都用 behind_bar），可能生成多张相似空景图。
> 🔧 **相同机位合并逻辑待开发：** 检测 shot_angles 中重复机位，合并为1张空景提示词（标注"用于镜01,03,05"）。

**Step 2.5.3 — P0 动作参考图提示词（批量）**

> 完整模板见 `scene-asset-judge/references/asset-prompt-templates.md` 模板 2。旧版 v3.19 自由格式模板已废弃。
>
> 数据来源：`action_poses[]`（start_pose / motion_process / end_pose / body_mechanics / props_involved / reference_prompt_hint）+ `visual_anchors`。

**Step 2.5.4 — P1 角色参考板提示词（★ Asset-B 新增）**

> 每角色 1 张**四合一参考板**（正面/侧面/背面/场景姿态），含 7 项元数据声明块。不拆成 4 张独立图。完整模板见 `scene-asset-judge/references/asset-prompt-templates.md` 模板 3。
>
> 数据来源：`visual_anchors` / `color_hex` / `signature_props` / 首个 P0 action_pose 的 `end_pose`。

**Step 2.5.5 — P2 道具参考图提示词（★ Asset-B 新增）**

> 每个道具/产品 1 段 flat lay 提示词，含比例参照（按资产类型选择：瓶类→参照线，小件→网格，扁平→尺寸标注）。禁止项不含裸 "text"，保留产品标签/logo/包装文字。完整模板见 `scene-asset-judge/references/asset-prompt-templates.md` 模板 4。
>
> 数据来源：`props[]` / `products[]`（name / hex / material / dimensions）。

**Step 2.5.6 — P2 色彩板提示词（★ Asset-B 新增）**

> 1 段色板提示词，汇总全部 hex 色值。色块等大正方形，纯白背景，无渐变/文字/阴影。完整模板见 `scene-asset-judge/references/asset-prompt-templates.md` 模板 5。
>
> 数据来源：全部 `color_hex` / `hex_dominant` / `hex`。

**Step 2.5.7 — 展示全部提示词 → 用户确认**

将所有资产参考图提示词展示给用户：
- ✅ "没问题" → 保存输出，进入 Phase 3
- ✏️ "修改xxx" → 按要求修改

### 资产生成顺序

```
P0 场景机位（4张）→ 格式确认 → P0 动作参考（5张）→ P1 角色参考板（N张）→ P2 道具参考（N张）→ P2 色彩板（1张）
   ↓                ↓                 ↓                    ↓                   ↓
 用户确认格式    用户确认场景     用户确认动作        用户确认角色         用户确认道具+色彩
```

> 如遇大批量项目，P0+P1+P2全量确认后再进入Phase 3，避免反复切换。

### 输出

| 产出 | 格式 | 说明 |
|------|------|------|
| `p2_assets.json` | JSON | ★ Asset-A 主数据文件：action_poses[] + shot_angles[] + _data_contract_version: "0.2" + 角色/场景/种子词/资产清单 |
| `p2_asset_prompts.md` | Markdown | ★ Asset-B 资产参考图提示词：5 类模板（P0 场景空景 / P0 动作参考 / P1 角色参考板 / P2 道具参考 / P2 色彩板），每段含 7 项元数据声明块。通过 `files.p2_asset_prompts` 索引 |
| 素材引用映射表 | JSON（`p2_assets.json → image_map[]`） | @ImageN 编号 + ref_type + 优先级 + 用途。**必须覆盖 P0-P2 全部 @ImageN**（ref_type: scene_angle / action_pose / character_sheet / prop_reference / product_reference / color_palette） |

### 与后续Phase的信息流向

```
Step 2.5 资产参考图提示词
    ↓ Phase 3 每镜的背景描述 + 动作参考
Phase 3 每个PANEL的 info strip 标注 BACKGROUND VIEW + REF_PROMPT
    ↓
Phase 4 (如有API key，可调用生图)
```

### 质量门控

- [ ] P0 场景机位提示词覆盖所有 shot_angles（每机位≥1个）
- [ ] P0 动作参考提示词覆盖所有 action_poses（每关键动作≥1个）
- [ ] **v4.2.5+** `_data_contract_version = "0.2"` 已写入 p2_assets.json（⚠️ WARN——旧项目豁免）
- [ ] P1 角色参考板为每角色 1 张四合一参考板（正面/侧面/背面/场景姿态）
- [ ] P2 道具/色彩提示词补充完整
- [ ] 所有提示词不含 @引用标签（GPT Image 2 语法，仅 Phase 4 Seedance 使用）
- [ ] 输出形态使用 `aspect` + `resolution_hint` 通用规格，不绑定 `--size` / `--quality` 工具参数

> ⚠️ **输出规格说明：** 所有资产参考图提示词均为文本输出，不调用API生图。输出参数使用通用格式（aspect: {aspect_ratio}, resolution_hint: 4K），不绑定 GPT Image 2 或其他工具的特定参数语法。

---

### 输出

| 产出 | 格式 | 说明 |
|------|------|------|
| 角色种子词 | `[CHAR:NAME]` 完整描述 | 含 `action_poses` |
| 场景种子词 | `[SCENE:NAME]` 完整描述 | 含 `shot_angles` |
| 光影种子词 | `[LIGHT:NAME]` 完整描述 | |
| 产品种子词 | `[PRODUCT:NAME]` 完整描述（含尺寸锁死） | |
| 道具种子词 | `[PROP:NAME]` 完整描述 | |
| 资产清单 | 需生成的参考帧列表（编号+类型+ref_type+描述+用途+优先级） | |
| **资产参考图提示词（Asset-B）** | **5 类模板，输出 p2_asset_prompts.md，通过 files.p2_asset_prompts 索引** | **仅文本，不生图** |

### 质量门控

- [ ] 每个角色有完整外貌+服装描述
- [ ] 产品尺寸在每个出现场景中被锁死重复
- [ ] 种子词可直接复制粘贴到提示词中使用
- [ ] 一致性预检PASS（WARN项需标注）
- [ ] **v3.0** 每个角色有 `visual_anchors`（含hex色值+不可变属性+3项必须特征）
- [ ] **v3.0** 每个角色有 `drift_warning`（漂移信号+强化提示词）
- [ ] **v3.0** 每个角色有 `identity_reinforcement_trigger`（默认3）
- [ ] **v3.0** 服装颜色有hex色值
- [ ] **v3.1** 图片模式下素材引用映射表已建立，@ImageN编号已分配
- [ ] **v4.2.5+** 每个角色 1 张四合一参考板，编号分配后不可变更
- [ ] **v3.2** 已判断模式（图片模式/纯文字模式），纯文字模式下不分配@ImageN编号
- [ ] **v3.3** 已执行家族库检索，如有匹配家族已向用户展示复用选项
- [ ] **v3.19** 每个角色有 `action_poses`（关键动作清单）
- [ ] **v3.19** 每个场景有 `shot_angles`（机位视角映射）
- [ ] **v4.2.5+** 资产提示词按 Asset-B 五类模板输出（P0场景空景 / P0动作参考 / P1角色参考板 / P2道具参考 / P2色彩板）
- [ ] **v3.19** P0 场景机位覆盖所有 shot_angles，P0 动作参考覆盖所有 action_poses
- [ ] **v4.2.5+** `_data_contract_version = "0.2"` 已写入 p2_assets.json（⚠️ WARN，旧项目豁免）

> ⚠️ **质量门控（G3）较复杂。** 需检查16个项目，全部通过才能进入Phase 3，新手容易遗漏其中一项。
> 🔧 **自动门禁检查工具待开发：** 提供质量门控检查清单（含每项检查要点+常见错误），或开发自动检查工具（根据Phase 2输出自动检查门控项）。


> ⚠️ **纯文字模式效果显著弱于图片模式。** 没有参考图锚定，3+镜头后漂移率大幅上升。建议优先获取 API key 走图片模式。
> 
> **⚡ 进入 Phase 3 前 · 二元判断（P1.4 优化）：**
> 有 GPT Image 2 API key 或打算自行生成分镜图？
> - ✅ **是（图片模式）** → 进入 Phase 3（分镜参考帧提示词生成，★背景+动作参考来自 Step 2.5 资产参考图提示词）
> - ❌ **否（纯文字模式）** → 跳过 Phase 3，直接进入 Phase 4（Phase 3 的所有@引用编号留空，Phase 4/7 仅用种子词标签，★运镜/位置信息来自镜头语言规划表）

---
