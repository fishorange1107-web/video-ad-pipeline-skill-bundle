# 参考速查表

> video-ad-pipeline v4.2.5 配套参考文档 | L3 按需加载

---

## 全链路 Phase 总览

| Phase | 名称 | 子技能 | 产出 |
|:-----:|------|--------|------|
| 0 | 创意孵化+选题评估 | ad-brainstorm-ing → script-evaluator | `p0_strategy.json` |
| 1 | 脚本+分镜+镜头规划 | ai-video-script → script-to-storyboard + 镜头语言规划 | `p1_script.md` |
| 2 | 资产拆解 | scene-asset-judge + G2 15项门禁 | `p2_assets.json` (+ 可选 `p2_asset_prompts.md`) |
| 3 | 分镜参考帧 | storyboard-renderer (+ gpt-image 可选) | `p3_storyboard.json` |
| 4 | 视频提示词 | segment-storyboard → seedance-director | `p4_prompts.json` |
| 5 | 质量验证 | scene-logic-judge → prompt-quality-checklist | `p5_quality_report.md` |
| 6 | 复盘优化 | pipeline-retrospective | `p6_retrospective.md` |

---

## 光线方向速查

| 时段 | 光线特征 | 色温 | 适合氛围 |
|------|---------|------|---------|
| 黎明 | 柔和金色，长影 | 暖 | 希望、新开始 |
| 早晨 | 明亮清新 | 中性 | 活力、清醒 |
| 正午 | 强烈直射，短影 | 中性偏冷 | 高能量、紧张 |
| 下午 | 温暖柔和 | 暖 | 轻松、日常 |
| 黄昏 | 金橙色，长影 | 暖 | 浪漫、怀旧 |
| 傍晚 | 蓝紫色调 | 冷 | 神秘、过渡 |
| 夜晚 | 人造光源 | 混合 | 多种可能 |
| 室内棚拍 | 可控 | 按需 | 产品/广告 |

---

## 运镜术语速查

| 缩写 | 英文 | 中文 | 典型用途 |
|------|------|------|---------|
| ECU | Extreme Close-Up | 极特写 | 眼睛/嘴唇/细节 |
| CU | Close-Up | 特写 | 面部表情/产品 |
| MCU | Medium Close-Up | 近景 | 头肩/半身 |
| MS | Medium Shot | 中景 | 腰部以上 |
| MLS | Medium Long Shot | 中远景 | 膝盖以上 |
| LS | Long Shot | 全景 | 全身+环境 |
| ELS | Extreme Long Shot | 远景 | 大环境交代 |

| 运镜 | 英文 | 说明 |
|------|------|------|
| 推 | push-in / dolly-in | 镜头向主体靠近 |
| 拉 | pull-back / dolly-out | 镜头远离主体 |
| 摇 | pan | 水平旋转 |
| 移 | tracking | 平行移动 |
| 跟拍 | follow | 跟随主体移动 |
| 升/降 | crane up/down | 垂直移动 |
| 变焦拉焦 | rack focus | 焦点从A换到B |
| 手持 | handheld | 模拟手持晃动 |
| 固定 | static / locked-off | 完全不动 |
| 俯拍 | overhead / bird's-eye | 正上方垂直向下 |

---

## 种子词注入规则

| 种子词类型 | 前缀 | 示例 | 何时需要 |
|-----------|------|------|---------|
| 角色 | `[CHAR:NAME]` | `[CHAR:MANGO] chubby orange tabby cat...` | 该镜出现角色时 |
| 场景 | `[SCENE:NAME]` | `[SCENE:TAVERN] small cozy tavern...` | 始终 |
| 光线 | `[LIGHT:NAME]` | `[LIGHT:TAVERN_WARM] top-down amber 2700K...` | 全程，光线有变化时单独标注 |
| 产品 | `[PRODUCT:NAME]` | `[PRODUCT:BLUE_GIN] small blue glass bottle...` | 产品出镜时 |
| 道具 | `[PROP:NAME]` | `[PROP:BAR_TOOLS] crystal glass, ice cubes...` | 特定道具出现时 |

### 种子词格式规范

- 角色种子词必须含：性别+体型+发型/毛色+最显著面部特征+服装+`consistent character, maintaining identity across all shots`
- 场景种子词必须含：空间类型+时间+光线+关键道具+`consistent environment`
- 产品种子词必须含：外观+尺寸+标签+`consistent product appearance`

---

## Skill 调用顺序速查（v4.2.5）

| Phase | 调用Skill | 必需 | 需API | 并行 |
|-------|----------|------|-------|------|
| 0 | ad-brainstorm-ing（模糊创意时） → script-evaluator（可选）+ 节拍诊断 | 可选 | ❌ | ❌ |
| 1 | ai-video-script → script-to-storyboard → 镜头语言规划（内置） | ✅ | ❌ | ❌ |
| 2 | scene-asset-judge → 资产参考图提示词（内置） | ✅ | ❌ | ❌ |
| 3 | storyboard-renderer / gpt-image（仅视觉参考模式） | ✅(渲染器) / 可选(gpt-image) | ❌(纯文本) / ✅(视觉参考) | ❌ |
| 4 | segment-storyboard → seedance-director | ✅ | ❌ | ✅ SubAgent |
| 5 | scene-logic-judge → prompt-quality-checklist | ✅ | ❌ | ❌ |
| 6 | pipeline-retrospective | 可选 | ❌ | ❌ |

**纯文本模式（默认）**：Phase 0-6 全部无需 API key。gpt-image 仅作提示词格式参考。
**视觉参考模式（可选）**：Phase 3 需要 OPENAI_API_KEY。

---

## 输出文件规范（v4.2 项目总线）

```
{project_root}/
├── project_index.json         # 轻量索引（Phase 状态 + 文件路径）
├── p0_strategy.json          # Phase 0 输出
├── p1_script.md              # Phase 1 输出（剧本）
├── p2_assets.json            # Phase 2 输出（资产）
├── p3_storyboard.json        # Phase 3 输出（分镜数据，机器读）
├── p3_storyboard_full.md     # Phase 3 输出（22列全息分镜总表）
├── p4_prompts.json           # Phase 4 输出（视频提示词包）
├── p5_quality_report.md      # Phase 5 输出（质量报告）
└── p6_retrospective.md       # Phase 6 输出（复盘报告）
```

---

## 分镜箭头规范速查

| 箭头类型 | 颜色 | 渲染位置 | 表示方式 |
|---------|:---:|:--------:|---------|
| 主体/物体运动 | 🔵蓝 | VISUAL 区图面上 | 自然语言描述 |
| 镜头运动 | 🟢绿 | info strip 文字区 | emoji ⬆️⬇️➡️ |
| 视线/焦点 | 🟡黄 | info strip 文字区 | emoji ⤳ |
| 关键动作 | 🟠橙 | info strip 文字区 | 简短文字 |

---

## G5 质量门禁阈值速查

| 步骤 | 工具 | 评分制 | PASS | WARN | BLOCK |
|:----:|------|:-----:|:----:|:----:|:----:|
| 5.1 | scene-logic-judge | 130 分制 (9维) | ≥115 | 80-114 | <80 |
| 5.2 | prompt-quality-checklist | 13 项核查 | ⛔全通 | ⚠️可选 | ⛔未通 |

---

## 常见问题

### Q: 可以跳过 Phase 0 吗？
A: 可以。用户有完整创意Brief时直接从 Phase 1 开始。首次新品类/新风格建议走 Phase 0。

### Q: 可以跳过 Phase 3 吗？
A: 可以。没有参考帧时，Phase 4 提示词中用种子词标签代替 @文件路径。Phase 2 末尾判断为纯文字模式即可跳过。

### Q: Phase 4 何时用并行模式？
A: ≥5组时自动 SubAgent 并行。≤4组逐组确认（交互更精细）。

### Q: Phase 5 BLOCK 后发现根因不在 Phase 4 怎么办？
A: 查阅 `references/protocols/retrospective-modification.md` 中的「Phase 5 BLOCK 回滚影响矩阵」定位根因 Phase，避免在错误位置修复导致无限循环。

### Q: Phase 6 复盘什么时候跑？
A: 单项目完成后跑快速复盘（L1+L2），积累 3 个以上项目后跑跨项目深度复盘（L1+L2+L3）。也可以手动随时触发"复盘"命令。

### Q: 想用 Kling/Runway 而非 Seedance？
A: Phase 0-5 与平台无关，提示词格式需适配。
