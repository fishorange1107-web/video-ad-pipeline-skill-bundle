---
name: Seedance-Production-Suite
description: |
  Seedance 2.0 视频生产套件。两套核心模板 + 参数弹药库 + 输出模组。
  模板一（seedance-cinematic-drama）：剧情→电影级分镜，含6种LUT美学+9维度+6铁律。
  模板二（video-prompt-optimizer）：一句话创意→结构化专业提示词，5模块+1900字约束。
  触发词：Seedance分镜、电影写实短剧、视频提示词优化、LUT美学、9维度分镜、
  生理细节、video-prompt-optimizer、cinematic-drama、短剧分镜方案。
agent_created: true
version: "1.0.0"
---

# Seedance Production Suite v1.0

视频生产的"逻辑大脑 + 参数弹药库 + 输出模组"三层架构。

---

## 架构总览

```
Seedance-Production-Suite/
├── Skills/                          ← 逻辑大脑（何时用、怎么用）
│   ├── seedance-cinematic-drama.md  → 剧情→电影级分镜
│   └── video-prompt-optimizer.md    → 创意→结构化提示词
├── References/                      ← 参数弹药库（查表用）
│   ├── aesthetic-luts.md            → 6种电影LUT参数
│   ├── camera-movements.md          → 运镜词库+景别体系
│   └── biological-reactions.md      → 抽象情绪→生理细节
└── Templates/                       ← 输出模组（填空用）
    └── shot-template.md             → 9维度分镜模板
```

---

## 路由决策

用户的输入决定走哪条路径：

```
用户输入是什么？
  ├─ 一段剧情/故事/对白/情绪描述 → Skills/seedance-cinematic-drama.md
  ├─ 一句话创意/关键词/粗糙描述  → Skills/video-prompt-optimizer.md
  ├─ 问 LUT 怎么选/色温参数      → References/aesthetic-luts.md
  ├─ 问 运镜/景别/镜头语言       → References/camera-movements.md
  ├─ 问 "怎么写伤心/紧张"         → References/biological-reactions.md
  └─ 需要填空模板                 → Templates/shot-template.md
```

---

## 快速调用

```markdown
# 模板一：电影写实短剧分镜
加载 Skills/seedance-cinematic-drama.md → 按情绪弧切镜 → 选LUT → 填9维度 → 编译提示词

# 模板二：视频提示词优化
加载 Skills/video-prompt-optimizer.md → 5模块补齐 → 1900字约束 → 输出结构化提示词
```

---

## 与其他技能的关系

| 本套件 | 已有技能 | 关系 |
|--------|---------|------|
| seedance-cinematic-drama | seedance-director v5.1 | 互补：director管A-F场景路由，cinematic-drama管电影叙事+LUT美学 |
| video-prompt-optimizer | seedance2-prompt v1.0 | 互补：seedance2-prompt管7类模板，optimizer管结构化补齐+字数约束 |
| 本套件全部 | seedance-assistant | 上层路由：assistant判断任务类型后，可分发到本套件的对应模块 |

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.0 | 2026-05-19 | 初始框架：2 Skills + 3 References + 1 Template |
