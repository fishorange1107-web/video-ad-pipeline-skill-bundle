# CHANGELOG

## v4.2.5 Asset-A 补丁 (2026-05-24) — 数据契约落地

### ★ Asset-A 数据契约
- `action_poses[]`（10必填+2推荐）：由 scene-asset-judge Step 5 生成，写入 p2_assets.json 根级。字段含 start_pose → motion_process[3-5步] → end_pose 完整动作链。storyboard-renderer 读取 reference_prompt_hint 填入 REF_PROMPT
- `shot_angles[]`（11必填+1条件）：由 scene-asset-judge Step 6 生成，写入 p2_assets.json 根级。字段含 visible_elements[≥3项·含locked标记] + spatial_anchors[≥3个] + background_lock_items[≥3项]。storyboard-renderer 读取 reference_prompt_hint 填入 BACKGROUND VIEW
- `p2_assets.json` 新增 `_data_contract_version: "0.2"`，下游 L2-8 据此判断是否进入 Fallback

### 🔧 子技能修改
- scene-asset-judge: 6→8 步流水线重排，废弃 state.json，统一写 p2_assets.json + project_index.json
- storyboard-renderer: L2 校验新增 3 项 WARN（action_poses/shot_angles/data_contract 缺失），组装规则新增 BACKGROUND VIEW / REF_PROMPT 读取 + Fallback 策略

### 🛡️ 兼容性
- 旧项目（_data_contract_version 缺失或 < "0.2"）：L2-6/7/8 三 WARN → 0 BLOCK → Fallback 从分镜文本推导
- G2 门禁新增 G2-15：_data_contract_version = "0.2"（⚠️ WARN，旧项目豁免）

---

## v4.2.5 Asset-B 补丁 (2026-05-24) — 资产参考图模板

### ★ Asset-B 5 类模板
- **P0 场景机位空景**：消费 shot_angles[]，含 7 项元数据声明块，标准版+简化版
- **P0 动作参考图**：消费 action_poses[] + visual_anchors，含 7 项元数据
- **P1 角色参考板**：每角色 1 张四合一参考板（正/侧/背/场景），不拆 4 张独立图
- **P2 道具参考图**：含比例参照（按资产类型选择），禁止项不含裸 "text"
- **P2 色彩板**：汇总全部 hex 色值

### 🔧 输出
- 新增 `scene-asset-judge/references/asset-prompt-templates.md`（5 类模板完整定义）
- scene-asset-judge Step 9 生成 `p2_asset_prompts.md`，通过 `files.p2_asset_prompts` 索引
- `image_map[]` 扩展至 P0-P2 全部 @ImageN（新增 ref_type: character_sheet / prop_reference / product_reference / color_palette）
- style_exclusions fallback 使用内置最小禁止集 `["unrelated text", "watermark", "extra annotations"]`

### 🛡️ 约束
- 禁止项来自项目 style_exclusions，不硬编码风格限制词（no cartoon 等）
- 比例参照按资产类型选择，不写死一元硬币
- 输出参数使用通用规格（aspect + resolution_hint），不绑定 `--size portrait` 等工具参数
- `phases.p2.output_file` 保持 `p2_assets.json` 不变

---

## v4.2.5 Asset-C 补丁 (2026-05-24) — 动作提示词方法论全链路接入

### C-A: Phase 1 人物动作升级
- 简单动作一句式（≤40字）：`{起点}→{过程}→{终点}`
- 复杂动作三段式（≤120字）：`起始:... / 过程:... / 结束:...`
- 完整版进入 `action_full`（JSON），表中保留简化版

### C-B: action_poses 强化
- 新增 `action_complexity`（simple/moderate/complex，自动判定）
- `body_mechanics` 分级阻断（simple→推荐/moderate→WARN/complex→BLOCK）
- 新增推荐字段：`prop_contact_points` / `timing_note`
- `reference_prompt_hint` 增强——压缩进 force_chain + prop_contact + timing

### C-C: action_poses 传递链路
- segment-storyboard 新增读取 `p2_assets.json → action_poses[]`，写入 ACTION_POSES 段
- seedance-director D 类按 action_complexity 选子模式，追加 BODY/PACE/MOTION_CAMERA
- 无 action_poses 时回退旧 D 类逻辑，不阻断

### C-D: 质量检查补充
- scene-logic-judge ② 新增动作过程完整性检查；⑨ 新增身体力学合理性 + 道具接触点连续性
- 不新增第⑩/⑪维，仍为 9 维 / 130 分

### 子技能改动
- script-to-storyboard (2), scene-asset-judge (2), segment-storyboard (1), seedance-director (1), scene-logic-judge (2)
- 共 8 文件

---

## v4.2.5 (2026-05-24) — 首批文档审计修复

### 🔧 版本统一
- SKILL.md / config.json / README.md 版本号统一为 v4.2.5
- 子技能保留各自真实版本（seedance-director v5.9.1 / prompt-quality-checklist v1.4.1 / script-to-storyboard v2.4.0）

### 📝 文档修复
- 新建 `prompt_library/_shared/antislop-words.md`（59行，3类词表）
- Phase 5 维度从7维升级为9维/130分制，对齐 scene-logic-judge v1.1
- `quick-reference.md` 完全重写，匹配 v4.2 架构
- `subagent-specs.md` 替换 `sessions_spawn` 伪代码为 Agent 工具 API
- config.json 移除本机硬编码路径
- config.json 删除 `features` 废弃开关块（`enable_director_thinking` 等 4 项，v4.0 已吸收为 G2 门禁）

### 🧹 .5 编号清理
- Phase 文档 heading 级 `Phase 1.5/2.5` → `Step 1.5/2.5`
- 20+ 处正文执行级 .5 引用 → Step 表述
- 全量 grep 验收：0 处当前执行级残留，10 处历史说明保留

---

## v4.2 (2026-05-22) — SubAgent 隔离架构

### 🏗️ SubAgent 隔离（P0）
- Phase 0-5 在独立 SubAgent 中执行，主会话不累积完整输出
- `project_index.json` 作为 Phase 间文件总线，替代单一 state.json
- 上下文瘦身规则：每 Phase 完成后只保留摘要指标
- Phase 3 分镜表特殊处理：`p3_storyboard.json`(机器读) + `p3_storyboard_full.md`(人类审阅)

### 🔄 Phase 编号归并
- 原 Phase 0.5（创意孵化）→ Phase 0；原 Phase 1.5（镜头语言规划）→ Phase 1
- 原 Phase 2.5（资产参考图提示词）→ Phase 2
- 统一为 Phase 0-6 全链路，消除 .5 后缀歧义

---

## v4.1 (2026-05-22) — 双开发模式

### ⚡ detailed / rapid 模式
- **细致开发**：段长≥4s、完整竞品、4层资产、2-5 Panel、Phase 5 全量验证、完整复盘
- **快速开发**：段长≥8s、竞品速览、P0资产、1-2 Panel、仅⛔阻断项、L1统计
- 模式通过 `config.json → mode` 字段控制，Phase 0 启动时读取
- 各 Phase 门禁段长阈值从配置读取，非硬编码

---

## v4.0 (2026-05-21) — 门禁系统与质量闭环

### 🎯 G2 门禁整合（4个废弃子技能吸收）
- `scene-director-thinking` / `scene-lighting-engine` / `scene-spatial-multicharacter` / `scene-micro-expression` 判断逻辑吸收为 G2 门禁 14 项
- 这 4 个技能不再作为独立技能调用，`config.json` features 开关标记 deprecated

### 🎯 seedance 生成时自检（Layer 2.5）
- prompt-quality-checklist ⑬跨段资产一致性
- QC 量化输出

### 🛡️ Gotchas 生命周期管理
- 30 条 Gotchas 含状态标记（active / fixed / obsolete）
- Phase 6 复盘时自动输出清理建议
- 连续 3 版本未触发 → obsolete

---

## v3.22 (2026-05-20) — 架构整理

### 🎯 Phase 编号归一（消除 .5 后缀）
- `phase0.5-创意孵化.md` 逻辑并入 Phase 0；`phase1.5-镜头语言.md` 逻辑并入 Phase 1
- `phase2.5-资产参考图.md` 逻辑并入 Phase 2
- 统一为 Phase 0-6 全链路，消除 .5 后缀歧义

### 🎯 gpt-image 双模式
- **纯文本模式（默认）**：gpt-image 仅作提示词格式参考，不实际生图
- **视觉参考模式（可选）**：Phase 3 使用 gpt-image 生成实际参考帧

### 🎯 schema/config 拆分
- `phase3-schema.json` 从 `config.json` 拆分独立管理
- 桥接技能数据校验：`segment-storyboard` + `storyboard-renderer`
- `ai-video-script` 仅产出脚本正文（`script-to-storyboard` 为唯一分镜表标准）

---

## v3.21 (2026-05-20) — 多角色与品类模板

### 🎯 角色×镜号出场矩阵
- Phase 2 资产拆解新增「角色×镜号 出场矩阵」表格
- 作为后续 Phase 修改时的跨文件一致性校验锚点

### 🎯 质量与品类
- `prompt-quality-checklist` 新增⑫开发注释残留检测
- `scene-logic-judge` ⑦色彩新增创意豁免（酒类/萌宠品类）
- `config` 预置酒类/萌宠品类模板

---

## v3.20 (2026-05-19) — 空间与坐标规范

### 🎯 范围词替代数值坐标
- Phase 3 VISUAL 描述废弃 `(X%,Y%)` 数值坐标
- 改用范围词（`画面左1/3处`）+ 对象参照（`酒架上层靠右`）

### 🎯 空间分隔物锚定
- `scene-logic-judge` ①空间一致性新增⛔「空间分隔物锚定」检查项
- `scene-spatial-multicharacter` 输出格式新增 `spatial_barriers` 字段
- Phase 1.5 镜头语言规划表改为范围词优先双轨制

---

## v3.19 (2026-05-19) — 资产拆解重构

### 🔄 Phase 2 资产重构
- 角色新增 `action_poses`（关键动作清单）+ 场景新增 `shot_angles`（机位视角映射）
- Phase 2.5 从预览图生成改为资产参考图提示词生产（4层优先级：场景机位→动作参考→角色→道具+色彩）
- Phase 3 info strip 新增 BACKGROUND VIEW + REF_PROMPT 行
- 质量门控新增背景一致性/动作参考检查

---

## v3.18 (2026-05-18) — 分镜参考帧重构

### 🔄 Phase 3 重构
- 单镜动作节拍拆解 → Panel数自适应（简单2-3个，复杂4-5个，一张图不拆组）
- 🔵主体动作箭头画在 VISUAL 区图面，🟢运镜箭头分离至 info strip 文字区
- 删除旧"段内镜数→分组"矩阵

---

## v3.17 (2026-05-17) — 镜头语言规划器

### ★ 镜头语言规划器（19构图+11运镜+6景深）
- Phase 1 新增镜头语言规划步骤（构图+运镜+景深+位置坐标）
- `camera-presets.md` 重构为三库（构图+运镜+景深）
- Phase 2 新增预览图生成器（实际画面风格构图预览）

---

## v3.16 (2026-05-17) — 质量检查扩展

### 🧹 质量检查 4 项新增
- Phase 5.2 新增：⑮Camera语义冲撞 / ⑯肢体约束时间窗 / ⑰正负面语义重叠 / ⑱旧工具语法残留
- Phase 4 Gotchas：审计翻译 + 语法清理 + 相机语义自洽
- `seedance-director` v5.4 模板升级

---

## v3.15 (2026-05-17) — 逻辑预检前置

### 🔄 质量闭环强化
- Phase 3 嵌入 `scene-logic-judge` 预检
- antislop 清洗升为 5.1 必检项
- `scene-asset-judge` 自动输出触发点映射表
- `seedance-director` v5.3 模板升级

---

## v3.14 (2026-05-16) — 视觉增强

### 🎯 A1-A4 增强 + 光源引擎
- A1-A4 增强 + B2 `scene-lighting-engine`（3模块）
- B1-B4 补充完善

---

## v3.12 (2026-05-16) — 复盘闭环

### 🔄 Phase 6 复盘闭环
- 集成 `pipeline-retrospective`（L1统计→L2归因→L3预测→批量应用）
- 支持项目级/跨项目级双模式复盘

---

## v3.11 (2026-05-16) — 自动分组

### 🧩 Phase 3 自动分组
- 画幅→Panel形状→数量上限→段内镜数自适应分组
- Schema 放开 `panel_count` 限制

---

## v3.9 (2026-05-15) — 前置确认与规则固化

### 📋 Phase 0 前置确认清单
- 画幅/产品图/时长/视觉参考模式必须前置确认

### 🎯 场景→模板匹配规则
- Phase 4 场景→模板匹配规则
- 跨功能区摇镜 Gotcha

### 🖊️ Phase 3 箭头规范固化

---

### 🏗️ Phase 合并：4.5 + 5 → 统一质量验证
- 原 Phase 4.5（画面逻辑判断）与 Phase 5（格式预检）合并为统一的 Phase 5 质量验证
- Phase 5 拆为两个子步骤：5.1 画面逻辑判断 (scene-logic-judge) + 5.2 提示词格式预检 (prompt-quality-checklist)
- 两个子步骤都必须经过用户判断才能放行
- 5.2 采用分级处理：⛔阻断项自动修复，⚠️建议项展示给用户逐项判断

### 🗑️ 移除 Phase 6 视频生成执行
- 移除 Phase 6（Seedance API 调用）从主线，pipeline 到 Phase 5 结束
- 交付物变更为：通过画面逻辑 + 格式预检双重验证的完整提示词包
- 删除 `references/phases/phase6-合并优化.md`（孤儿文件，v3.9 已不存在的阶段）
- 删除 `references/phases/phase7-生成执行.md`（Phase 6 参考文档）
- 3 个 Phase 6 专用协议文件归档至 `prompt_library/graveyard/`：progressive-validation.md、continuation-extension.md、video-editing.md
- 更新所有跨文件引用（SKILL.md、phase4、phase5、config.json）

### 🧹 配套清理
- config.json：删除 `apikey_available` 字段，版本号更新至 3.10
- SKILL.md：全链路总览/决策速查/调用顺序/Gotchas/FAQ/协议速查/启动指南 全部对齐新架构
- phase4-视频提示词.md：12大场景模板索引标记 graveyard 归档文件
- phase5-质量预检.md：完全重写，新增 5.1 画面逻辑判断 + 5.2 格式预检分级
- 外部技能依赖表：移除 seedance2-cli / ark-video-storyboard 依赖
- 能力边界表：移除"渐进验证"条目，全链路不含 API 调用

---

## v3.7 (2026-05-15) — 故事节奏控制

### 🎵 节拍与情绪系统
- 集成故事节奏控制（script-evaluator v2.0 模式D/E）
- Phase 0.3 节拍诊断、Phase 1.5 分镜节拍标记
- 12 种风格预置对接

---

## v3.6 (2026-05-15) — 剧本评估集成

### 📝 script-evaluator 集成
- 剧本大纲生成 + 631评分 + 改稿建议
- Phase 0 扩展为"选题+剧本评估"双入口
- 10维100分评分体系对接视频生成

---

## v3.5 (2026-05-15) — 功能扩展

### 📹 续写/延长技术
- 突破 15s 限制的续写与延长方法
- Graveyard 失败案例归档体系
- 视频编辑/元素替换工作流
- 运镜术语库 + 风格/质量修饰词库

### 📚 模板与工作流
- 12 大场景模板索引（P1.3）
- 角色一致性专项模板（P1.4），含 4 层防御体系（锚点主图 / @Image引用 / reinforcement_prompt / hex色值注入）
- 6 步标准化创作工作流（P1.5）
- 跨技能术语同步机制

---

## v3.4 (2026-05-15) — 架构现代化

### 🧩 模块化拆分（P0 #1）
- SKILL.md 从 ~1600行 精简至 **249行**（Claude Code推荐≤500行）
- 拆分为：8个Phase文档 + 4个协议文档 + 3个管理文档 + 3个资源库文档
- 主文件仅保留：全链路总览、Phase决策速查表、协议/文件索引、Gotchas精华、FAQ

### 🤖 SubAgent 并行架构（P0 #2）
- Phase 4 批量生成(≥5组)自动 fork 为独立 SubAgent 并行执行
- Phase 7 渐进验证 L0通过后 L1+L2 可并行 fork
- Phase 决策速查表新增"并行"列

### 🪝 Hooks 自动化系统（P0 #3）
- 5个核心Hook：onPhaseComplete、onFailRetry、onContextThreshold、onAssetChange、onPhaseParallel
- onPhaseComplete：自动更新项目状态JSON + 质量评分
- onFailRetry：渐进验证失败→自动简化→重试(最多2次)
- onContextThreshold：80%自动save-session提醒
- onAssetChange：资产变更→自动标记下游Phase为pending

### 📊 6维评分卡（P1 #5）
- 新增 quality.skill_scores 字段
- 评分维度：完整性/可执行性/一致性保持/API效率/修复成功率/复用率
- 每Phase完成后自动更新子skill评分

### 📚 内置资源库（P1 #6）
- 运镜预设库：6场景原型×25+预设，含复合运镜模板
- 光影预设库：5种光影方案+三层光结构模板
- 音效预设库：5种氛围+动作分类+时间码节拍绑定

### ✂️ 社区技巧集成（P2 #9）
- 时间码节拍绑定：`[节拍强化, Ns-Ms]` 格式
- 闪黑篇章隔断：`[音效收束, Ns]` 接闪黑转场
- 多样性硬约束：全球面孔/禁止名人/禁止连续同类型
- 多模态分工引用：@标注明确分工角色

### 📝 Phase 0 选题策略（P2 #10）
- 关键词分析+SERP竞品调研+创意方向建议
- 竞品Top3爆款案例分析
- 内容空缺识别
- Phase 0可选，有完整Brief可跳过

### 🔄 相似度去重（P2 #11）
- Phase 4 生成前与家族库5维相似度匹配(品类+风格+原型+种子词+结构)
- 相似度>80%标记可复用，50-80%建议参考调整

### 💰 成本追踪（P3 #15）
- 项目状态JSON新增 cost_tracking 字段
- Phase 3/7 完成后自动汇总API调用数+估算成本

### 📁 市场发布文件（P2 #8）
- 新增 README.md：快速开始+架构亮点+项目结构+效率数据
- 新增 CHANGELOG.md：v2.1→v3.0→v3.1→v3.2→v3.3→v3.4 完整版本历史

---

## v3.3 (2026-05-14) — 功能完备

### 🧪 渐进式复杂度验证（差距C）
- Phase 7 新增4级验证协议：L0(纯主体)→L1(+环境)→L2(+运镜动作)→L3(完整)
- 4条验证策略选择表：全新/复用/高风险/低风险
- 4级失败定位表：每级明确常见原因+修复方向
- 4种成本路径：4次/3次/2次/1次 API调用

### 📚 提示词家族管理（差距F）
- 三维分类体系：场景原型×产品品类×风格标签
- 归档协议：Phase 7完成后自动3步归档
- 复用协议：Phase 4前自动3步检索+替换占位符
- index.json + family.json 模板

---

## v3.2 (2026-05-14) — 流程逻辑修复

- 🔧 Phase 3 @语法隔离：GPT Image 2不认@语法，仅用种子词标签
- 🖼️ 单帧参考图生成：Phase 3新增Step 3.N.5
- 📋 纯文字模式协议：跳过Phase 3时的@引用替代策略
- 🔄 SSCP/CSLV合并冲突检测：Phase 6新增4种合并场景兼容矩阵
- 👁️ 用户反馈驱动重试：替代不可执行的自动诊断
- 📏 ZH字数检查：Phase 5新增⑭ ≤1800字符硬限制

---

## v3.1 (2026-05-14) — 协议完善

- 🔗 Seedance @引用强制规则：Phase 2分配@ImageN编号+映射表
- 🎬 7元素提示词公式：Subject/Action/Environment/Camera/Lighting/Style/Audio
- 🎥 SSCP单镜头连贯性协议：5项强制规则
- 🔍 CSLV跨镜逻辑验证：4项逻辑验证
- Phase 5从10项升级为10+3项核查

---

## v3.0 (2026-05-14) — 体系建立

- 🎯 漂移预警机制：hex色值锚定+不可变属性+identity_reinforcement
- 🔄 帧间一致性传递：PREV_SHOT_ANCHOR链式锚定
- 🛡️ 自动质量闭环：Phase 5自动修复+重检
- 📋 回溯修改协议：Phase依赖图+影响矩阵
- 📁 项目状态JSON：结构化状态管理
- ⚡ 提示词自动3项优化：antislop清洗+contact shadow注入+双重对比验证

---

## v2.1 (2026-05-13) — 橘猫酒馆实战优化

- 格式样本前置确认（Step 3.0.5）
- 动作逻辑推演（Step 3.0.6）
- 创意输入扩展字段（核心场景设定+情绪基调）
- 资产提示词生成（Step 2.5）
- 模板内置自检清单
