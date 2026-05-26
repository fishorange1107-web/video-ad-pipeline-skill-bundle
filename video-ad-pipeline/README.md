# Video Ad Pipeline — AI视频广告工业化全链路

> 从模糊创意/产品概念到高质量视频提示词包与复盘闭环，Phase 0-6 全链路编排技能。
> 11+ 个子技能串联，SubAgent 隔离执行。

[![Version](https://img.shields.io/badge/version-4.2.5-blue)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Last Updated](https://img.shields.io/badge/updated-2026--05--24-orange)](changelog.md)

---

## 🎯 一句话

**输入产品信息和风格偏好 → 创意孵化/选题/脚本/资产/分镜/提示词/质检/复盘 → 输出可用于Seedance等平台的视频提示词包。**

---

## ✨ 核心能力

| 能力 | 说明 |
|------|------|
| 🧠 **创意孵化+选题策略** | Phase 0 模糊创意孵化、竞品分析、关键词、创意方向建议 |
| 📝 **脚本生成** | Phase 1 创意脚本→标准分镜表（13字段） |
| 🎨 **资产拆解** | Phase 2 角色/场景/产品/道具种子词+@引用映射+家族检索 |
| 🖼️ **分镜参考帧** | Phase 3 GPT Image 2多面板分镜图+单帧参考图 |
| 🎬 **视频提示词** | Phase 4 7元素公式+SSCP/CSLV+SubAgent并行批量生成 |
| ✅ **质量验证** | Phase 5 画面逻辑核查+提示词格式预检+修复后重检 |
| 🔁 **复盘优化** | Phase 6 L1统计+L2归因+L3预测+用户勾选批量应用 |

---

## 🏗️ 架构亮点

### v4.2.5 最新特性
- 🧩 **SubAgent 隔离架构**：Phase 0-5 在独立 SubAgent 执行，project_index.json 文件总线，上下文永不溢出
- ⚡ **detailed/rapid 双模式**：细致开发全量验证 / 快速开发跳过建议项，4s vs 8s 段长下限
- 🎯 **G2 门禁整合**：4 个废弃子技能逻辑吸收为 15 项 G2 门禁，减少外部依赖
- 🔄 **Phase 编号归一**：原 .5 后缀清除，统一为 Phase 0-6 全链路
- 📊 **pipeline-retrospective 复盘闭环**：L1 统计 → L2 归因 → L3 预测 → 批量应用
- 🛡️ **Gotchas 生命周期管理**：连续 3 版本未触发自动标记 obsolete

### 历史版本亮点
- v4.2：SubAgent 隔离架构、project_index.json 文件总线
- v4.1：detailed/rapid 双开发模式
- v4.2.5：Asset-A 数据契约 + Asset-B 五类资产参考图模板 + Asset-C 动作方法论全链路接入
- v4.0：G2 门禁系统（14项，v4.2.5+ 扩展至 15 项）、Gotchas 生命周期管理
- v3.22：Phase 编号归一、gpt-image 双模式、schema/config 拆分
- v3.19：Phase 2 资产重构（action_poses + shot_angles）
- v3.17：19构图+11运镜+6景深镜头语言规划器
- v3.12：Phase 6 复盘闭环（pipeline-retrospective L1+L2+L3）
- v3.5：12大场景模板、角色一致性、Graveyard 归档
- v3.4：模块化拆分、SubAgent 并行、Hooks 自动化
- v3.3：渐进式复杂度验证、提示词家族管理
- v3.0：漂移预警+hex色值、帧间一致性传递、自动质量闭环

---

## 🚀 快速开始

### 前置条件
- 安装 WorkBuddy / Claude Code
- 安装本skill到 `~/.workbuddy/skills/video-ad-pipeline/`
- （可选）OPENAI_API_KEY — 仅 Phase 3 视觉参考模式需要，纯文本模式无需
- （可选）目标视频平台账号/API key（主流水线不直接执行视频生成）

### 典型用法

```
# 从零开始
"帮我做一个FELIPEGARI迷你蓝金酒的调酒广告"

# 从中间阶段继续
"我已有脚本，帮我拆解资产"
"我已有提示词，帮我检查质量"
"我已有提示词，帮我检查质量"
"跑个复盘，看看流程哪里能优化"
```

---

## 📖 全链路流程

```
Phase 0: 选题+创意 → ad-brainstorm-ing + script-evaluator
Phase 1: 脚本生成 → ai-video-script + script-to-storyboard + 镜头语言规划
Phase 2: 资产拆解 → scene-asset-judge + G2 15项门禁
Phase 3: 参考帧   → storyboard-renderer + scene-logic-judge预检
Phase 4: 提示词   → segment-storyboard + seedance-director [SubAgent并行]
Phase 5: 质量验证 → scene-logic-judge + prompt-quality-checklist
Phase 6: 复盘优化 → pipeline-retrospective (L1+L2+L3)
```

---

## 📁 项目结构

```
video-ad-pipeline/
├── SKILL.md                          ← 主入口
├── README.md                         ← 本文件
├── changelog.md                      ← 版本历史
├── TODO.md                           ← 待开发项追踪
├── config.json                       ← 运行时配置
├── schemas/                          ← JSON Schema
│   └── phase3-schema.json
├── docs/                             ← 补充文档
│   └── 03_项目状态文件Schema.md
├── references/
│   ├── phases/                       ← Phase 0-6 详细文档
│   │   ├── phase0-选题策略.md
│   │   ├── phase1-创意脚本.md
│   │   ├── phase2-资产拆解.md
│   │   ├── phase3-分镜参考帧.md
│   │   ├── phase4-视频提示词.md
│   │   ├── phase5-质量预检.md
│   │   └── phase6-复盘优化.md
│   ├── protocols/                    ← 协议详细文档
│   │   ├── sscp-cslv.md
│   │   ├── hooks-system.md
│   │   └── retrospective-modification.md
│   ├── resources/                    ← 资源库
│   │   ├── camera-presets.md
│   │   ├── lighting-presets.md
│   │   ├── audio-presets.md
│   │   └── style-quality-modifiers.md
│   ├── subagent-specs.md
│   ├── quick-reference.md
│   ├── family-management.md
│   ├── project-management.md
│   └── project_index.template.json
├── templates/
│   ├── pipeline-templates.md
│   ├── storyboard-prompt-schema.json
│   └── segment-prompt-schema.json
├── prompt_library/
│   ├── _shared/
│   │   └── antislop-words.md
│   └── graveyard/                    ← 已废弃的提示库
└── examples/
    └── mango-tavern.md
```

---

## 🎓 适用场景

- 🍸 **产品广告**：酒类/美妆/食品/3C产品的AI视频广告
- 🎬 **社交媒体**：抖音/小红书/B站短视频内容创作
- 🏭 **批量生产**：模板化多产品变体批量生成
- 🎨 **创意探索**：Phase 0帮助确定最佳创意方向

---

## ⚡ 效率数据

| 场景 | 传统方式 | 本skill | 提升 |
|------|---------|---------|------|
| 调酒广告(30s) | 2-3天 | 2-3小时 (v3.4 基准) | ~8x |
| 竞品分析+选题 | 半天 | 10分钟 | ~24x |
| 提示词批量优化 | 逐条手动 | SubAgent并行 | ~5x |
| 质量预检修复 | 人工逐条 | 自动15项+修复 | ~10x |

---

## 📝 License

MIT
