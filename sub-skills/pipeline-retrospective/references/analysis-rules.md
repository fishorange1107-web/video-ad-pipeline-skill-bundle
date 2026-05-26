# 分析规则库

> L2 归因规则 + L3 预测规则。在复盘 Step 2-3 时加载。

---

## L2 归因规则

### 规则格式

每条规则 = 触发条件 → 匹配的 Gotcha → 严重度 → 建议修改目标

### 通用规则（所有项目）

| # | 触发条件 | 匹配 Gotcha | 严重度 | 数据来源 |
|---|---------|------------|:--:|------|
| G1 | Phase 0 竞品分析未执行或不足 | Phase 0 Gotcha #1 | ⚠️ | `phases.0` 缺失或 `竞品分析` key 为空 |
| G2 | Phase 0 剧本评分 < 70 但继续执行 | Phase 0 Gotcha #2 | ⛔ | `quality.skill_scores.script-evaluator.score < 70` |
| G3 | Phase 0 无节拍诊断记录 | Phase 0 Gotcha #3 | ⚠️ | `phases.0.beat_diagnosis` 缺失 |
| G4 | Phase 1 核心场景/情绪未确认 | Phase 1 Gotcha #1 | ⛔ | `phases.1.core_scene_confirmed != true` |
| G5 | Phase 1 分镜表无情绪值标注 | Phase 1 Gotcha #2 | ⚠️ | `phases.1.emotion_marked != true` |
| G6 | Phase 2 @引用映射表缺失或不完整 | Phase 2 Gotcha #1 | ⛔ | `phases.2.at_mapping` 缺失或条目 < 预期数 |
| G7 | Phase 3 格式样本未确认 | Phase 3 Gotcha #1 | ⛔ | `phases.3.format_sample_confirmed != true` |
| G8 | Phase 3 箭头标注不规范 | Phase 3 Gotcha #2 | ⚠️ | `phases.3.arrow_spec_compliant != true` |
| G9 | Phase 4 家族库检索未执行 | Phase 4 Gotcha #1 | ⛔ | `phases.4.family_search_done != true` |
| G10 | Phase 4 一镜到底使用了"切"字 | Phase 4 Gotcha #1 (衔接词) | ⛔ | `phases.4.cut_word_detected == true` |
| G11 | Phase 4 跨功能区摇镜 | Phase 4 Gotcha #2 | ⛔ | `phases.4.cross_zone_pan_detected == true` |
| G12 | Phase 4 场景→模板匹配未执行 | Phase 4 Gotcha #3 | ⛔ | `phases.4.template_matched != true` |
| G13 | Phase 5 修复后未重检 | Phase 5 Gotcha #1 | ⚠️ | `phases.5.recheck_after_fix != true` |

### Phase 迭代异常规则

| # | 触发条件 | 诊断方向 | 严重度 |
|---|---------|---------|:--:|
| I1 | Phase N 迭代 ≥ 3 次 | 对照该 Phase 的 Gotchas，逐条排查 | ⚠️ |
| I2 | Phase N 所有项目平均迭代 > 2.0 | 该 Phase 流程需要结构性优化 | ⛔ |
| I3 | Phase 4 酒类项目迭代 > 非酒类 | 品类级瓶颈，需专项模板 | ⚠️ |

### 子技能 6 维低分规则

| # | 触发条件 | 诊断方向 | 严重度 |
|---|---------|---------|:--:|
| S1 | 某技能"完整性"均分 < 3.5 | 该技能输出缺少关键字段 | ⛔ |
| S2 | 某技能"一致性"均分 < 3.5 | 跨镜/跨段输出不稳定 | ⚠️ |
| S3 | 某技能"复用率"均分 < 2.5 | 家族库未被有效利用 | ⚠️ |
| S4 | 两个技能"可执行性"同时 < 3.0 | Phase 间数据传递可能有问题 | ⚠️ |

### 跨项目模式规则

| # | 触发条件 | 识别模式 | 严重度 |
|---|---------|---------|:--:|
| C1 | 同品类 ≥ 2 个项目触发同一 Gotcha | 品类级缺陷，需要为该品类增加专项 Gotcha | ⛔ |
| C2 | 同 Phase 在所有项目中迭代数均 > 1 | 该 Phase 的默认流程有改进空间 | ⚠️ |
| C3 | 同子技能在所有项目中某维度均 < 4.0 | 该子技能需要升级或替换 | ⚠️ |
| C4 | 新品类首项目 Phase 0 迭代 > 同类品平均 | Phase 0 缺少新品类引导 | ⚠️ |

---

## L3 预测规则

### 品类相似度预测

| # | 新项目特征 | 相似历史项目 | 预测 |
|---|-----------|------------|------|
| P1 | 品类匹配已有类别 | 同品类所有项目 | 瓶颈 Phase = 该品类历史上迭代最多的 Phase |
| P2 | 品类不匹配任何已有类别 | 所有项目 | 瓶颈 Phase = Phase 3 (格式样本) + Phase 4 (新品类无家族库) |
| P3 | 品类匹配但风格不同 | 同品类不同风格项目 | Gotcha 复用，但风格相关 Gotcha 降权 |

### Gotcha 触发概率预测

| # | 条件 | 预测 | 置信度 |
|---|------|------|:--:|
| G-预测1 | 家族库中无该项目品类/风格记录 | 100% 触发 Phase 4 Gotcha #1 | 高 |
| G-预测2 | config 中 `style_preference` 非标准枚举值 | 60% 触发 Phase 4 模板匹配遗漏 | 中 |
| G-预测3 | `duration` > 15s | 70% 触发 Phase 4 分段不足问题 | 中 |
| G-预测4 | 无产品参考图 | 90% 触发 Phase 3 描述与实际不符 | 高 |

### 预防建议生成规则

| # | 预测风险 | 建议类型 | 目标文件 |
|---|---------|---------|------|
| 建议1 | 新品类首项目 Phase 0 不足 | 在 Phase 0 可选流程中增加品类研究步骤 | `references/phases/phase0-选题策略.md` |
| 建议2 | 特定品类反复触发某 Gotcha | 在该 Phase Gotcha 增加品类专项条目 | `SKILL.md` → Gotchas |
| 建议3 | config 缺省值不适配当前品类 | 新增 `category_presets` 配置字段 | `config.json` |
| 建议4 | 子技能对某品类适配不足 | 建议升级该子技能或增加品类模板 | 对应子技能 `SKILL.md` |
