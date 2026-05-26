# video-ad-pipeline 全套技能包

> 自动打包时间: 2026-05-26 15:29:11
> 来源: C:\Users\Administrator\.workbuddy\skills\

## 目录结构

\\\
video-ad-pipeline-full/
├── video-ad-pipeline/          # 主技能 (v4.3.1)
├── sub-skills/
│   ├── core/                    # 核心子技能（Pipeline 直接依赖）
│   │   ├── ad-brainstorm-ing/          # Phase 0: 创意孵化
│   │   ├── script-evaluator/           # Phase 0: 剧本评估/631评分/节拍诊断
│   │   ├── ai-video-script/            # Phase 1: AI视频脚本正文生成
│   │   ├── script-to-storyboard/       # Phase 1: 唯一标准分镜表产出者 (v2.5)
│   │   ├── scene-asset-judge/          # Phase 2: 资产拆解引擎 (v4.0)
│   │   ├── storyboard-renderer/        # Phase 3: 分镜参考帧渲染引擎 (v2.0)
│   │   ├── segment-storyboard/         # Phase 4: 桥接技能 (v2.0)
│   │   ├── gpt-image/                  # Phase 3: GPT-Image 辅助
│   │   ├── seedance-director/          # Phase 4: 智能分镜导演 (v6.0)
│   │   ├── scene-logic-judge/          # Phase 5: 画面逻辑判断引擎 (v1.2)
│   │   ├── scene-style-judge/          # Phase 5: 风格遵循检查引擎
│   │   ├── prompt-quality-checklist/   # Phase 5: 提示词质量核查
│   │   └── pipeline-retrospective/     # Phase 6: 复盘分析引擎
│   └── extended/                # 扩展子技能（Seedance 生态圈）
│       ├── seedance2-prompt/           # Seedance 2.0 提示词专家
│       ├── ark-video-storyboard/       # 火山引擎 Ark 视频分镜
│       ├── Seedance-Production-Suite/  # Seedance 生产套件
│       ├── segment-merge-judge/        # 分镜合并判断引擎
│       ├── seedance-assistant/         # Seedance 助手
│       ├── seedance2-storyboard-generator/ # Storyboard 生成器
│       ├── seedance-prompt-director/   # 提示词导演
│       ├── seedance2-cli/              # Seedance CLI 工具
│       └── brainstorming/              # 通用头脑风暴
\\\

## 包含的技能清单

### 主技能
| 技能 | 版本 | 说明 |
|------|:----:|------|
| video-ad-pipeline | v4.3.1 | AI视频广告工业化全链路编排，6个Phase + Style Bible + Duration Buffer |

### 核心子技能 (13个)
| 技能 | 用途 | Phase |
|------|------|:----:|
| ad-brainstorm-ing | 模糊创意孵化 → 结构化剧本框架 | Phase 0 |
| script-evaluator | 剧本大纲生成 + 631评分 + 改稿建议 + 节拍诊断 | Phase 0 |
| ai-video-script | 视频脚本正文生成（不含机器用分镜表） | Phase 1 |
| script-to-storyboard | 唯一标准 13 字段分镜表产出者 | Phase 1 |
| scene-asset-judge | 资产拆解 + 种子词 + 漂移预警 + 7层 Asset Prompt Layers | Phase 2 |
| storyboard-renderer | 分镜参考帧提示词（双子路由：空间参考 + 箭头故事板） | Phase 3 |
| segment-storyboard | 桥接层：Style Bible + 空间参考 + Object Lock 传递 | Phase 4 |
| gpt-image | GPT Image 辅助（纯文本模式/视觉参考模式） | Phase 3 |
| seedance-director | 6 类场景路由 + 5 大注入块 → 双语提示词 | Phase 4 |
| scene-logic-judge | 9 维画面逻辑核查（130分制） | Phase 5 |
| scene-style-judge | STYLE_ADHERENCE 风格遵循检查 8 项 | Phase 5 |
| prompt-quality-checklist | 13 项提示词格式预检 + 扩展项 | Phase 5 |
| pipeline-retrospective | L1统计→L2归因→L3预测→批量应用 | Phase 6 |

### 扩展子技能 (9个)
| 技能 | 说明 |
|------|------|
| seedance2-prompt | Seedance 2.0 提示词生成专家，7 大类模板 |
| ark-video-storyboard | 火山引擎 Ark 视频分镜 + API 生成 |
| Seedance-Production-Suite | Seedance 视频生产套件（2 套核心模板） |
| segment-merge-judge | 分镜合并可行性判断 |
| seedance-assistant | Seedance 2.0 通用助手 |
| seedance2-storyboard-generator | Seedance 2.0 专业故事板生成器 |
| seedance-prompt-director | 电影级分镜导演 |
| seedance2-cli | Seedance CLI 工具 |
| brainstorming | 通用头脑风暴（ad-brainstorm-ing 的基础模块） |

## 安装方式

将本包内容解压到 \~/.workbuddy/skills/\ 目录即可。

WorkBuddy 会自动发现所有技能。手动安装请确保每个技能目录包含 \SKILL.md\ 文件。
