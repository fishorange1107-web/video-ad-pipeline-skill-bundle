---
name: video-ad-pipeline
description: "AI视频广告工业化全链路编排技能 v4.3.1。完整包含：Style Bible (Phase 0.5) + Duration Buffer + seedance生成时自检（Layer 2.5）+ prompt-quality-checklist ⑬跨段资产一致性 + 量化输出 + Gotchas生命周期管理 + SubAgent隔离架构 + detailed/rapid双模式。v4.3.1 hotfix：Arrow Storyboard Layout Direction 明确化。触发词：视频广告流程、广告pipeline、AI视频工业化、视频广告全链路、调酒广告、产品视频、分镜到视频、video ad pipeline。"
version: "4.3.1"
author: "awa"
license: MIT
triggers:
  - "视频广告流程"
  - "广告pipeline"
  - "AI视频工业化"
  - "视频广告全链路"
  - "调酒广告"
  - "产品视频"
  - "分镜到视频"
  - "video ad pipeline"
  - "走完整流程"
  - "全链路跑一遍"
  - "按流程来"
allowed-tools: Read, Write, Edit, Bash, Skill
hooks:
  onPhaseComplete: true
  onFailRetry: true
  onContextThreshold: true
  onAssetChange: true
  onPhaseParallel: true
  onPipelineComplete: true
---
# Video Ad Pipeline — AI视频广告工业化全链路

> 从创意概念到高质量提示词包交付的完整流水线编排技能。
> 核心原则：逐组生成 → 展示 → 用户确认/修改 → 保存 → 下一组
>
> **版本：v4.3** · 🎯 Style Bible (Phase 0.5) · 🎯 Duration Buffer 剪辑余量 · 🎯 seedance 生成时自检（Layer 2.5） · 🎯 prompt-QC ⑬跨段资产一致性 · 🎯 QC 量化输出 · 🎯 Gotchas 生命周期管理

### 项目状态文件（v4.2）

本版本使用 **`project_index.json` + 各 Phase 独立产物文件** 作为 Phase 间的数据总线。

**核心原则**：
- 每个 Phase 结束时，将本 Phase 产出的结构化数据写入独立文件（如 `p2_assets.json`）
- `project_index.json` 只保存各 Phase 状态、输出文件路径和轻量摘要
- 下一 Phase 启动时，先读 `project_index.json`，再按索引读取上一 Phase 的输出文件
- 22 列全息分镜总表由 `p3_storyboard.json` 渲染生成，不手动跨文件拼接

**索引结构**：详见 `references/project_index.template.json` 与 `references/subagent-specs.md`

**读取方式**：
- Phase N 启动 → 读取 `project_index.json`
- 若文件不存在 → 初始化项目并从 Phase 0 开始
- 若上一 Phase 已完成 → 读取其 `output_file` 指向的产物继续

**写入方式**：
- Phase N 完成 → 写入本 Phase 输出文件 → 更新 `project_index.json → phases.p{N}`
- Phase N 门禁全部通过 → 将 `phases.p{N}.status` 置为 `completed`

## TL;DR · 30秒速查

| 从哪开始 | 用户说 | 启动 |
|---------|--------|:--:|
| 零起点 | "帮我做个调酒视频" / "评估这个剧本" / "帮我想想创意" | Phase 0 |
| 有创意 | "直接出脚本" | Phase 1 |
| 有脚本 | "我已有脚本" | Phase 2 |
| 中途 | "我已有资产/种子词" | Phase 3/4 |
| 检查 | "检查画面逻辑/提示词" | Phase 5 |
| 复盘 | "复盘/跑个复盘" | Phase 6 |

**铁律**: ① Phase 0 先确认画幅+产品图+时长+视觉模式 ② ≥5组自动SubAgent并行 ③ Phase 5 双重验证必须用户判断 ④ 每个Phase结束明确确认再进入下一Phase ⑤ Phase 3 格式样本确认后再批量

## 版本特性

| 版本 | 核心特性 |
|------|---------|
| **v4.3.1** | **★ Hotfix：Arrow Storyboard 排版方向明确化。新增 layout_direction/top_to_bottom/panel_order_rule 字段。9:16 竖屏默认从上往下排，Panel 1 位于顶部。prompt_zh 禁止只写"竖排"无方向。新增 G3-13。全链路门禁 92→93。** |
| **v4.3** | ★ Duration Buffer：新增详细模式(≥5s)/快速模式(≥8s)的生成时长映射规则，新增 editorial_handle 剪辑余量(1-2s)，新增 G1-12 完整行为单元切分⛔，script-to-storyboard 集成 duration_buffer_policy |
| **v4.3** | ★ script-to-storyboard v2.5：集成 Style Bible 引用（p1_script.json → style_summary + field_14.style_bible_ref）+ Duration Buffer（narrative_duration_sec/generation_duration_sec/editorial_handle_sec）+ critical_prop_candidates（为 Patch B Object Lock 预埋候选字段） |
| **v4.2.5** | ★ Asset-A 数据契约补丁：action_poses[] (10必填+2推荐) 与 shot_angles[] (11必填+1条件) 写入 p2_assets.json 根级，_data_contract_version: "0.2"，storyboard-renderer 读取并填入 BACKGROUND VIEW / REF_PROMPT，旧项目 Fallback 不崩 |
| **v4.2.5** | ★ Asset-B 资产参考图模板：5类模板（P0-P2，含四合一参考板+7项元数据）→ p2_asset_prompts.md，通过 files.p2_asset_prompts 索引，image_map 覆盖 P0-P2 全部 @ImageN |
| **v4.2.5** | ★ Asset-C 动作提示词方法论：Phase 1 人物动作升级为过程描述（简单≤40字/复杂≤120字）→ action_poses 新增 action_complexity/body_mechanics分级/prop_contact_points/timing_note → segment-storyboard 传递 ACTION_POSES → seedance D类追加 BODY/PACE/MOTION_CAMERA → scene-logic-judge ②⑨补充动作过程完整性/身体力学合理性 |
| **v3.22** | 🎯 Phase 编号归一（消除 0.5/1.5/2.5 后缀） · 🎯 gpt-image 双模式（纯文本默认/视觉参考可选） · 🎯 schema/config 拆分（phase3-schema.json 独立） · 🎯 桥接技能数据校验（segment-storyboard + storyboard-renderer） · 🎯 ai-video-script 仅产出脚本正文（script-to-storyboard 为唯一分镜表标准） |
| **v3.21** | 🎯 Phase 2 资产拆解增加「角色×镜号 出场矩阵」+ prompt-quality-checklist 新增⑫开发注释残留检测 + scene-logic-judge ⑦色彩新增创意豁免 + config 预置酒类/萌宠品类模板 |
| **v3.20** | 🎯 Phase 3 VISUAL 描述废弃 `(X%,Y%)` 数值坐标 → 改用范围词(`画面左1/3处`)+对象参照(`酒架上层靠右`)。🚧 scene-logic-judge ①空间一致性新增⛔「空间分隔物锚定」检查项。🏗️ scene-spatial-multicharacter 输出格式新增 `spatial_barriers` 字段。Phase 1.5 镜头语言规划表改为范围词优先双轨制 |
| **v3.19** | 🔄 Phase 2 资产拆解重构：角色新增 action_poses（关键动作清单）+ 场景新增 shot_angles（机位视角映射）+ Phase 2.5 从预览图生成改为资产参考图提示词生产（4层优先级：场景机位→动作参考→角色→道具+色彩）+ Phase 3 info strip 新增 BACKGROUND VIEW + REF_PROMPT 行 + 质量门控新增背景一致性/动作参考检查 |
| **v3.18** | 🔄 Phase 3 重构：单镜动作节拍拆解→Panel数自适应（按动作复杂度分配，一张图不拆组）+ 🔵主体动作箭头画在VISUAL区图面 + 🟢运镜箭头分离至info strip文字区 + 删除旧"段内镜数→分组"矩阵 |
| **v3.17** | ★ Phase 1.5新增镜头语言规划器（19种构图+11种运镜+6种景深+位置坐标X%,Y%）+ ★ Phase 2.5新增预览图生成器（实际画面风格构图预览）+ camera-presets.md重构为三库（构图+运镜+景深） |
| **v3.16** | 🧹 Phase 5.2 新增4项检查（Camera语义冲撞/肢体约束时间窗/正负面重叠/旧工具语法残留）+ Phase 4 Gotchas 审计翻译+语法清理+相机语义自洽 + seedance-director v5.4 |
| **v3.15** | 🔄 Phase 3 嵌入 scene-logic-judge 预检 + antislop 清洗升为 5.1 必检项 + scene-asset-judge 自动输出触发点映射表 + seedance-director v5.3 模板升级 |
| **v3.14** | 🎯 A1-A4增强 + B2 scene-lighting-engine(3模块) + B1-B4 |
| **v3.12** | 🔄 Phase 6 复盘闭环：集成 pipeline-retrospective（L1 统计 → L2 归因 → L3 预测 → 批量应用）、项目级/跨项目级双模式复盘 |
| **v3.11** | 🧩 Phase 3 自动分组：画幅→Panel形状→数量上限→段内镜数自适应分组、Schema放开 panel_count 限制 |
| **v3.9** | 📋 Phase 0 前置确认清单（画幅/产品图/时长）、🎯 Phase 4 场景→模板匹配规则、⚠️ 跨功能区摇镜 Gotcha、🖊️ Phase 3 箭头规范固化 |
| **v3.7** | 🎵 集成故事节奏控制（script-evaluator v2.0 模式D/E）、📊 Phase 0.3 节拍诊断、⏱️ Phase 1.5 分镜节拍标记、🎭 12种风格预置对接 |
| **v3.6** | 📝 集成 script-evaluator（剧本大纲生成 + 631评分 + 改稿建议）、🎬 Phase 0扩展为"选题+剧本评估"双入口、📊 10维100分评分体系对接视频生成 |
| **v3.5** | 📹 续写/延长技术（突破15秒限制）、🗂️ Graveyard 失败案例归档、🎬 视频编辑/元素替换、📷 运镜术语库、🎨 风格/质量修饰词库、📚 12大场景模板索引、🧩 角色一致性专项模板、📋 6步标准化创作工作流、🔄 提示词迭代优化闭环、📊 跨技能术语同步机制 |
| **v3.4** | 🧩 模块化拆分(~400行)、🤖 SubAgent并行架构、🪝 Hooks自动化系统、📊 6维评分卡、📚 内置资源库(运镜/光影/音效)、📝 Phase 0选题策略、🔄 相似度去重、✂️ 闪黑+节拍绑定 |
| v3.2 | 🔧 @语法隔离、🖼️ 单帧参考图、📋 纯文字模式、🔄 合并冲突检测、👁️ 用户反馈驱动重试 |
| v3.1 | 🔗 @引用强制规则、🎬 7元素公式、🎥 SSCP单镜头协议、🔍 CSLV跨镜验证 |
| v3.0 | 🎯 漂移预警、🔄 帧间一致性传递、🛡️ 自动质量闭环、📋 回溯修改协议 |

---

## Setup

首次使用或切换项目时，读取 `config.json` 获取运行时配置。
若 config.json 缺失或 brand 为空，分步引导用户填写：

1. 品牌名称 / 产品信息
2. 目标平台（抖音/B站/小红书）
3. 视频时长偏好（默认30s）
4. 风格偏好（KPOP/暗调/极简/Ghibli）

填写后自动保存到 config.json，下次直接复用。

### ⚡ Phase 0 前置确认（v3.9 新增）

> <!-- 调酒实验室 2026-05 --> 画幅和产品图未前置确认 → 全链路返工 12 文件 + 产品描述全部重写。
> **进入 Phase 0 前必须确认以下 3 项。未确认不开始生成。**

| # | 确认项 | 为什么 | 默认值 |
|---|--------|--------|--------|
| 1 | **画幅** (9:16/16:9) | 决定分镜 Panel 排列方向、Canvas 尺寸、资产生图参数。错=全链路 12 文件返工 | 询问用户 |
| 2 | **产品参考图** | 无图→用通用产品描述→后期锁定具体产品后所有提示词需翻修（产品描述/hex色值/瓶位/取瓶留空） | 必须在 Phase 1 前拿到 |
| 3 | **每段时长约束** | Seedance 2.0 硬限制 4-15s/段。不前置检查=Phase 4 才发现 Seg 不满足最低时长 | ≥4s ≤15s |
| 4 | **视觉参考模式** (纯文本/视觉参考) | 纯文本模式（默认）：gpt-image 仅作提示词格式参考，不实际生图。视觉参考模式：Phase 3 使用 gpt-image 生成实际参考帧图片，需 OPENAI_API_KEY | 纯文本模式（text_only） |
| 5 | **视觉风格参考** (电影/游戏/美学关键词) | 用于 Phase 0.5 Style Bible 生成。可以输入电影名、游戏名、艺术风格关键词或简短的视觉描述。Phase 0 只需确认"有方向"，Phase 0.5 再详细展开 | 询问用户 |

### ⚡ 开发模式（v4.1 新增）

> 两种模式控制全链路深度。Phase 0 启动时从 `config.json → mode` 读取，用户可随时切换。

| 维度 | 细致开发（detailed） | 快速开发（rapid） |
|------|:--:|:--:|
| **每段时长下限** | ≥5s（带 Duration Buffer，narrative ≥4s 时扩展至 5-6s） | ≥8s（不变） |
| **30s 视频段数** | 3-7 段 | 2-3 段 |
| **Phase 0 竞品调研** | 完整 Top3+ 内容空缺分析 | 1-2 竞品速览 |
| **Step 2.5 资产参考图（Phase 2 内）** | 4 层全出（场景机位→动作→角色→道具） | 仅 P0（场景机位空景 + 动作参考） |
| **Phase 3 分镜参考帧** | 每镜 3-6 Panel（由 field_14.panel_count 决定，panel_complexity 驱动） | 每镜 1-2 Panel，仅关键动作（rapid 轻量模式，非完整 v2 规则） |
| **Phase 5 质量验证** | 5.1 9 维 + 5.2 13 项完整双重验证（含跨段资产一致性） | 仅 ⛔ 阻断项，⚠️ 建议项跳过 |
| **Phase 6 复盘** | 完整三阶复盘（L1+L2+L3） | 仅 L1 统计摘要 |
| **适用场景** | 正式交付 / 品牌物料 / 高要求项目 | 快速验证创意 / 内部试看 / 时间紧迫 |

模式通过 config.json 的 `mode` 字段和 `modes.{mode}.segment_seconds_min` 等参数控制。各 Phase 门禁中的段长阈值从配置读取，非硬编码。

### 🔗 依赖版本检查（Phase 0 启动时）

> 进入 Phase 0 时快速检查 12 个子技能是否存在 + 版本是否兼容。不兼容时警告但不阻断。

| 子技能 | 最低版本 | 检查方式 |
|--------|:--:|------|
| ad-brainstorm-ing | — | 检查目录存在；模糊创意入口必须可用 |
| script-evaluator | v2.0 | 读 config.json → version |
| ai-video-script | v2.0 | 读 config.json → version |
| script-to-storyboard | v2.1 | 读 config.json → version |
| scene-asset-judge | v3.1 | 读 config.json → version |
| seedance-director | v5.5 | 读 config.json → version |
| scene-logic-judge | v1.1 | 读 config.json → version |
| prompt-quality-checklist | v1.3 | 读 config.json → version |
| pipeline-retrospective | v1.1 | 读 config.json → version |
| scene-director-thinking | 已废弃（v4.0） | 判断逻辑已吸收为 Phase 2 门禁 G2 |
| scene-lighting-engine | 已废弃（v4.0） | 判断逻辑已吸收为 Phase 2 门禁 G2 |
| scene-spatial-multicharacter | 已废弃（v4.0） | 判断逻辑已吸收为 Phase 2 门禁 G2 |
| scene-micro-expression | 已废弃（v4.0） | 判断逻辑已吸收为 Phase 2 门禁 G2 |
| scene-style-judge | v1.0 | 读 config.json → version（v4.3 新增） |
| segment-storyboard | v1.0 | 警告但不阻断（新技能） |
| 其余子技能 | — | 仅检查目录存在 |

> ⚠️ 版本不兼容时提示用户但**不阻断**流程。缺失技能时降级（如 pipeline-retrospective 缺失→Phase 6 用内联简化复盘）。

---

## 能力边界

| ✅ 本skill做 | ❌ 本skill不做 |
|-------------|---------------|
| 编排7个Phase的全链路流程（含 Phase 0.5 Style Bible + Phase 6 复盘） | 视频后期合成（需剪映/DaVinci/ffmpeg） |
| 调用子skill生成剧本/分镜/提示词 | 实际调用API生成图片/视频 |
| 剧本大纲生成 + 631评分 + 改稿建议 (script-evaluator) | 保证Seedance一次生成完美 |
| 画面逻辑判断 + 格式预检双重质量验证 | 适配非Seedance平台的提示词格式 |
| 断点续传+Hooks自动状态管理 | — |
| SubAgent并行批量生成 | — |
| 跨项目复盘分析 + 批量改进应用 (pipeline-retrospective) | — |

---

## 🔀 SubAgent 隔离架构（v4.2 新增）

本技能采用 SubAgent 隔离架构，每个 Phase 在独立 SubAgent 中执行，避免上下文累积导致 token 溢出。

### 执行模式

| Phase | 执行方式 | 说明 |
|-------|---------|------|
| Phase 0-5, Phase 0.5 | SubAgent spawn | 每个 Phase 在独立会话中运行，完成后上下文释放 |
| Phase 6 | 主会话 | 需要跨项目访问文件，保留在主会话 |

### 数据传输（文件隔离）

Phase 间通过**独立文件**传输数据（不再使用单一 state.json）：

```
{project_root}/
├── project_index.json         # 轻量索引（各 Phase 完成状态 + 文件路径）
├── p0_strategy.json          # Phase 0 输出（选题/品类/画幅/时长）
├── p0_style_bible.json       # Phase 0.5 输出（Style Bible：风格基准契约，v4.3 新增）
├── p1_script.md              # Phase 1 输出（剧本，人类可读）
├── p2_assets.json            # Phase 2 输出（角色/场景/种子词/资产清单/action_poses/shot_angles/7层Asset Prompt Layers/Object Lock Blocks，_data_contract_version: "0.3"）
├── p2_asset_prompts.md        # Phase 2 可选产出（5类资产参考图提示词，Asset-B，通过 files.p2_asset_prompts 索引）
├── p3_storyboard.json        # Phase 3 输出（分镜数据，机器读，不含格式，兼容汇总，v4.3 含 spatial_references_file + arrow_storyboards_file 映射）
├── p3_storyboard_full.md     # Phase 3 输出（22列全息分镜总表，人类审阅）
├── p3_shot_spatial_references.json  # Phase 3 Route A 输出（单镜空间参考，v4.3 新增）
├── p3_arrow_storyboards.json       # Phase 3 Route B 输出（多 panel 箭头故事板，v4.3 新增）
├── p4_prompts.json           # Phase 4 输出（视频提示词包）
├── p5_quality_report.md      # Phase 5 输出（质量检查报告，人类可读）
└── p6_retrospective.md      # Phase 6 输出（复盘报告）
```

### SubAgent 调用规范

每个 Phase 启动时，主会话按以下流程调度：

```
1. 主会话：读取 project_index.json，确认上一 Phase 已完成
2. 主会话：spawn SubAgent，task = "执行 video-ad-pipeline Phase X，项目路径：{project_root}"
3. SubAgent：read {project_root}/project_index.json → 获取上一 Phase 输出文件路径
4. SubAgent：read 上一 Phase 输出文件 → 获取输入数据
5. SubAgent：执行 Phase X 逻辑（调用子技能）
6. SubAgent：write 本 Phase 输出文件 → 写入 {project_root}/
7. SubAgent：update project_index.json → 标记本 Phase 完成
8. SubAgent：返回摘要给主会话（仅 1-2 句，不含完整输出）
9. 主会话：收到摘要，上下文不含 Phase X 的完整输出
```

### 上下文瘦身规则

每个 Phase 完成后，主会话上下文**只保留**：
- Phase 编号 + 完成状态（如 "✅ Phase 3 完成"）
- 输出文件路径（如 "输出：p3_storyboard_full.md"）
- 关键指标摘要（如 "共 15 镜，30s，情绪曲线 [3,5,7,8,6,4]"）

完整数据在文件中，后续 Phase 通过 `read` 工具获取，不依赖上下文传递。

### Phase 3 分镜表特殊处理

Phase 3 生成的 22 列全息分镜总表是**上下文最大元凶**（15镜 × 22列 ≈ 3000-5000 tokens）。

处理方式：
1. Phase 3 SubAgent 将完整分镜表写入 `p3_storyboard.json`（机器读）+ `p3_storyboard_full.md`（人类审阅）
2. Phase 3 SubAgent 返回摘要："✅ Phase 3 完成，共 N 镜，M 秒，情绪曲线 [...]"
3. 主会话展示**分页样本**（前3镜 + 后2镜），完整数据在 `p3_storyboard_full.md`
4. 用户确认后，主会话 spawn Phase 4 SubAgent
5. Phase 4 SubAgent 通过 `read p3_storyboard.json` 获取分镜数据，不依赖上下文

---

## 全链路总览

> **v4.2 合并说明**：原 Phase 0.5（创意孵化）合并入 Phase 0。v4.3 新增独立的 Phase 0.5（Style Bible）作为风格基准生成阶段。
> 原 Phase 1.5（镜头语言规划）合并入 Phase 1；原 Phase 2.5（资产参考图提示词）合并入 Phase 2。

```
[项目根目录]/project_index.json  ← 主会话读此文件判断各 Phase 状态
│
├─ Phase 0: 创意孵化 + 选题+剧本评估（创意孵化✅ + 关键词分析✅ + 竞品调研✅ + ★节拍诊断✅）
│   ├→ [ad-brainstorm-ing] — 用户想法模糊时先做创意孵化，输出框架
│   ├→ [script-evaluator] — 概念→大纲生成 / 剧本→631评分+改稿 / ★模式E节拍诊断
│   └→ 输出：p0_strategy.json ← SubAgent 写入，更新 project_index.json
│
├─ Phase 0.5: Style Bible 生成【v4.3 新增】
│   ├→ 内联生成（不依赖外部子技能）
│   ├→ 输入：p0_strategy.json + 用户风格参考（电影/游戏/美学关键词）
│   ├→ 输出：p0_style_bible.json ← 包含 main_style/render_medium/shape_language/lighting_rules/color_palette/camera_rules/texture_rules/forbidden_styles/style_lock_block
│   ├→ G0.5 门禁：8 项检查（G0.5-1 ~ G0.5-8，7⛔+1⚠️）
│   └→ 强制供 Phase 1-5 引用，旧项目 fallback 到 config.style
│
├─ Phase 1: 脚本生成 + 分镜表 + ★镜头语言规划 + ★Style Bible 引用 + ★Duration Buffer【v4.3：集成 Style Bible + Duration Buffer】
│   ├→ Step 1.0: 读取 p0_style_bible.json，写入 style_summary 到 p1_script.json 全局字段
│   ├→ Step 1.1: [ai-video-script] — 生成脚本正文（不含机器用分镜表）
│   ├→ Step 1.2: [script-to-storyboard v2.5] — 唯一标准 13 字段分镜表产出者；新增 style_bible_ref + duration_buffer_policy + critical_prop_candidates
│   ├→ Step 1.3: ★镜头语言规划（内置）— 构图(19种) + 运镜(11种) + 景深(6种) + 位置(范围词)
│   ├→ Step 1.4: ★Duration Buffer 应用 — narrative_duration → generation_duration 映射 + editorial_handle 计算
│   └→ 输出：p1_script.md + p1_script.json ← SubAgent 写入，更新 project_index.json
│
├─ Phase 2: 资产拆解 + ★7层 Asset Prompt Layers + ★Object Lock Blocks（v4.3 升级：数据契约 v0.3）
│   ├→ [scene-asset-judge v4.0] — 9 步流水线：剧本解析→角色设定→场景设定→资产清单→种子词→action_poses→shot_angles→一致性预检→资产参考图提示词
│   ├→ ★ Step 10: Asset Prompt Layers — 7 层标准化基准流程（STYLE_REFERENCE → EMPTY_SCENE_PLATE → CHARACTER_SHEET → PRODUCT_PROP_SHEET → ACTION_POSE_REFERENCE → SHOT_SPATIAL_REFERENCE_STUB → ARROW_STORYBOARD_REFERENCE_STUB）
│   ├→ ★ Step 11: Object Lock Blocks — 硬质道具防变形锁定（products 全覆盖 + 高风险 props）
│   ├→ ★场景空镜空人规则：empty_scene_plates 禁止人物/动物/手/脸/临时动作道具
│   ├→ ★来源：p0_style_bible.json + p1_script.json（含 style_bible_ref + critical_prop_candidates）
│   ├→ G2 门禁新增 9 项（G2-16 ~ G2-24）：数据契约 v0.3 + layers 完整性 + 空镜合规 + object lock + stub 边界
│   └→ 输出：p2_assets.json（_data_contract_version: "0.3"）+ 资产参考图 ← SubAgent 写入，更新 project_index.json
│
├─ Phase 3: 分镜参考帧提示词（v4.3 升级：双子路由 → Shot Spatial Reference + Arrow Storyboard）
│   ├→ [storyboard-renderer v2.0] — 三条路由：
│   │   ├→ Route A: Shot Spatial Reference Generator → p3_shot_spatial_references.json
│   │   ├→ Route B: Arrow Storyboard Generator → p3_arrow_storyboards.json
│   │   └→ Legacy Fallback: 旧版 p3_storyboard.json + p3_storyboard_full.md
│   ├→ ★ 继承 Patch B 的 object_lock_blocks[]：写入 asset_locks + deformation_guards + panel object_state
│   ├→ ★ no_text_caption_policy：禁止底部文字进入图像提示词
│   ├→ ★ panel_count 上限 5（v4.3 新项目），6→5 降级自动合并
│   ├→ ★ 输入：p2_assets.json v0.3（含 shot_spatial_reference_stubs + arrow_storyboard_reference_stubs + object_lock_blocks）
│   ├→ [gpt-image] — 纯文本模式/视觉参考模式不变
│   ├→ G3 门禁新增 10 项（G3-4 ~ G3-13，其中 G3-13 为 v4.3.1 hotfix 新增）：空间参考完整性 + 箭头故事板合规 + Object Lock 继承 + Layout Direction + v0.2 fallback
│   └→ 输出：p3_shot_spatial_references.json + p3_arrow_storyboards.json + p3_storyboard.json（兼容汇总） + p3_storyboard_full.md ← SubAgent 写入
│
├─ Phase 4: 视频提示词（v4.3 升级：5 大增模块块注入 → Style Bible + Spatial Reference + Object Lock + Duration Buffer + Negative Protection）
│   ├→ [segment-storyboard v2.0] — 桥接层：读取 p0_style_bible + p3_shot_spatial_references + p3_arrow_storyboards，新增 style_injection/spatial_reference/object_locks_applied/duration_policy/arrow_storyboard_ref 传递
│   ├→ [seedance-director v6.0] — 6 类场景路由 → 自包含模板 → 5 大注入块 → 双语提示词
│   │   ├→ ★ STYLE_LOCK_BLOCK：从 p0_style_bible.json 注入 STYLE 段
│   │   ├→ ★ SPATIAL_REFERENCE_BLOCK：从 p3_shot_spatial_references.json 注入 ENVIRONMENT 段
│   │   ├→ ★ OBJECT_LOCK_BLOCK：从 object_lock_blocks[] 注入末尾，防变形
│   │   ├→ ★ DURATION_BUFFER_BLOCK：generation_duration_sec 替代旧段长
│   │   └→ ★ NEGATIVE_PROTECTION_BLOCK：forbidden_styles + object_lock negative + 基础防变形
│   ├→ ★ genaration_duration_sec 应用：detailed≥5s/rapid≥8s/max≤15s
│   ├→ ★ prompt_injection_audit：五项注入状态审计
│   ├→ G4 门禁新增 8 项（G4-11 ~ G4-18）：style_lock/spatial_reference/object_lock/duration/negative_protection 审计全 PASS
│   └→ 输出：p4_prompts.json（扩展含 style_injection/spatial_reference_applied/object_locks_applied/duration_policy/prompt_injection_audit/source_refs）← SubAgent 写入
│   └→ 多角色/微表情逻辑 → 已吸收为 G2 门禁
│   输出：p4_prompts.json ← SubAgent 写入
│
├─ Phase 5: 质量验证（v4.3 升级：三层验证体系 — 5.1 画面逻辑 + 5.2 格式预检 + 5.3 风格遵循）
│   ├→ 5.1: [scene-logic-judge] — 9 维逻辑核查(130 分制) → 用户判断放行
│   ├→ 5.2: [prompt-quality-checklist v1.5] — 13 项基础核查 + ★扩展项⑭ ASSET_DEFORMATION_GUARD + ⑮ EMPTY_SCENE_PLATE_COMPLIANCE；基础项和扩展项分开计分
│   ├→ 5.3: [scene-style-judge v1.0] — 8 项 STYLE_ADHERENCE 检查（STYLE-1~8），≥90 PASS / 75-89 WARN / <75 BLOCK
│   ├→ ★ 整合检查：SPATIAL_REFERENCE_COMPLETENESS / ARROW_STORYBOARD_COMPLIANCE / DURATION_BUFFER_COMPLIANCE / PROMPT_INJECTION_AUDIT_COMPLIANCE
│   └→ 输出：p5_quality_report.md（扩展结构：含三层验证 + 整合检查 + 9 项 G5 门禁结果 + recommended fixes）← SubAgent 写入
│
└─ Phase 6: 复盘优化（L1 统计✅ → L2 归因✅ → L3 预测✅ → 批量应用✅）
    └→ [pipeline-retrospective] — 单项目快速复盘 / 跨项目深度复盘（主会话执行）
    输出：p6_retrospective.md

[结束，全链路闭环完成]
```

> 📌 **文件流向说明**：各 Phase 在 SubAgent 中执行，输出写入独立文件；主会话只读取 `project_index.json` 判断状态，不累积完整输出到上下文。

---

## Phase 出口门禁（v4.0 新增）

> 每个 Phase 完成后必须执行以下门禁自检。所有阻断项（⛔）必须通过才能进入下一 Phase。

### Phase 0 出口门禁（G0）

Phase 0 完成后，执行以下门禁自检。所有阻断项必须通过才能进入 Phase 0.5。

| # | 检查项 | 判定来源 | 级别 |
|---|--------|------|:--:|
| G0-1 | 模式识别成功（A/B/C/D/E 之一命中） | 5 模式判断表 | ⛔ 阻断 |
| G0-2 | 7 个核心维度均已评分 | 评分维度表 | ⛔ 阻断 |
| G0-3 | 评分 ≥ 75（含快速修复模式启动） | 双阈值桥接 | ⚠️ 降级询问 |
| G0-4 | 画幅已确认（9:16/16:9） | 前置确认 | ⛔ 阻断 |
| G0-5 | 产品参考图已提供 | 前置确认 | ⛔ 阻断 |
| G0-6 | 每段时长满足 `modes.{mode}.segment_seconds_min`（detailed: ≥5s, rapid: ≥8s，Duration Buffer 启用） | 前置确认 + 模式配置 | ⛔ 阻断 |
| G0-7 | 视觉风格参考已确认（至少给出关键词或参考作品） | 前置确认 | ⚠️ 降级询问 |

门禁全部通过后 → 写入 `p0_strategy.json` → 更新 `project_index.json` → 进入 Phase 0.5。

### Phase 0.5 出口门禁（G0.5 — v4.3 新增）

Phase 0.5 完成后，执行以下门禁自检。所有阻断项必须通过才能进入 Phase 1。

| # | 检查项 | 判定来源 | 级别 |
|---|--------|---------|:--:|
| G0.5-1 | `main_style` 非空（至少含风格描述） | p0_style_bible.json | ⛔ 阻断 |
| G0.5-2 | `render_medium` 非空（渲染介质明确） | 同上 | ⛔ 阻断 |
| G0.5-3 | `shape_language` 非空（造型语言明确） | 同上 | ⛔ 阻断 |
| G0.5-4 | `lighting_rules.light_direction` 非空 | 同上 | ⛔ 阻断 |
| G0.5-5 | `color_palette.dominant_hex` 至少 3 个 | 同上 | ⛔ 阻断 |
| G0.5-6 | `forbidden_styles` 至少 5 条 | 同上 | ⛔ 阻断 |
| G0.5-7 | `style_lock_block` 必须包含正向风格 + 禁止风格 | 同上 | ⛔ 阻断 |
| G0.5-8 | `style_consistency_score_required >= 80` | 同上 | ⚠️ 建议 |

门禁全部通过后 → 写入 `p0_style_bible.json` → 更新 `project_index.json → phases.p0_5` → 进入 Phase 1。

### Phase 1 出口门禁（G1）

| # | 检查项 | 判定来源 | 级别 |
|---|--------|------|:--:|
| G1-1 | 分镜表 13 字段全部填写 | script-to-storyboard 核查 | ⛔ 阻断 |
| G1-2 | 时间码格式 `[MM:SS-MM:SS]` 正确 | 同上 | ⛔ 阻断 |
| G1-3 | 每个角色 4 维锚定完整 | 同上 | ⛔ 阻断 |
| G1-4 | 每镜情绪值已填写 | emotion_curve | ⛔ 阻断 |
| G1-5 | 克制场景已标生命反应字段 | 克制场景规则 | ⛔ 阻断 |
| G1-6 | 高潮定位满足黄金分割（60s+ 项目） | 斐波那契三位置 | ⚠️ |
| G1-7 | **★ Style Bible 引用完整性（v4.3 升级）**：p0_style_bible.json 存在、p1_script.json 已写入 style_bible_ref、每个 shot 可追溯到 style_lock_block、main_style/render_medium/forbidden_styles 可被 Phase 2 读取 | p1_script.json → style_bible_ref + style_summary | ⛔ 阻断 |
| G1-8 | 每镜时长满足 `modes.{mode}.segment_seconds_min`（detailed: ≥5s 含 Duration Buffer, rapid: ≥8s） | Seedance 硬约束 + 模式配置 + Duration Buffer | ⛔ 阻断 |
| G1-9 | 运镜可行性：无跨功能区摇镜（吧台→酒架/工作台→仪器台等） | 运镜可行性校验 | ⛔ 阻断 |
| G1-10 | 运镜可行性：一镜到底+推拉无语义冲突 | 运镜可行性校验 | ⚠️ |
| G1-11 | 运镜可行性：POV镜头不走C类（POV强制E类） | 运镜可行性校验 | ⛔ 阻断 |
| G1-12 | **★ 完整行为单元切分（v4.3 新增）**：不允许把一个连续行为拆成多个 1-3s 微镜头；不允许为了凑镜头数量而切碎动作；优先按完整行为单元切分（如"拿起摇壶并合上"是一个行为单元）；每个行为单元必须有起势→过程→收势；detailed 模式 generation_duration 不低于 5s；rapid 模式不低于 8s；所有模式不得超过 15s | script-to-storyboard 行为单元分析 | ⛔ 阻断 |

> **Phase 1 分镜表扩展字段（v4.0 新增）**：
> - **镜头角度**（可选）：`camera_angle`，7 枚举值（eye-level / low-angle / high-angle / dutch-angle / top-down / worm-view / over-shoulder）。Phase 2 视觉设计阶段可覆写
> - **角色动作**（可选）：`character_action`，自由文本。Phase 2 视觉设计阶段可覆写
> - **运动箭头**（可选）：`motion_arrow`，自由文本。标注镜头内角色/物体的运动方向。Phase 2 可覆写

门禁全部通过后：
1. 将分镜表数据写入 `p1_script.md`（剧本文档）+ `p1_script.json`（机器读）
2. 渲染 22 列全息分镜总表前 10 列 → 输出为 `{project_slug}_22列全息分镜总表.md`
3. 更新 `project_index.json`，标记 p1 完成
4. 展示表格给用户确认，确认后进入 Phase 2
> 渲染格式见 `templates/storyboard-prompt-schema.json` 与 `references/subagent-specs.md`。

### Phase 2 出口门禁（G2）

Phase 2 整合了原 P1.5（资产拆解）+ P2（视觉设计）+ P2.5（种子词）。以下门禁项的吸收了原 4 个 director-suite 子技能的全部判断逻辑，这 4 个技能不再作为独立技能调用。v4.3 新增 v0.3 数据契约相关门禁（G2-16 ~ G2-24）。

| # | 检查项 | 吸收来源 | 级别 |
|---|--------|------|:--:|
| G2-1 | 角色 hex 色值全部锚定 | scene-asset-judge 一致性预检 | ⛔ 阻断 |
| G2-2 | drift_threshold_shot 已设定 | scene-asset-judge | ⛔ 阻断 |
| G2-3 | identity_reinforcement_trigger 已设定 | scene-asset-judge | ⛔ 阻断 |
| G2-4 | 每镜情绪值 ≥ 7 时已标注蒙太奇技法 | ~~scene-director-thinking~~ | ⚠️ |
| G2-5 | 核心行动检查清单 4 项全通过 | ~~scene-director-thinking~~ | ⚠️ |
| G2-6 | 景别-场面调度对应（全景 Z 轴三层/近景前模中清/特写只留前景） | ~~scene-director-thinking~~ | ⛔ 阻断 |
| G2-7 | 室内场景光源有实体来源（无实体 → ⛔） | ~~scene-lighting-engine~~ | ⛔ 阻断 |
| G2-8 | 情绪-色彩 HEX 方案匹配（1-3/4-6/7-8/9-10） | ~~scene-lighting-engine~~ | ⚠️ |
| G2-9 | 角色 ≥ 2 时时间段分离检查 3 项 | ~~scene-spatial-multicharacter~~ | ⛔ 阻断 |
| G2-10 | 先造空镜检查 4 项（颜色选框/大小/重叠/近大远小） | ~~scene-spatial-multicharacter~~ | ⚠️ |
| G2-11 | 活人感检查 ≥ 2 项有意识反应 | ~~scene-micro-expression~~ | ⛔ 阻断 |
| G2-12 | 克制场景+情绪≥5 → 10 项强制检测 | ~~scene-micro-expression~~ | ⛔ 阻断 |
| G2-13 | 情绪跳跃 ≥ 4 → 过渡链 ≥ 3 步 | ~~scene-micro-expression~~ | ⚠️ |
| G2-14 | 结果词黑名单扫描通过 | ~~scene-micro-expression~~ | ⛔ 阻断 |
| G2-15 | `_data_contract_version` 字段存在且版本号可解析；v4.3 新项目必须为 `"0.3"`；旧项目兼容 `"0.2"` 进入 legacy fallback | p2_assets.json 顶层字段 | ⛔ 新项目 / ⚠️ 旧项目 |
| G2-16 | **（已合并至 G2-15）** `_data_contract_version` 版本号合法性 — 新项目 `"0.3"` 通过，旧项目 `"0.2"` fallback | — | 已合并 |
| G2-17 | **`asset_prompt_layers` 完整（v4.3 新增）**：存在且 7 层顺序完整 | p2_assets.json → asset_prompt_layers | ⛔ 阻断 |
| G2-18 | **`empty_scene_plates[]` 空镜无人物（v4.3 新增）**：不含人物、动物、手、脸、动作、临时道具 | empty_scene_plates[].forbidden_elements | ⛔ 阻断 |
| G2-19 | **所有 products[] 有 object lock（v4.3 新增）**：每个产品都有对应的 object_lock_blocks[] | object_lock_blocks[] 对照 products[] | ⛔ 阻断 |
| G2-20 | **高风险硬质 props[] 有 object lock（v4.3 新增）**：金属/玻璃/硬塑料/陶瓷/带标签容器 | object_lock_blocks[] 对照 props[] | ⛔ 阻断 |
| G2-21 | **`object_lock_blocks[].shots_used` 非空（v4.3 新增）**：且能追溯到 shot_plan/action_poses | object_lock_blocks[].shots_used | ⛔ 阻断 |
| G2-22 | **`object_lock_blocks[].negative_prompt` 合规（v4.3 新增）**：包含基础防变形词 | object_lock_blocks[].negative_prompt | ⛔ 阻断 |
| G2-23 | **`action_pose_reference_prompts[]` 继承 prop_contact_points（v4.3 新增）** | action_pose_reference_prompts[].prop_contact_points | ⚠️ |
| G2-24 | **Layer 6/7 仅为 stub（v4.3 新增）**：shot_spatial_reference_stubs/arrow_storyboard_reference_stubs 不生成 Phase 3 最终产物 | 字段检查 | ⛔ 阻断 |

门禁全部通过后：
1. 将资产拆解 + Asset Prompt Layers + Object Lock Blocks 等完整数据写入 `p2_assets.json`（_data_contract_version: "0.3"）
2. 渲染 22 列全息分镜总表（全表锁定） → 覆盖写入 `{project_slug}_22列全息分镜总表.md`
3. 更新 `project_index.json`，标记 p2 完成
4. 展示全表给用户确认，确认后进入 Phase 3
> 全表锁定后，后续 Phase 3/4/5 所有提示词派生必须严格以本表为准，详见第五节"Phase 3/4 派生规则"。

> Phase 2 可覆写 `camera_angle`、`character_action` 和 `motion_arrow`（如 Phase 1 未填写或需要调整）。覆写后写入 `p2_assets.json` 对应 shot 的字段。

### Phase 3 出口门禁（G3）

> **进入 Phase 3 前置条件**：必须已读取 `p2_assets.json` 与 `{project_slug}_22列全息分镜总表.md`，所有字段取值以 Phase 2 锁定表为准。

| # | 检查项 | 级别 |
|---|--------|:--:|
| G3-0 | 已读取全息总表，每镜提示词字段均从总表派生 | ⛔ 阻断 |
| G3-1 | 每镜有对应的参考帧文件路径 | ⛔ 阻断 |
| G3-2 | 格式样本已确认 | ⚠️ |
| G3-3 | BACKGROUND VIEW 已标注 | ⚠️ |
| **G3-4** | **★ `p3_shot_spatial_references.json` 已生成（v4.3 新增）**：新项目每个 shot 都有空间参考 | ⛔ 阻断 |
| **G3-5** | **★ 空间参考字段完整性（v4.3 新增）**：每个 spatial reference 包含 foreground / midground / background / character_positions / prop_positions / barriers_or_occluders | ⛔ 阻断 |
| **G3-6** | **★ Object Lock 继承检查（v4.3 新增）**：每个空间参考已继承匹配到的 object_lock_blocks[]，并写入 asset_locks[] 和 deformation_guards[] | ⛔ 阻断 |
| **G3-7** | **★ `p3_arrow_storyboards.json` 已生成（v4.3 新增）**：新项目每个 shot 都有 arrow storyboard | ⛔ 阻断 |
| **G3-8** | **★ panel_count 3-5 合规（v4.3 新增）**：每个 arrow storyboard 的 panel_count 必须为 3-5 | ⛔ 阻断 |
| **G3-9** | **★ no_text_caption_policy（v4.3 新增）**：prompt 中禁止 bottom captions / subtitles / labels / panel numbers | ⛔ 阻断 |
| **G3-10** | **★ arrow_policy（v4.3 新增）**：keep_arrows = true，箭头只表示物体或身体运动轨迹 | ⛔ 阻断 |
| **G3-11** | **★ 跨 panel 一致性（v4.3 新增）**：同一故事板内 scene / character / prop geometry / object_lock_ids 跨 panel 一致 | ⛔ 阻断 |
| **G3-12** | **★ v0.2 旧项目 Fallback（v4.3 新增）**：旧项目 `_data_contract_version: "0.2"` fallback 到旧版 p3_storyboard.json 行为，不阻断 | ⚠️ |
| **G3-13** | **★ Arrow Storyboard Layout Direction 明确性（v4.3.1 新增）**：layout_direction 存在；9:16 项目 layout_direction = top_to_bottom；layout_direction_zh 为"从上往下排"；panel_order_rule 明确 Panel 1 顶部、Panel N 底部；prompt_en/zh 不得只写"竖排"或"vertical stack"而无方向 | ⛔ **新项目** / ⚠️ **旧项目** |

门禁全部通过后 → 写入 `p3_shot_spatial_references.json` + `p3_arrow_storyboards.json` + `p3_storyboard.json`（兼容汇总）+ `p3_storyboard_full.md`（人类审阅）→ 更新 `project_index.json` → 进入 Phase 4。

### Phase 4 出口门禁（G4）

> **进入 Phase 4 前置条件**：必须已读取 `p3_storyboard.json` 与 `{project_slug}_22列全息分镜总表.md`，所有字段取值以 Phase 3 确认后的分镜数据为准。

| # | 检查项 | 来源 | 级别 |
|---|--------|------|:--:|
| G4-0 | 已读取全息总表，每镜提示词字段均从总表派生 | — | ⛔ 阻断 |
| G4-1 | 1 提示 = 1 镜头 + 1 动作 + 1 运镜 | 铁律 1 | ⛔ 阻断 |
| G4-2 | 不保护项已标注 | 铁律 2 | ⛔ 阻断 |
| G4-3 | 无跨功能区摇镜 | 铁律 3 | ⛔ 阻断 |
| G4-4 | A 类 Camera 语义自洽 | 铁律 4 | ⚠️ |
| G4-5 | D 类行为动机链 3 子项已填 | 铁律 5 | ⛔ 阻断 |
| G4-6 | C 类克制场景已加生命反应 | 铁律 6 | ⛔ 阻断 |
| G4-7 | POV 镜头走 E 类（C 类无 POV） | C 类铁律 ③ | ⛔ 阻断 |
| G4-8 | 动作安全黑名单扫描通过 | 黑名单 | ⛔ 阻断 |
| G4-9 | 段长满足 Duration Buffer 约束（detailed: 5-15s, rapid: 8-15s） | Seedance 硬限制 + Duration Buffer | ⛔ 阻断 |
| G4-10 | 角色 ≥ 2 时 D 类 LIGHTING 独立标注 | 多角色规则 | ⚠️ |
| G4-11 | **★ style_lock_block 已注入（v4.3 新增）**：每个 segment 的 STYLE 段已包含 style_lock_block | p4_prompts → prompt_injection_audit.style_lock_block | ⛔ 阻断 |
| G4-12 | **★ forbidden_styles 已注入 NEGATIVE 段（v4.3 新增）**：每个 segment 的 NEGATIVE 段已包含 Style Bible forbidden_styles | p4_prompts → NEGATIVE 段 | ⛔ 阻断 |
| G4-13 | **★ Spatial Reference 已注入（v4.3 新增）**：每个 segment 已读取 shot_spatial_reference 并写入空间布局 | p4_prompts → prompt_injection_audit.spatial_reference | ⛔ 阻断 |
| G4-14 | **★ Object Locks 一致（v4.3 新增）**：每个 segment 的 object_locks_applied[] 与 asset_locks[] 一致 | p4_prompts → object_locks_applied | ⛔ 阻断 |
| G4-15 | **★ Object Lock NEGATIVE 已注入（v4.3 新增）**：每个 segment 的 NEGATIVE 段包含对应 object_lock negative_prompt | p4_prompts → NEGATIVE 段 | ⛔ 阻断 |
| G4-16 | **★ Duration Buffer 已应用（v4.3 新增）**：generation_duration_sec 作为实际生成时长；detailed≥5s / rapid≥8s / max≤15s | p4_prompts → duration_policy.generation_duration_sec | ⛔ 阻断 |
| G4-17 | **★ prompt_injection_audit 全 PASS（v4.3 新增）**：新项目五项均为 PASS；旧项目 fallback 允许 WARN | p4_prompts → prompt_injection_audit | ⛔ 新项目 / ⚠️ 旧项目 |
| G4-18 | **★ A-F 模板支持五个注入块（v4.3 新增）**：STYLE_LOCK / SPATIAL_REFERENCE / OBJECT_LOCK / DURATION_BUFFER / NEGATIVE_PROTECTION；F.Card 等静态卡片可对 SPATIAL_REFERENCE 和 DURATION_BUFFER 走显式豁免 | seedance-director 模板检查 | ⛔ 阻断 |

门禁全部通过后 → 写入 `p4_prompts.json` → 更新 `project_index.json` → 进入 Phase 5。

### Phase 5 出口门禁（G5）

| # | 检查项 | 来源 | 级别 |
|---|--------|------|:--:|
| G5-1 | scene-logic-judge ≥ 115 PASS / 80-114 WARN / <80 BLOCK | 现有三档 | ⛔（BLOCK） |
| G5-2 | prompt-quality-checklist 原 13 项基础检查全部通过（基础分单独统计） | v1.5 基础 13 项 | ⛔（⛔ 项） |
| G5-3 | **★ STYLE_ADHERENCE（v4.3 新增）**：scene-style-judge ≥90 PASS / 75-89 WARN / <75 BLOCK；新项目任一 ⛔ 失败直接 BLOCK；旧项目缺 Style Bible 降级为 WARN | p4_prompts + p0_style_bible | ⛔ 阻断 |
| G5-4 | **★ ASSET_DEFORMATION_GUARD（v4.3 新增）**：扩展项 ⑭ 通过；所有 object_lock negative 已注入对应 segment<br>旧项目缺 object_lock_blocks 降级为 WARN | object_locks_applied + negative_en/zh | ⛔ 阻断 |
| G5-5 | **★ EMPTY_SCENE_PLATE_COMPLIANCE（v4.3 新增）**：扩展项 ⑮ 通过；空镜无人物、无手、无临时动作道具<br>旧项目缺 empty_scene_plates 降级为 WARN | empty_scene_plates[] | ⛔ 阻断 |
| G5-6 | **★ SPATIAL_REFERENCE_COMPLETENESS（v4.3 新增）**：每镜空间参考完整且可追溯；<br>旧项目缺 spatial reference 降级为 WARN | p3_shot_spatial_references.json | ⛔ 阻断 |
| G5-7 | **★ ARROW_STORYBOARD_COMPLIANCE（v4.3 新增）**：每镜 3-5 panel，保留箭头，无底部文字；<br>旧项目缺 storyboard 降级为 WARN | p3_arrow_storyboards.json | ⛔ 阻断 |
| G5-8 | **★ DURATION_BUFFER_COMPLIANCE（v4.3 新增）**：实际生成时长 detailed≥5s / rapid≥8s / max≤15s；<br>旧项目降级为 WARN | p4_prompts → duration_policy | ⛔ 阻断 |
| G5-9 | **★ PROMPT_INJECTION_AUDIT_COMPLIANCE（v4.3 新增）**：新项目 audit 五项全 PASS；旧项目允许 WARN | p4_prompts → prompt_injection_audit | ⛔ 新 / ⚠️ 旧 |

门禁全部通过后 → 写入 `p5_quality_report.md` → 更新 `project_index.json` → 进入 Phase 6。

---

## Phase 决策速查表

| Phase | 核心决策 | 关键确认点 | 详细文档 |
|-------|---------|-----------|---------|
| 0 | 创意孵化 + 选题方向 + 剧本质量 + ★节拍诊断 | 创意框架确认 + 剧本评分 ≥ B级(70分) + ★情绪曲线确认 + 视觉模式选择 + 视觉风格参考方向 | [phase0-选题策略](references/phases/phase0-选题策略.md) |
| 0.5 | ★ Style Bible 生成（v4.3 新增） | main_style/render_medium/shape_language/lighting_rules/color_palette/camera_rules/texture_rules/forbidden_styles/style_lock_block 全部填写 | [phase0_5-style-bible](references/phases/phase0_5-style-bible.md) |
| 1 | 脚本生成 + ★镜头语言规划 + ★Style Bible 引用 + ★Duration Buffer | 核心场景+情绪基调确定 + ★分镜情绪值标注 + 构图/运镜/景深/位置 + style_bible_ref 写入 + duration_buffer 时长映射 | [phase1-创意脚本](references/phases/phase1-创意脚本.md) |
| 2 | 资产拆解 + ★7层 Asset Prompt Layers + ★Object Lock Blocks（v4.3 升级，24 项 G2 门禁） | 种子词+@引用+家族复用 + 7 层资产提示词(STYLE_REFERENCE→EMPTY_SCENE_PLATE→CHARACTER_SHEET→PRODUCT_PROP_SHEET→ACTION_POSE_REFERENCE→SHOT_SPATIAL_REFERENCE_STUB→ARROW_STORYBOARD_REFERENCE_STUB) + 空镜无人物 + 产品/硬质 props object lock | [phase2-资产拆解](references/phases/phase2-资产拆解.md) |
| 3 | 分镜参考帧提示词 + ★Shot Spatial Reference + ★Arrow Storyboard（v4.3 升级，双子路由） | ★**必须先读取全息总表** + 格式样本确认 + 单镜动作节拍拆解 + 多Panel提示词 + ★BACKGROUND VIEW + ★REF_PROMPT + ★object_lock 继承 + ★no_text_caption_policy + ★panel_count 3-5 | [phase3-分镜参考帧](references/phases/phase3-分镜参考帧.md) |
| 4 | 视频提示词生成 + ★5 大注入块（v4.3 升级） | ★**必须先读取全息总表** + 镜头模式(一镜到底/多切镜) + 批量/逐组 + ★逐段导出JSON + ★运镜+位置+景深注入 + ★STYLE_LOCK_BLOCK + ★SPATIAL_REFERENCE_BLOCK + ★OBJECT_LOCK_BLOCK + ★DURATION_BUFFER_BLOCK + ★NEGATIVE_PROTECTION_BLOCK + prompt_injection_audit | [phase4-视频提示词](references/phases/phase4-视频提示词.md) |
| 5 | 质量验证（v4.3 三层验证：5.1 + 5.2 + 5.3 + 4 项整合检查） | 5.1 9维画面逻辑核查(130分制) + 5.2 13项格式预检 + ⑭⑮扩展项 + 5.3 STYLE_ADHERENCE 8 项 + SPATIAL_REFERENCE/ARROW/DURATION/AUDIT 整合检查 + 用户判断放行 | [phase5-质量预检](references/phases/phase5-质量预检.md) |
| 6 | 复盘优化 | L1统计 → L2归因 → L3预测 → 用户勾选 → 批量应用到 SKILL.md / phase / config / 子技能 | [pipeline-retrospective] |

---

## SubAgent 并行模式（v3.4 新增）

Phase 4 批量生成（5组以上）时，自动分叉为独立 SubAgent：

```
主会话：Step 4.0 路由确认 + 镜头模式选择
    ↓
├─ fork-A: 组A 7元素生成 + 自动优化 + SSCP/CSLV
├─ fork-B: 组B 7元素生成 + 自动优化 + SSCP/CSLV
├─ fork-C: 组C 7元素生成 + 自动优化 + SSCP/CSLV
    ↓ 全部返回
主会话：汇总展示 → 用户统一确认
```

详见：[Hooks系统协议](references/protocols/hooks-system.md)

---

## 协议速查

| 协议 | 适用阶段 | 详细文档 |
|------|---------|---------|
| SSCP 单镜头连贯性 | Phase 4 | [sscp-cslv.md](references/protocols/sscp-cslv.md) |
| CSLV 跨镜逻辑验证 | Phase 4 | [sscp-cslv.md](references/protocols/sscp-cslv.md) |
| 回溯修改协议 | 全Phase | [retrospective-modification.md](references/protocols/retrospective-modification.md) |
| Hooks 自动化系统 | 全Phase | [hooks-system.md](references/protocols/hooks-system.md) |
| 提示词家族管理 | Phase 2/4 | [family-management.md](references/family-management.md) |
| 失败案例归档（Graveyard） | 全Phase | [graveyard/README.md](prompt_library/graveyard/README.md) |
| 项目状态管理 | 全Phase | [project-management.md](references/project-management.md) |

---

## 资源库速查

| 库 | 内容 | 文档 |
|----|------|------|
| 运镜预设 | 6场景原型×25+预设 | [camera-presets.md](references/resources/camera-presets.md) |
| 光影预设 | 5种光影方案+三层光模板 | [lighting-presets.md](references/resources/lighting-presets.md) |
| 音效预设 | 5种氛围+动作分类+时间码绑定 | [audio-presets.md](references/resources/audio-presets.md) |
| 负面词库 | antislop + 通用负面提示词 | `prompt_library/_shared/antislop-words.md` |

---

## Skill调用顺序速查

| Phase | 调用Skill | 必需 | 需API | 并行 |
|-------|----------|------|-------|------|
| 0 | ad-brainstorm-ing（模糊创意时） → script-evaluator（可选） + ★节拍诊断 | 可选 | ❌ | ❌ |
| 0.5 | ★ Style Bible 生成（内联，无需外部技能，v4.3 新增） | ✅ 新项目强制 | ❌ | ❌ |
| 1 | ai-video-script → script-to-storyboard v2.5（含 Style Bible 引用 + Duration Buffer） → ★镜头语言规划（内置） | ✅ | ❌ | ❌ |
| 2 | scene-asset-judge → ★资产参考图提示词生产（内置） | ✅ | ❌ | ❌ |
| 3 | storyboard-renderer v2.0（双子路由：Route A + Route B + Legacy Fallback） / gpt-image（仅视觉参考模式） | ✅(渲染器) / 可选(gpt-image) | ❌(纯文本) / ✅(视觉参考) | ❌ |
| 4 | segment-storyboard → seedance-director | ✅ | ❌ | ✅ SubAgent |
| 5 | scene-logic-judge → prompt-quality-checklist v1.5（含⑭⑮扩展项） → scene-style-judge | ✅ | ❌ | ❌ |
| 6 | pipeline-retrospective | 可选 | ❌ | ❌ |

**纯文本模式（默认）**：Phase 0-6 全部无需 API key。gpt-image 仅作提示词格式参考。
**视觉参考模式（可选）**：Phase 3 需要 OPENAI_API_KEY，storyboard-renderer 产出实际生图 prompt → gpt-image 执行。

---

## 阶段启动指南

| 用户说 | 启动阶段 | 需要提供 |
|--------|---------|---------|
| "我不知道拍什么" / "帮我想想创意" | Phase 0 (ad-brainstorm-ing → script-evaluator) | 模糊主题/产品/目标 |
| "帮我评估这个剧本" | Phase 0 (script-evaluator v2.0) | 完整剧本/分集内容 |
| "帮我写个故事大纲" | Phase 0 (script-evaluator v2.0) | 题材+核心冲突+主角特点 |
| "分析剧本节奏" / "节拍诊断" | Phase 0 (script-evaluator 模式E) | 完整剧本 |
| "帮我分析并改写这个剧本" | Phase 0 (script-evaluator 模式D) | 剧本 + 目标时长/风格 |
| "帮我做个调酒视频" | Phase 0 | 产品信息 |
| "我已有产品，有风格参考" | Phase 0.5 → Phase 1 | 产品+风格参考（电影/游戏/美学关键词） |
| "我已有产品，直接出脚本" | Phase 1 | 产品+目标人群+时长+风格（会 fallback 到默认风格） |
| "我已有脚本" | Phase 2 | 完整分镜脚本 + 角色/场景/道具描述（缺一无法拆解资产） |
| "我已有种子词/资产" | Phase 3或4 | 种子词+分镜脚本 |
| "帮我检查画面逻辑" / "有没有穿帮" | Phase 5 (5.1) | Phase 4 提示词输出 |
| "我已有提示词，检查一下" | Phase 5 (5.2) | 完整提示词文本 |
| "复盘" / "跑个复盘" / "流程分析" | Phase 6 | 项目状态 JSON（自动搜索） |
| "跨项目复盘" / "分析几个项目" | Phase 6 (跨项目模式) | 多个项目状态 JSON |

---

## ⚠️ Gotchas 精华 — 实战踩坑记录

> 格式：`<!-- 项目/日期 --> 错误表现 → 后果 → 修复方法`

### Phase 0
- ❌ 不要在没分析竞品前就进入Phase 1。方向错误=全链路返工。
  <!-- FELIPEGARI 2026-04 --> 直接按"调酒视频"粗粒度开始 → 生成后发现竞品全是真人出镜，差异化方向缺失。修复：必须先跑竞品Top3+内容空缺分析。
- ❌ (v4.3新增) 不要跳过 Phase 0.5 Style Bible 生成。没有风格基准 → Phase 2-4 风格描述不一致 → Phase 5 发现漂移已晚。
  <!-- 2026-05 新增 --> 同一项目不同镜头的 render_medium 从 3D CG fur 漂移到 photorealistic cat → 需要全链修改。修复：强制 G0.5 门禁，Phase 1 必须引用 style_bible_ref。
- ⚠️ (v3.6新增) 有剧本时先用 script-evaluator 评分。评分<70分(B级以下)→先改稿再进入Phase 1，避免"垃圾进垃圾出"。
  <!-- 2026-05 新增 --> 跳过剧本评分直接进Phase 1 → 生成后发现故事逻辑不自洽 → Phase 4提示词无法生成有效画面。
- ⚠️ (v3.7新增) 不要跳过节拍诊断。节奏问题在Phase 0解决远比后期解决便宜。
  <!-- 2026-05 新增 --> 跳过节拍诊断 → Phase 4生成的提示词情绪曲线混乱。
- ⚠️ (v4.1新增) rapid 模式下竞品调研只需 1-2 个速览，不要求完整 Top3+ 内容空缺分析。但前提是已有已知赛道方向（如延续之前项目风格），全新品类仍建议走 detailed 完整调研。

### Phase 1
- ❌ 不要在没确认"核心场景设定"和"情绪基调"前就生成剧本。
  <!-- 橘猫酒馆 2026-03 --> 场景设为"温暖吧台"但用户实际要"纯黑背景+聚光灯" → 全部场景重写。修复：Phase 1开场先确认场景+情绪两个核心维度。
- ⚠️ (v3.7新增) 不要忘记在分镜表中标注每镜的情绪值和节拍类型。这数据直接喂给 Phase 4 seedance-director 控制生成时的情绪基调。
  <!-- 2026-05 新增 --> 分镜表缺少情绪值标注 → Phase 4 生成提示词时每镜的运镜和光影无法与情绪匹配。
- ⚠️ (v3.17新增) 不要跳过 Phase 1 的镜头语言规划步骤。没有构图+位置信息的分镜表直接进 Phase 2，会导致预览图和参考帧缺乏统一的视觉规划。
  <!-- 2026-05 新增 --> 跳过镜头语言规划 → Step 2.5 预览图（Phase 2 内）构图混乱 → Phase 4 视频提示词缺少精确运镜和位置信息。
- ❌ ⚠️ (v4.1新增) 不要按传统影视逻辑拆短镜。Pipeline 的"镜号"直接映射为 Seedance 生成段，每段必须 ≥4s。传统影视分镜可以 1-3s 一镜，但 Pipeline 语境下必须把短镜按叙事段落合并，确保每个镜号 ≥4s。
  <!-- 猫的晚安特调 2026-05 --> Phase 1 按传统影视逻辑生成 12 个短镜（每镜 1-3s）→ 所有镜都不满足 Seedance 4s 硬约束 → 全部分镜表需重排为 3 段 ×10s。根因：Pipeline 的"镜号"语义与传统影视不同，拆镜时必须前置检查聚合后每镜是否 ≥4s。
- ⚠️ (v4.0新增) Phase 1 镜头语言规划输出后，必须执行「运镜可行性校验」：逐镜检查跨功能区摇镜（吧台→酒架等 ⛔）、一镜到底+推拉冲突（⚠️）、POV+C类冲突（⛔）。这些错误在 Phase 4 才拦截会导致返工 Phase 1→4 全链。详见 Phase 1 出口门禁 G1-9~G1-11。
  <!-- 通用 --> 跨功能区摇镜在 Phase 4 铁律3才拦截 → 返工代价是4个Phase。v4.0 将铁律3前置到 Phase 1 Step 1.3.5 运镜可行性校验。

### Phase 2
- ❌ 不要忘记分配@引用编号。不要跳过家族库检索。
  <!-- 通用 --> 忘记@引用→Phase 4生成时种子词缺失→角色漂移第3镜就开始。修复：Phase 2结束时自动输出@引用映射表。
- ⚠️ (v3.17新增) 不要跳过 Step 2.5 资产参考图提示词生产（Phase 2 内）。场景机位空景和动作参考提示词是 Phase 3 写背景和动作的关键参考。
  <!-- 猫的晚安特调 2026-05 --> 缺场景机位映射 → Phase 3 各镜背景描述不一致，镜03/05/06缺布偶猫和酒架位置关系，需要逐镜补。修复：v3.19 在场景模板中新增 shot_angles 字段。
- ⚠️ (v3.19新增) 不要跳过 action_poses。关键动作没有参考提示词 → Phase 3 只能文字描述"猫双爪抱摇壶"，AI 不知道猫爪怎么放。
  <!-- 猫的晚安特调 2026-05 --> 镜04的摇壶动作只在分镜表里写"花式摇壶"，无动作参考图，写提示词全靠脑补猫爪姿。修复：v3.19 角色模板新增 action_poses。
- ⚠️ (v3.19新增) 资产提示词不要只出角色三视图。场景机位空景（P0）+ 动作参考（P0）比角色三视图更重要。
  <!-- 猫的晚安特调 2026-05 --> 旧资产提示词只有角色定妆照+场景空镜，缺少各机位空景图 → Phase 3 写背景时没有参考。修复：v3.19 资产提示词按4层优先级产出。
- ⚠️ (v3.19新增) 场景空景提示词要区分机位，不要一个全景空镜打天下。不同机位看到的背景元素不同。
- ⚠️ (v4.1新增) rapid 模式下 Step 2.5（Phase 2 内）仅产出 P0 层级（场景机位空景 + 动作参考），跳过 P1 角色三视图和 P2 道具+色彩。时间有限时优先保场景和动作的视觉锚点，角色/道具依靠 Phase 1 的角色锚定文字描述即可。
- ⚠️ (v3.21新增) 多角色项目（≥2）在 Phase 2 资产拆解输出必须包含「角色×镜号 出场矩阵」表格。单文件修改角色出场时（如镜05移除某角色），易漏改其他文件中的同角色引用。
  <!-- 猫的晚安特调 2026-05 复盘 --> 镜05移除布偶猫后，分镜脚本+Seedance提示词+镜头规划表中的布偶猫引用未同步删除，导致后续轮次才发现。修复：v3.21 Phase 2 资产拆解增加角色×镜号出场矩阵，作为后续 Phase 修改时的跨文件一致性校验锚点。
  <!-- 猫的晚安特调 2026-05 --> SCENE_屋顶酒吧只有一个全景空镜 prompt，但镜01(吧台后)和镜02(入口POV)需要不同的背景参考。修复：v3.19 按 shot_angles 出多张机位空景 prompt。

### Phase 3
- ❌ 不能在格式未确认前就批量输出。不能跳过动作逻辑推演。不能用@Image语法(GPT Image 2不识别)。
  <!-- FELIPEGARI 2026-05 --> 跳过格式样本直接生成5组分镜图 → 用户说"全部改回竖屏" → 全部重做。修复：Phase 3先出1组格式样本，确认后再批量。
- ⚠️ (v2.5更新) 单镜 Panel 数由 field_14.panel_count (3-6) 决定；panel_complexity 直接查表：simple=3 / moderate=4 / complex=5 / extreme=6。旧 v1 9 key 自动迁移后使用统一 panel_count。
  <!-- 猫的晚安特调 2026-05 → v2.5 更新 --> 旧逻辑(v3.18)按动作复杂度自适应分配 Panel。v2.5 起统一为 3-6 Panel 查表制，不再保留低于3格的完整 pipeline 例外。
- ⚠️ (v4.1新增) rapid 模式下每镜仅 1-2 Panel（仅分解关键动作起落点，非完整 v2 规则）。detailed 模式 3-6 Panel（由 panel_complexity 驱动，panel_count 直接查表）。
- ⚠️ (v3.18新增) 🔵主体动作箭头必须画在VISUAL区图面上（自然语言描述），🟢运镜箭头仅在info strip文字区。不可全部混在info strip。
  <!-- 猫的晚安特调 2026-05 --> 旧箭头规范将所有箭头都写在info strip文字区，GPT Image 2不会在图面上渲染箭头。修复：分离渲染位置——🔵画VISUAL图面、🟢留在info strip。
- ⚠️ 画幅决定Panel形状+排列方向（沿长边排列，不可交换）。9:16竖屏→单列竖排（`vertical_stack`，全宽横条），16:9横屏→单行横排（`horizontal_strip`，全高竖条）。6panel+16:9单行过窄时 fallback `grid_2x3`。
  <!-- KPOP-MECHA 2026-05 --> 此前Schema锁死panel_count为3/4，1镜也硬塞3面板。v3.11改为自适应：段内镜数→自动判断一张图塞几个Panel→超上限自动拆组。
- ⚠️ 箭头标注规范（固化）：
  <!-- 调酒实验室 2026-05 --> 箭头标注方式迭代 4 版（文字→emoji→混合→纯文字）后固化。
  | 标注项 | 位置 | 颜色 | 方式 |
  |--------|------|:--:|------|
  | 物体/主体运动 | 画在图上（VISUAL 区） | 蓝 | 自然语言描述，不用 emoji 符号 |
  | 运镜方向 | info strip 文字区 | 绿 | emoji 符号 (`⬆️⬇️➡️⬤`) |
  箭头风格：干净矢量实线 + 三角形箭头尖，纯色，**禁止模糊/残影/振动线/虚线轨迹**。
- ⚠️ (v3.14) 室内场景不要用模糊光描述，必须锚定实体光源。前景层+人物比例参照要根据分镜表判断，不可凭空添加。
  <!-- 通用 --> 室内场景只写"暖光"/"昏暗的光线" → AI随机附魔光效 → Phase 5 光源方向检查FAIL。修复：根据分镜场景描述锚定到具体门窗/灯具。
- ❌ Phase 3 审计修复结果不要直接 dump 到 Phase 4 prompt。scene-logic-judge/其他审计的修复建议（如"空杯底部有接触阴影"）必须翻译为视觉语言后再写入，不可逐字复制工程术语。
  <!-- 橘猫酒馆 seg_01 2026-05 --> "空杯底部有接触阴影"工程描述直接复制到 Environment 段 → AI 不识别或无法精确执行。修复：Phase 4 组装时加一道"审计修复→视觉语言翻译"环节，转换为 Light 段阴影描述隐式表达。
- ⚠️ (v3.19新增) 每镜 info strip 必须标注 BACKGROUND VIEW 和 REF_PROMPT。同一机位的多镜之间背景元素要一致。
  <!-- 猫的晚安特调 2026-05 --> 镜03/05/06都是"吧台前"机位，但写提示词时布偶猫位置和酒架描述不一致。修复：v3.19 info strip 新增这两行，强制标注机位和参考编号。
- ⚠️ (v3.19新增) 背景变化要跟镜号逻辑走。相同机位的镜号背景元素必须统一（如镜03/05/06都是吧台前，布偶猫在画左、橘在画右、酒架在背景中）。
  <!-- 猫的晚安特调 2026-05 --> 镜03补了布偶猫+酒架+天际线，但镜05/06最初没补。修复：v3.19 质量门控新增"相同机位的镜号背景元素统一"检查。
- ⚠️ (v3.20新增) 有空间分隔物的场景（吧台/柜台/窗台/栏杆等），多角色同镜时必须明确标注"在[分隔物]后/前"的Z轴位置关系。只写"角色在画左/画右"不足以让AI推断分隔关系。
  <!-- 猫的晚安特调 2026-05 --> 镜03 布偶猫在吧台前、画面左1/3处跳上吧椅 + 橘在吧台后、画面右1/3处背对，两人同平面无吧台分隔描述，AI可能画在同一侧。修复：v3.20 scene-logic-judge ①空间一致性新增"空间分隔物锚定"检查项（⛔阻断级），scene-spatial-multicharacter 输出格式新增 spatial_barriers 字段。
- ⚠️ (v3.20新增) VISUAL描述中禁止使用 `(X%,Y%)` 数值坐标标注位置。AI生图模型将 `(30%,50%)` 优先理解为"该物体占画面30%大小"而非"坐标为30%位置"。必须替换为范围词（`画面左1/3处` / `吧台面中央偏下`）或对象参照（`酒架上层靠右` / `杯沿上方`）。
  <!-- 猫的晚安特调 2026-05 --> 7 镜共 42 处 `(X%,Y%)` 被 AI 误识别为大小比例 → 人物和物品位置偏移/大小异常。修复：全部替换为"画面左1/3处""吧台面中央""酒架上层靠右"等范围词+对象参照混合描述。原 Phase 1.5（现 Phase 1 Step 1.5）镜头语言规划表同步更新为"范围词优先、数值坐标仅供内部参考"的双轨制。

### Phase 4
- ❌ 不要忽略家族库检索直接从零写。ZH提示词不超过1800字符。一镜到底不能缺少衔接词。
  <!-- 橘猫酒馆 2026-04 --> 一镜到底写了"切至特写"→Seedance理解为硬切→画面跳变。修复：必须用"推近至特写 / 顺滑过渡"的衔接词，杜绝"切"字。
  <!-- FELIPEGARI 2026-05 --> 家族库有现成 Atmosphere_酒类_KPOP 模板未检索→从零写→生成质量不如复用模板。
- ❌ 不要在功能区域跨度大的场景使用一镜到底摇镜+角色移动。
  <!-- 调酒实验室 2026-05 --> Shot 02 工作台（左）→摇至仪器台（右），同一质检员被 Seedance 识别为两个不同人物。
  修复：改用 match-on-action 硬切——动作最高点切，两段固定机位，CSLV 协议。瓶的轨迹高度在切点前后一致作为跨镜锚点。
- ❌ 不要跳过场景→模板匹配。
  <!-- 调酒实验室 2026-05 --> Phase 4 做了场景路由判定但未套用 seedance-director 层2模板 → 缺少 MOOD/量化运镜/铁律负面词/动作意图+结果写法 → 3 段全部重写。
  规则：路由确认后，按判定结果匹配对应模板。A→Atmosphere / B→Product / C→Emotion / D→Action / E→Suspense / F→Card。匹配成功则套用，无匹配则标注跳过用 7 元素格式兜底。
- ⚠️ (v3.16) A类（Atmosphere）一镜到底段，Camera 字段不要同时写"一镜到底无剪辑"+"推近→后拉"。AI 模型将"一镜到底"倾向理解为 static camera，两者语义冲突导致运镜弱化。
  <!-- 橘猫酒馆 seg_01 2026-05 --> 镜01 "一镜到底无剪辑" + "极特写推近→后拉" → Seedance 运镜指令弱化。修复：改用 "single continuous smooth take: PUSH IN → PULL BACK" 措辞，详见 seedance-director v5.4 A模板约定措辞。
- ❌ Midjourney/静态图语法（--aspect / --ar / --style）不要残留在视频提示词中。Seedance/Kling 等视频模型不识别此语法，竖屏比例应在生成界面手动选择。
  <!-- 橘猫酒馆 seg_01~07 2026-05 --> 所有 7 段末尾都有 `--aspect 9:16`，这是 Midjourney 工作流的遗留格式。修复：Phase 4 输出前增加"旧工具语法清理"步骤，删除 --aspect/--ar/--style 等参数行。

### Phase 5
- ❌ 不要跳过修复后的重新验证。
  <!-- 通用 --> 5.1 只修复第一个问题就跳过重检 → 修复引入新逻辑问题未发现。修复后必须完整重跑9维核查。
  <!-- 通用 --> 5.2 只修复第一个问题就跳过重检 → 修复引入新格式问题未发现。修复后必须完整重跑10+4项核查。
- ⚠️ (5.1) 画面逻辑判断与格式预检是质量验证的两个侧面：5.1 查内容逻辑（空间跳变/动作断层），5.2 查格式质量（缺字段/语法错误）。两者都必须经过用户判断才能放行。
  <!-- v3.10 --> 原 Phase 4.5 和 Phase 5 分离，导致 Phase 5 自动通过无人审查。现已合并为统一的 Phase 5 质量验证，两个子步骤都需要用户判断。
- ⚠️ (v4.1新增) rapid 模式下 Phase 5 仅执行 ⛔ 阻断项检查，⚠️ 建议项全部跳过。快速验证阶段"不出硬伤"比"面面俱到"重要，⚠️ 项大多是锦上添花（情绪-色彩匹配、景别-场面调度微调等），时间有限时先保底线不出错。
- ⚠️ (5.2) AntiSlop清洗词列表内置（10+项）：`beautiful`, `stunning`, `masterpiece`, `breathtaking`, `magnificent`, `spectacular`, `incredible`, `amazing`, `perfect`, `epic` — Seedance对这些泛化赞美词不敏感甚至反效果。详细列表见 `prompt_library/_shared/antislop-words.md`。
- ⚠️ (v3.16) 正负面提示词语义重叠检查：正面 Style 段的约束声明（如"纯写实动物禁止拟人化"）与 NEGATIVE 段的同类词（如"拟人化猫"）重复时，说明注入源未去重。Phase 5.2 应增加语义重叠检测维度。
  <!-- 橘猫酒馆 seg_01 2026-05 --> "禁止拟人化"同时在正面 Style 和负面词中出现，多 skill 注入未去重。修复：Phase 5.2 新增⑰正负面语义重叠检查项。
- ⚠️ (v4.0新增) Phase 5 BLOCK 后不要盲目返工。先查 `references/protocols/retrospective-modification.md` 中的「Phase 5 BLOCK 回滚影响矩阵」定位根因 Phase（空间一致性→P2 / 动作链→P1 / 格式问题→P4），避免在错误位置修复导致无限循环。
  <!-- 通用 --> Phase 5 BLOCK 后用户不知道该回滚到哪个 Phase → 改了 Phase 4 但根因在 Phase 2 → 修复不彻底。v4.0 新增回滚影响矩阵解决。

### Phase 6
- ❌ 不要在只跑了一个项目还缺少足够数据的情况下做跨项目深度复盘。单项目用快速复盘模式即可。
  <!-- 通用 --> L3 预测需要 ≥3 个项目才能有效启用。项目数不足时只跑 L1+L2 统计归因层。
- ⚠️ 复盘报告中的应用建议不要全选盲点"全部应用"——逐项勾选，确认每项改进不会引入新问题后再批量写入。
  <!-- 通用 --> 批量修改 SKILL.md / phase 文档 / config.json 是不可逆操作，全选可能导致 Gotchas 误覆盖。
- ⚠️ **pipeline-retrospective 未安装时的降级**：如果 `~/.workbuddy/skills/pipeline-retrospective/` 不存在，自动降级为内联简化版复盘——输出 L1 统计摘要（项目数/Phase耗时/Gotchas命中），跳过 L2 归因和 L3 预测。
  <!-- 通用 --> 复盘引擎是可选的，但不应该因为没有它就让 Phase 6 完全空白。
- ⚠️ (v4.1新增) rapid 模式下 Phase 6 仅输出 L1 统计摘要（项目数 / 各 Phase 耗时 / Gotchas 命中数），跳过 L2 归因分析（根因归类 + 高发模式识别）和 L3 预测（改进建议 + 影响预估）。快速验证阶段积累数据少、归因信噪比低，L2/L3 的 ROI 不足以抵消时间成本。

### 通用
- ❌ 每个Phase结束明确说"进入Phase X？"。不要忘记保存中间产物。回溯修改时查影响矩阵。

---

## Gotchas 生命周期（v4.0-rc 新增）

> 状态说明: **active** = 仍然可能触发 / **fixed** = 新版本已修复 / **obsolete** = 连续3版本未触发  
> Phase 6 复盘时，pipeline-retrospective 会读取本表并输出清理建议。

| # | Gotcha 摘要 | 发现版本 | 发现项目 | 状态 | 最近触发 |
|---|-----------|:--:|------|:--:|:--:|
| 1 | Phase 0 竞品分析不充分 → 方向错误全链路返工 | v3.6 | FELIPEGARI | active | v3.21 |
| 2 | 有剧本时跳过 script-evaluator 评分 <70 → 垃圾进垃圾出 | v3.6 | — | active | — |
| 3 | 跳过节拍诊断 → Phase 4 情绪曲线混乱 | v3.7 | — | active | — |
| 4 | Phase 1 未确认核心场景设定 → 全部场景重写 | v3.5 | 橘猫酒馆 | active | v3.21 |
| 5 | 分镜表缺少情绪值/节拍标注 → Phase 4 运镜光影无法匹配 | v3.7 | — | active | — |
| 6 | 跳过镜头语言规划 → 预览图构图混乱 | v3.17 | — | active | — |
| 7 | 按传统影视逻辑拆短镜(<4s) → 不满足 Seedance 硬约束 | v4.1 | 猫的晚安特调 | active | v4.0-beta |
| 8 | 运镜可行性未校验 → Phase 4 铁律3才拦截返工 | v4.0 | — | fixed | v4.0-alpha |
| 9 | Phase 2 未分配@引用/跳过家族库 → 角色漂移第3镜开始 | v3.4 | — | active | v3.21 |
| 10 | 缺 shot_angles 场景机位映射 → 多镜背景描述不一致 | v3.19 | 猫的晚安特调 | active | v3.21 |
| 11 | 缺 action_poses 动作参考 → 提示词全靠脑补 | v3.19 | 猫的晚安特调 | active | v3.21 |
| 12 | 缺角色×镜号出场矩阵 → 移除角色后多文件残留 | v3.21 | 猫的晚安特调 | active | v3.21 |
| 13 | Phase 3 格式未确认就批量输出 → 全部重做 | v3.10 | FELIPEGARI | active | v3.21 |
| 14 | Panel数硬塞3个 → 简单镜浪费、复杂镜不够 | v3.18 | 猫的晚安特调 | active | v3.21 |
| 15 | 箭头全部写在 info strip → AI 不在图面渲染 | v3.18 | 猫的晚安特调 | active | v3.21 |
| 16 | 室内场景用模糊光 → AI 随机附魔光效 | v3.14 | — | active | — |
| 17 | 缺少 BACKGROUND VIEW / REF_PROMPT → 同机位背景不一致 | v3.19 | 猫的晚安特调 | active | v3.21 |
| 18 | 使用 (X%,Y%) 数值坐标 → AI 误识别为大小比例 | v3.20 | 猫的晚安特调 | active | v3.21 |
| 19 | Phase 4 跳过家族库检索/跳过场景→模板匹配 → 从零写质量差 | v3.4/v3.9 | 橘猫酒馆/调酒实验室 | active | v3.21 |
| 20 | 一镜到底+切字衔接词 → Seedance 理解为硬切 | v3.4 | 橘猫酒馆 | active | v3.21 |
| 21 | A类 Camera 语义冲突（一镜到底 vs 推拉） | v3.16 | 橘猫酒馆 | active | v3.21 |
| 22 | Midjourney 语法残留（--aspect/--ar/--style） | v3.16 | 橘猫酒馆 | active | v3.21 |
| 23 | Phase 5 修复后跳过重新验证 → 修复引入新问题 | v3.10 | — | active | — |
| 24 | Phase 5 BLOCK 后盲目返工 → 改错 Phase 无限循环 | v4.0 | — | fixed | v4.0-alpha |
| 25 | rapid 模式 Phase 5 跳过 ⚠️ 项 → 有硬伤风险 | v4.1 | — | active | v4.0-beta |
| 26 | AntiSlop 词静默污染（beautiful/stunning 等） | v3.16 | — | active | — |
| 27 | 正负面提示词语义重叠 → 多 skill 注入未去重 | v3.16 | 橘猫酒馆 | active | — |
| 28 | Phase 6 数据不足 (<3项目) 做深度复盘 → 预测信噪比低 | v3.12 | — | active | — |
| 29 | pipeline-retrospective 未安装 → Phase 6 完全空白 | v3.12 | — | active | — |
| 30 | Phase 4 跨功能区摇镜 → 同角色被识别为两人 | v3.9 | 调酒实验室 | active | v3.21 |
| 31 | (v4.3新增) 缺少 Style Bible → 全片风格漂移在 Phase 5 才被发现 | v4.3 | — | active | — |
| 32 | (v4.3新增) 按微动作切镜 → 视频段落太碎，Seedance 4s 硬约束频繁触发 | v4.3 | — | active | — |

> **维护规则**: 每个版本发布时逐条复核。连续3版本未触发的 → obsolete → Phase 6 复盘建议清理。

---

## 常见问题

### Q: 可以跳过Phase 0吗？
A: 可以。用户有完整创意Brief时直接从Phase 1开始。首次新品类/新风格建议走Phase 0。

### Q: 可以跳过Phase 0.5吗？
A: 新项目不能跳过。如果缺少用户风格参考，Phase 0.5 使用品类默认风格。旧项目 Fallback 到 config.style 字符串。

### Q: Duration Buffer 会改变 Seedance 硬限制吗？
A: 不会。Seedance 4-15s 仍然是硬限制。Duration Buffer 只是在 4-15s 范围内加了更严格的下限（detailed 5s, rapid 8s），留有 1-2s 剪辑余量。

### Q: Phase 4何时用并行模式？
A: ≥5组时自动SubAgent并行。≤4组逐组确认（交互更精细）。

### Q: 提示词家族库怎么起步？
A: 第一个项目走完Phase 1-5，归档自动创建。起步零额外工作。

### Q: 想用Kling/Runway而非Seedance？
A: Phase 0-5与平台无关，提示词格式需适配。

### Q: Phase 5 为什么有两个子步骤？
A: 5.1（画面逻辑判断）检查内容层面——空间跳变、动作断层、光影矛盾等"生成后才会发现"的问题。5.2（格式预检）检查格式层面——缺字段、语法错误、antislop词残留。两者互补，且都需要用户判断后才能放行进入最终交付。

### Q: 节拍诊断对我有什么实际帮助？
A: 节拍诊断确保剧本的情绪曲线符合目标风格的节奏要求。在Phase 0解决节奏问题，比Phase 4生成提示词后发现情绪混乱再返工便宜得多。

### Q: Pipeline 到 Phase 5 就结束了，怎么生成视频？
A: Phase 5 交付的是一套完整且经过双重验证的提示词包。拿着这个提示词包去即梦/Seedance 平台手动粘贴生成即可。Pipeline 的价值在于"高质量提示词生产"，视频生成执行是独立步骤。

### Q: Phase 6 复盘什么时候跑？
A: 单项目完成后跑快速复盘（L1+L2），积累 3 个以上项目后跑跨项目深度复盘（L1+L2+L3）。也可以手动随时触发"复盘"命令。

---

## Metrics

每次 pipeline 运行完成后，自动更新 `{品牌}_项目状态.json` 中的：
- `quality.skill_scores`: 6维评分卡（每次子技能调用后评估）
- `phases.{N}.completed_at` + `phases.{N}.version`

子技能端：各子技能按需追加轻量运行摘要到各自 memory 中。

Phase 6 端：pipeline-retrospective 输出改进报告，用户勾选的改进项自动应用到 SKILL.md / phase 文档 / config.json / 子技能。

---

## 配套文件索引

| 文件 | 内容 | 何时加载 |
|------|------|---------|
| `references/phases/phase0-选题策略.md` | Phase 0 选题+竞品+创意方向+★节拍诊断 | 启动新项目时 |
| ★ `references/phases/phase0_5-style-bible.md` | Phase 0.5 Style Bible 生成规则+字段规范+G0.5门禁（v4.3 新增） | Phase 0.5 执行时 |
| `references/phases/phase1-创意脚本.md` | Phase 1 脚本+分镜+★节拍标记 + Step 1.5 镜头语言规划 + Style Bible 引用 + Duration Buffer | Phase 1 执行时 |
| `references/phases/phase2-资产拆解.md` | Phase 2 种子词+@引用+家族检索 + ★action_poses + ★shot_angles + Step 2.5 资产参考图提示词生产 | Phase 2 执行时 |
| `references/phases/phase3-分镜参考帧.md` | Phase 3 分镜提示词格式+★JSON导出+★自动分组决策+★构图参考 | Phase 3 执行时 |
| `references/phases/phase4-视频提示词.md` | Phase 4 7元素+SSCP/CSLV+并行 | Phase 4 执行时 |
| `references/phases/phase5-质量预检.md` | Phase 5 5.1画面逻辑 + 5.2格式预检 | Phase 5 执行时 |
| `references/phases/phase6-复盘优化.md` | Phase 6 复盘：输入/输出/执行方式 + 与 pipeline-retrospective 关系 | Phase 6 执行时 |
| [pipeline-retrospective] | Phase 6 复盘引擎：L1统计+L2归因+L3预测+批量应用 | Phase 6 执行时 |
| `references/protocols/sscp-cslv.md` | SSCP+CSLV协议完整规范 | 需要检查连贯性时 |
| `references/protocols/hooks-system.md` | Hooks系统+自动化触发 | 理解自动化行为时 |
| `references/protocols/retrospective-modification.md` | 回溯修改协议+依赖图 | 修改Phase输出时 |
| `references/family-management.md` | 家族管理：归档+复用+去重 | Phase 2/4 |
| `references/project-management.md` | 项目状态JSON+评分卡 | 项目初始化时 |
| `references/resources/camera-presets.md` | ★运镜+构图+景深三库合一(19构图+11运镜+6景深) | Phase 1 Step 1.5 / Phase 4 运镜设计时 |
| ★ `references/resources/object-lock-presets.md` | 硬质道具防变形预设库（v4.3 新增） | Phase 2 Step 11 Object Lock 生成时 |
| ★ `scene-asset-judge/references/p2_assets_contract_v0_3.md` | p2_assets.json 数据契约 v0.3 详细定义（v4.3 新增） | Phase 2 执行时 / 跨 Phase 数据校验 |
| `references/resources/lighting-presets.md` | 光影预设库(5方案+模板) | Phase 4 光影设计时 |
| `references/resources/audio-presets.md` | 音效预设库(5氛围+时间码) | Phase 4 音效设计时 |
| `references/quick-reference.md` | 光线速查/运镜术语/FAQ | 需要查表时 |
| `templates/pipeline-templates.md` | 创意输入表/分镜表/预检报告模板 | 需要生成表格时 |
| ★ `templates/storyboard-prompt-schema.json` | 分镜提示词JSON Schema | Phase 3 导出JSON时 |
| ★ `templates/segment-prompt-schema.json` | 视频提示词JSON Schema | Phase 4 导出JSON时 |
| ★ `schemas/phase3-schema.json` | 分镜参考帧字段+排版配置（已从 config.json 拆分） | Phase 3 执行时 |
| `examples/mango-tavern.md` | 橘猫酒馆完整示例 | 新用户首次使用时 |

## 外部技能依赖

> 所有子技能均与本主控技能同目录部署，由运行时自动发现。以下为 Phase 映射速查。

| 技能 | Phase | 用途 | 自动加载 |
|------|:---:|------|:--:|
| ad-brainstorm-ing | 0 | 模糊创意孵化 → 结构化剧本框架（Phase 0 第一步） | ✅ |
| script-evaluator | 0 | 剧本大纲 + 631评分 + 改稿 + ★模式D/E节拍诊断 | ✅ |
| ai-video-script | 1 | 视频脚本正文生成（不产出机器用分镜表） | ✅ |
| script-to-storyboard | 1 | 唯一标准 13 字段分镜表产出者 | ✅ |
| scene-asset-judge | 2 | 资产拆解 + 种子词 + 漂移预警 + 资产参考图提示词 | ✅ |
| storyboard-renderer | 3 | p2_assets.json → gpt-image 分镜参考帧 prompt（含数据校验） | ✅ |
| segment-storyboard | 4 | p2+p3 → seedance-director 段故事板（Phase 4 起跑，p3 已完成，含数据校验） | ✅ |
| gpt-image | 3(辅助) | 纯文本模式：仅提示词格式参考 / 视觉参考模式：实际生图（需 API Key） | 可选 |
| seedance-director | 4 | 6 类场景路由 + 生成时自检 → 视频提示词生成 | ✅ |
| scene-logic-judge | 5.1 | 9 维画面逻辑核查（130分制） | ✅ |
| **scene-style-judge** | **5.3** | **风格遵循检查：STYLE_ADHERENCE 8 项（v4.3 新增）** | **✅** |
| prompt-quality-checklist | 5.2 | 13 项提示词格式预检（含跨段资产一致性⑬）+ 扩展项⑭⑮ | ✅ |
| pipeline-retrospective | 6 | L1统计→L2归因→L3预测→批量应用 | ✅ |

> **已废弃技能**（逻辑已吸收为 G2 门禁 14 项，无需部署）：
> `scene-director-thinking` / `scene-lighting-engine` / `scene-spatial-multicharacter` / `scene-micro-expression`
