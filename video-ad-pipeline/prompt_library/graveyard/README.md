# Graveyard — 失败提示词归档与复盘

> 本文档是 video-ad-pipeline v3.5 Graveyard 机制的完整规范。
> 所有在 Phase 3/4/7 测试失败的提示词统一归档到此目录，标注失败原因。
> 目的：避免重复踩坑，积累"什么不行"的知识库。

---

## 核心理念

> 💡 **失败和成功一样有价值。** 不知道什么不行 = 每次都在重新发现失败。

MartiniArt 的 `awesome-seedance-2-prompt` 仓库有专门的 `graveyard/` 目录存放失败提示词。
video-ad-pipeline 将此机制内置到工作流中。

---

## Graveyard 目录结构

```
prompt_library/
└── graveyard/
    ├── README.md                    ← 本文件
    ├── continuity-failures/        ← 一致性失败（角色漂移/产品变形）
    │   ├── character-drift-01.md
    │   └── product-size-jump.md
    ├── motion-failures/          ← 运动失败（运镜卡顿/动作不连贯）
    │   ├── camera-stutter.md
    │   └── liquid-physics.md
    ├── multi-action-failures/    ← 多动作压缩失败
    │   └── 4-actions-overcompressed.md
    ├── lighting-failures/        ← 光影失败（光源方向矛盾/阴影异常）
    │   └── shadow-inconsistency.md
    └── reject-reasons.md         ← 失败原因分类统计表
```

---

## 归档触发时机

| 触发点 | 说明 | 归档内容 |
|---------|------|---------|
| Phase 3 生图失败 | GPT Image 2 返回图片质量差/角色变形 | 提示词 + 生成图片路径 + 失败原因 |
| Phase 4 预检 FAIL | 10+4 项核查有 FAIL 且自动修复失败（≥3次重试） | 失败提示词 + FAIL 项 + 修复尝试记录 |
| Phase 7 生成失败 | Seedance 生成视频出现：角色漂移/液体变形/手部扭曲/运镜卡顿 | 提示词 + 生成视频路径 + 用户反馈描述 |
| Phase 7 重试≥3次仍失败 | 达到最大重试次数仍不满意 | 所有尝试过的提示词版本 + 每次结果描述 |

---

## 归档格式模板

每个失败案例存为一个独立 `.md` 文件：

```markdown
# 失败案例：{简短描述}

## 元信息
- 项目：FELIPEGARI 调酒广告
- Phase：7
- 失败日期：2026-05-15
- 失败原因分类：consistency-failure → character-drift

## 提示词（失败版本）
{完整的 7 元素提示词}

## 生成结果描述
- 角色在第3秒开始变脸
- 产品尺寸从第1秒的8cm跳变为不确定大小
- 光源方向矛盾（描述顶光，实际生成侧光）

## 失败原因分析
1. 主体描述不够具体（缺少hex色值锚定）
2. 未在 Subject 段追加 reinforcement_prompt
3. 时长8秒超过建议值（应≤5秒/Shot）

## 修复尝试记录
| 尝试 | 修改内容 | 结果 |
|------|---------|------|
| 1 | 追加hex色值 | 仍有轻微漂移 |
| 2 | 拆分8秒为两个4秒Shot | 成功（案例移至成功库） |
| 3 | 追加 reinforcement_prompt | — |

## 教训（关键）
{一条简洁的可复用教训，下一项目可直接参考}

## 关联成功案例
（如后续修复成功，填入成功案例路径）
```

---

## 失败原因分类体系

| 一级分类 | 二级分类 | 典型现象 |
|---------|---------|---------|
| **consistency-failure** | character-drift | 角色跨镜头变脸/服装变色 |
| | product-size-jump | 产品尺寸跳变（8cm → 不确定） |
| | lighting-shift | 光影跨镜头不一致 |
| **motion-failure** | camera-stutter | 运镜卡顿/不连贯 |
| | liquid-physics | 液体变形/飞溅不自然 |
| | hand-deformation | 手部扭曲/指数量错误 |
| **compression-failure** | multi-action-overcompressed | 4+动作被压缩导致动作跳变 |
| | duration-overload | 时长过长（>15s）导致质量下降 |
| **technical-failure** | @reference-ignored | 上传了参考图但模型忽略（@引用缺失） |
| | prompt-truncated | ZH 提示词超过 1800 字符被截断 |

---

## 从 Graveyard 到成功库

失败案例修复后，迁移路径：

```
graveyard/consistency-failures/character-drift-01.md  （失败版）
    ↓ 修复成功
prompt_library/Atmosphere_酒类_KPOP/v2/cases/FELIPEGARI_修复版.md  （成功版）
    ↓ 提取通用模板
prompt_library/Atmosphere_酒类_KPOP/v2/base_prompt.json  （基础模板更新）
```

> 💡 **规则**：Graveyard 中的案例不删除，只标记 `[RESOLVED]` 并填写关联成功案例路径。
> 目的是保留"踩坑记录"，方便后续项目查阅。

---

## Hooks 自动归档（v3.5 新增）

在 `hooks-system.md` 中新增 `onGenerationFail` Hook：

```
onGenerationFail:
  trigger: Phase 7 生成失败 OR 用户反馈"不满意"且重试≥2次
  action:
    1. 读取当前提示词
    2. 询问用户失败原因（提供分类选择）
    3. 归档到 prompt_library/graveyard/{分类}/{名称}.md
    4. 更新 reject-reasons.md 统计
  fallback: 用户拒绝归档 → 仅本地保存失败提示词文本
```

---

## reject-reasons.md 统计表

定期（每项目结束）更新失败原因统计，找出最高频失败模式：

| 失败原因 | 出现次数 | 占比 | 改进方向 |
|---------|---------|------|---------|
| 角色漂移（缺少 reinforcement） | 5 | 42% | Phase 4 自动追加 reinforcement_prompt |
| 液体变形 | 3 | 25% | 拆分为更短 Shot（≤5s） |
| 手部扭曲 | 2 | 17% | 改为俯拍/侧面视角 |
| @引用缺失 | 1 | 8% | Phase 4 @引用完整性检查（已有） |
| 时长过载（>15s） | 1 | 8% | Phase 6 合并优化（已有） |

> 💡 **数据驱动改进**：当某类失败占比 >30%，在对应 Phase 增加预防性检查。

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.0 | 2026-05-15 | 初始版本，基于 MartiniArt graveyard/ 目录分析 + dexhunter skill 7类常见错误 |
