---
name: pipeline-retrospective
description: "Video-ad-pipeline Phase 6 复盘分析引擎。读取所有项目状态JSON，执行L1统计/L2归因/L3预测三级分析，输出结构化改进报告，支持用户勾选后批量应用到 SKILL.md、phase文档、config.json、子技能。作为 video-ad-pipeline 的收尾阶段自动调用，也可手动独立触发。触发词：复盘、回顾、流程分析、改进建议、pipeline复盘、流程优化、项目回顾。"
version: "1.2"
author: "awa"
agent_created: true
triggers:
  - "复盘"
  - "回顾"
  - "流程分析"
  - "改进建议"
  - "pipeline复盘"
  - "流程优化"
  - "项目回顾"
  - "跑个复盘"
  - "分析一下流程"
---
# Pipeline Retrospective — 跨项目复盘分析引擎

> 在 video-ad-pipeline 跑完一个或多个项目后，系统性地审视流程质量，发现问题模式，输出可一键应用的改进方案。
>
> **在 Pipeline 中的位置：Phase 6（收尾复盘）** — Phase 5 交付提示词包后自动或手动触发。

## Setup

首次使用时读取 `config.json`。若不存在则创建默认配置。

配置项：
- `project_state_globs`: 项目状态 JSON 的搜索路径（支持 glob）
- `pipeline_skill_path`: video-ad-pipeline 技能路径
- `sub_skill_paths`: 子技能路径映射

---

## 能力边界

| ✅ 本skill做 | ❌ 本skill不做 |
|-------------|---------------|
| 读取所有项目状态 JSON 做跨项目分析 | 修 pipeline 执行逻辑（那是日常迭代） |
| 对照 Gotchas 识别反复触发的问题模式 | 评估单个提示词质量（那是 Phase 5 的活） |
| 输出结构化改进报告 + 可勾选应用 | 替代 darwin-skill 的技能质量评估 |
| 批量修改 SKILL.md / phase 文档 / config / 子技能 | 自动跑 pipeline（那是 pipeline 自己的活） |

---

## 三级分析体系

```
L1 统计 — 发生了什么
  ↓ 自动进入
L2 归因 — 为什么会发生
  ↓ 自动进入
L3 预测 — 下次会发生什么
  ↓
输出报告 → 用户勾选 → 批量应用
```

> ⚠️ **L1-L3分析体系较复杂。** 需依次完成L1统计→L2归因→L3预测三级分析，新手容易遗漏其中一级。
> 🔧 **自动分析工具待开发：** 提供L1-L3分析检查清单（含每级分析要点+常见错误），或开发自动分析工具（读取项目状态JSON自动执行L1-L3分析）。

### L1 统计

对每个项目状态 JSON，提取：

| 维度 | 数据来源 | 输出 |
|------|---------|------|
| 各 Phase 迭代次数 | `phases.{N}.iterations` | 项目×Phase 矩阵表 |
| 子技能 6 维评分 | `quality.skill_scores` | 各技能得分雷达 |
| 总耗时估算 | `phases.{N}.completed_at` 差值 | 时间分布 |
| 项目品类/风格 | `config.json` → brand/product | 品类标签 |

### L2 归因

对照 video-ad-pipeline SKILL.md Gotchas 进行模式匹配，详见 `references/analysis-rules.md`。

核心归因逻辑：
- 某 Phase 迭代次数异常 → 匹配对应 Gotchas → 判断是否触发 → 统计触发频率
- 跨项目对比同品类 → 发现品类级问题模式
- 子技能 6 维评分中某维度持续低 → 定位该技能的薄弱环节

### L3 预测

基于 L2 发现的模式，对新品类/新风格项目预判风险：

- 品类相似度匹配 → 预测瓶颈 Phase
- 风格相似度匹配 → 预测触发的 Gotcha
- 配置缺漏检测 → 建议 config.json 调整

---

## 执行流程

### Step 0 — 数据采集

1. 按 `project_state_globs` 搜索所有 `*_项目状态.json`
2. 同时读取 video-ad-pipeline 的 `SKILL.md`（提取 Gotchas 列表）和 `config.json`
3. 读取各项目的 `config.json`（提取品类/风格/时长等信息）
4. 生成项目清单并展示

```
找到 N 个项目：

| # | 项目名 | 品牌 | 品类 | Pipeline版本 | 完成Phase数 | 最后运行 |
|---|--------|------|------|:--:|:--:|------|
| 1 | FELIPEGARI | Lovelyred GIN | 酒类 | v3.9 | 5/5 | 2026-05-14 |
| 2 | 橘猫酒馆 | 橘猫酒馆 | 酒类 | v3.1 | 5/5 | 2026-04-20 |
| 3 | 酒厂质检 | 调酒工厂 | 质检 | v3.9 | 4/5 | 2026-05-12 |
```

### Step 1 — L1 统计

对每个项目，读取 `phases` 和 `quality.skill_scores`，输出：

```
## L1 统计报告

### Phase 迭代矩阵
| 项目 | P0 | P1 | P2 | P3 | P4 | P5 |
|------|:--:|:--:|:--:|:--:|:--:|:--:|
| FELIPEGARI | 1 | 2 | 1 | 3 | 2 | 1 |
| 橘猫酒馆 | 1 | 2 | 1 | 2 | 3 | 2 |
| 酒厂质检 | 1 | 1 | 1 | 2 | 2 | N/A |

### 高迭代 Phase 标记
| Phase | 平均迭代 | 超标项目 | 可能原因 |
|-------|:--:|------|------|
| P3 | 2.3 | FELIPEGARI(3) | 格式样本确认问题 |
| P4 | 2.3 | 橘猫酒馆(3) | 一镜到底衔接词 |

### 子技能 6 维评分
| 技能 | 完整性 | 可执行性 | 一致性 | API效率 | 修复率 | 复用率 |
|------|:--:|:--:|:--:|:--:|:--:|:--:|
| seedance-director | 4.2 | 3.8 | 3.5 | N/A | 4.0 | 4.5 |
| scene-asset-judge | 4.5 | 4.0 | 4.2 | N/A | 4.5 | 3.0 |
```

### Step 2 — L2 归因

加载 `references/analysis-rules.md` 中的归因规则，逐个匹配问题模式：

```
## L2 归因报告

### 已确认的问题模式

| # | 模式 | 触发项目 | 频率 | 关联 Gotcha | 严重度 |
|---|------|---------|:--:|------|:--:|
| 1 | Phase 3 格式样本跳过后批量输出 | FELIPEGARI | 1/3 | Phase 3 Gotcha #1 | ⛔ |
| 2 | Phase 4 跳过家族库检索 | FELIPEGARI, 橘猫酒馆 | 2/3 | Phase 4 Gotcha #1 | ⛔ |
| 3 | Phase 4 一镜到底使用切字衔接词 | 橘猫酒馆 | 1/3 | Phase 4 Gotcha #1 | ⛔ |
| 4 | 利口酒品类 Phase 4 场景→模板匹配遗漏 | FELIPEGARI | 1/2酒类 | Phase 4 Gotcha #3 | ⚠️ |

### 跨品类洞察
- 酒类项目：Phase 4 平均迭代 2.5 次，高于质检类 2.0 次
- 首次新品类：Phase 0 竞品分析不充分 → Phase 4 返工风险 +40%
```

### Step 3 — L3 预测

基于历史模式，预测未来风险：

```
## L3 预测报告

### 如果下一个项目是...

| 场景 | 预测瓶颈 Phase | 可能触发的 Gotcha | 预防建议 |
|------|:--:|------|------|
| 同品类（酒类） | P4 (65%) | 家族库跳过 (80%) / 模板匹配遗漏 (50%) | 在 P4 Step 4.0 强制执行家族库检索 |
| 新品类首次 | P0 (60%), P3 (70%) | 竞品分析不足 / 格式样本跳批 | Phase 0 前置确认清单增加品类研究 |
| 质检类 | P4 (40%) | 跨功能区摇镜 (70%) | 在 Phase 4 Gotcha 增加质检场景专项警告 |

### 建议的预防性调整
1. config.json: 酒类项目默认 `style_preference` 应预设 KPOP/氛围类
2. SKILL.md Phase 4 Gotcha：补充利口酒品类"液体描述"专项警告
3. SKILL.md Phase 3 Gotcha：增加"酒瓶标签细节"箭头标注规范
```

### Step 3.5 — Gotchas 清理建议（v4.0-rc 新增）

读取主技能 `video-ad-pipeline/SKILL.md` 中的「Gotchas 生命周期」表，输出清理建议：

```
## Gotchas 清理建议

### 建议保留（仍可能触发）
| # | Gotcha | 状态 | 最近触发 |
|---|--------|:--:|:--:|
| 1 | Phase 0 竞品分析不充分 | active | v3.21 |
| ... | ... | ... | ... |

### 建议复核（标记为 fixed，需确认是否真的不会再触发）
| # | Gotcha | 状态 | 确认问题 |
|---|--------|:--:|------|
| 8 | 运镜可行性未校验 | fixed | v4.0 将铁律3前置到 G1-9~11，确认覆盖完整 |
| 24 | Phase 5 BLOCK 后盲目返工 | fixed | v4.0 回滚影响矩阵已写入 SKILL.md |

### 建议清理（标记为 obsolete，连续3版本未触发）
| # | Gotcha | 状态 | 说明 |
|---|--------|:--:|------|
（当前无 obsolete 项）

> ⚠️ **自动清理操作由用户手动执行**。pipeline-retrospective 只输出建议，不做自动删除。
> 清理操作：在 video-ad-pipeline/SKILL.md 的 Gotchas 节中删除对应条目，在 Gotchas 生命周期表中将状态更新为 `deleted (v4.X)`。
```

---

### Step 4 — 用户勾选

整合 L1/L2/L3 的所有改进建议，以可勾选清单展示：

```
## 改进建议清单

勾选要应用的项（回复编号，多个用空格分隔，如 "1 2 5"）

### ⛔ 紧急（阻止性模式）

| # | 目标文件 | 改进内容 | 建议来源 |
|---|---------|---------|------|
| 1 | SKILL.md → Phase 4 Gotcha | 新增"酒类项目 Phase 4 前必须检查家族库"强制规则 | L2 #2 |
| 2 | SKILL.md → Phase 3 Gotcha | 格式样本确认改为硬阻断（未确认不继续） | L2 #1 |

### ⚠️ 重要（高频模式）

| # | 目标文件 | 改进内容 | 建议来源 |
|---|---------|---------|------|
| 3 | config.json | 新增 `category_presets.酒类.style_preference = "KPOP/氛围"` | L3 #1 |
| 4 | references/phases/phase4-视频提示词.md | Step 4.0 增加"家族库检索确认"子步骤 | L2 #2 |
| 5 | seedance-director SKILL.md | 利口酒/液体品类模板增加 MOOD 字段 | L2 #4 |

### ℹ️ 建议（优化型）

| # | 目标文件 | 改进内容 | 建议来源 |
|---|---------|---------|------|
| 6 | references/phases/phase0-选题策略.md | 增加新品类竞品分析最小检查清单 | L3 #2 |
| 7 | config.json | `duration` 默认值从 12→15（适配酒类广告节奏） | L1 |
```

### Step 5 — 批量应用

用户回复编号后：

1. 按编号顺序逐个执行修改
2. 每改完一个文件，输出修改前后 diff
3. 全部完成后输出修改摘要

```
## 应用结果

| # | 目标文件 | 状态 |
|---|---------|:--:|
| 1 | SKILL.md → Phase 4 Gotcha | ✅ 已追加 |
| 2 | SKILL.md → Phase 3 Gotcha | ✅ 已硬阻断化 |
| 3 | config.json | ✅ 已新增 category_presets |
| 4 | phase4-视频提示词.md | ✅ Step 4.0 已增加子步骤 |
| 5 | seedance-director SKILL.md | ✅ MOOD字段已补充 |
```

> ⚠️ **改进建议批量应用较复杂。** 需依次完成L1统计→L2归因→L3预测→用户勾选→批量应用，新手容易遗漏其中一步。
> 🔧 **自动应用工具待开发：** 提供批量应用检查清单（含每步要点+常见错误），或开发自动应用工具（根据用户勾选自动执行批量修改）。

---

## Gotchas

- **项目状态 JSON 可能缺失字段**：旧项目（v3.4 之前）可能没有 `quality.skill_scores` 或 `iterations`。缺失时标记为 "N/A"，不阻塞后续分析。
- **跨项目对比的前提是品类标签一致**：如果项目 `config.json` 的 `brand`/`product` 字段不规范（如 "调酒视频" vs "酒类"），L2 跨品类对比可能不准确。首次运行时提示用户确认品类归类。
- **L3 预测基于有限样本**：项目数 < 3 时，L3 预测准确度大幅下降。此时降级为"基于已知风险的提示"而非量化预测。
- **修改子技能 SKILL.md 有风险**：子技能可能被其他 pipeline 共用。修改前展示影响范围，用户二次确认。

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.2 | 2026-05-23 | ★P2：Step 3.5 Gotchas 清理建议（读取主技能 Gotchas 生命周期表，输出保留/复核/清理建议） |
| v1.1 | 2026-05 | L1统计+L2归因+L3预测三级分析 |

---

## Metrics

每次复盘完成后追加：
```
{timestamp}, {project_count}, {patterns_found}, {suggestions_generated}, {suggestions_applied}
```

---

## 配套文件索引

| 文件 | 内容 | 何时加载 |
|------|------|---------|
| `references/analysis-rules.md` | L2 归因规则 + L3 预测规则 | Step 2-3 执行时 |
| `references/report-template.md` | 完整报告输出模板 | 不确定格式时参考 |
| `config.json` | 搜索路径 + 技能路径映射 | 每次运行时 |
