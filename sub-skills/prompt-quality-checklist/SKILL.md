---
name: prompt-quality-checklist
version: "1.4.1"
description: "AI生图/生视频前的13项提示词质量核查（含跨段资产一致性）——预判生成效果和潜在翻车"
author: beermanzz (adapted)
triggers:
  - 提示词审查
  - prompt检查
  - 提示词质量
  - prompt质量
  - 生成前检查
  - preflight
---

# Prompt Quality Checklist — AI 生图/生视频提示词预检

> 用途：在执行 AI 生图/生视频之前，对每一句 prompt 进行 13 项系统性核查（含跨段资产一致性），确保日夜景、主体、空间、光源、阴影、质感、纵深、景别、投影方向、资产锚点、前景层、跨段资产均无遗漏。适用 Seedance、Kling、Runway、Pika、LibLib、即梦、海螺等所有生图/生视频工具。

## 何时触发

- 用户写好了提示词，准备喂给AI生成之前
- 用户要求"检查这个提示词""审查prompt""预判效果"
- 分镜脚本完成后、批量生成前

## 核查流程

对用户提供的每一条 prompt，按以下 13+2 项逐条核查，输出 ✅ PASS 或 ❌ FAIL + 具体问题 + 修复建议。

**基础项（①-⑬）** 和 **扩展项（⑭⑮）** 分开统计，不混合计分。

### ① 日夜景标注
- **检查**：第一分句是否明确标注时间（day / night / dusk / golden hour / overcast noon 等）
- **翻车预判**：不标注 → AI随机猜光线，氛围全丢
- **FAIL条件**：无时间标注或使用模糊词（如"白天""晚上"需精确为具体时段）
- **特殊降级**：纯黑/纯色背景且无自然光源 → 可豁免此项（标注 N/A）

### ② 主体描述
- **检查**：人物外貌、服装、姿态是否与定妆照/资产路径一致
- **翻车预判**：模糊描述如"a beautiful girl" → 每帧角色长得不一样
- **FAIL条件**：缺少具体服装描述，或未引用角色资产路径

### ③ 空间坐标
- **检查**：场景是否有 ≥3 个硬质物件锚点（具体家具/建筑/道具名称和位置）
- **翻车预判**："a luxury office" → AI乱造建筑风格
- **FAIL条件**：场景描述只有氛围词无具体物件

### ④ 光源方向
- **检查**：光的方向是否具体（left at 45° / hard rim light from behind right / overhead softbox 等）
- **翻车预判**："natural lighting" / "soft light" → 光照完全失控
- **FAIL条件**：使用"自然光""柔光""好光线"等模糊词

### ⑤ 接触阴影
- **检查**：人物/物体在平面上时，脚下/底部有无阴影描述
- **翻车预判**：不写 → 人物像贴上去的，悬浮感
- **FAIL条件**：有人物/物体在平面上但无地面/阴影描述

### ⑥ 质感统一
- **检查**：有无矛盾的材质词 + 是否含有retouching关键词
- **翻车预判**："porcelain skin" + "matte finish" → 质感断裂；"flawless" → 触发AI美颜滤镜导致纹理丢失
- **FAIL条件**：材质矛盾 或 含smooth/flawless/perfect/retouched等美颜词

### ⑦ 三层纵深
- **检查**：是否建立了 前景 + 中景 + 背景 的Z轴深度
- **翻车预判**：不写 → 画面扁平无深度，即使特写也需要前景元素（如肩膀/门框）
- **FAIL条件**：场景描述只有一层平面

### ⑧ 景别对应
- **检查**：景别是否服务于情绪/叙事目标
  - 极远景 → 孤寂/宏大/渺小
  - 全景 → 环境交代/关系
  - 中景 → 互动/对话
  - 近景 → 情绪
  - 特写 → 强烈情感/细节
- **翻车预判**：用特写表达"广阔孤寂" → 情绪错位
- **FAIL条件**：景别与叙事目标矛盾

### ⑨ 投影方向
- **检查**：阴影方向是否与④中定义的光源方向物理一致
- **翻车预判**：光从左来但阴影也在左 → 光照看起来很假
- **FAIL条件**：有光源方向但阴影方向矛盾或缺失

### ⑩ 资产锚点
- **检查**：prompt 末尾是否有标准化的 `[ASSET]` 标签，包含具体文件路径
- **翻车预判**：无 → 跨镜头一致性无法保证，一次性生成无法复现
- **FAIL条件**：无 [ASSET] 标签或路径为空
- **格式**：
  ```
  [ASSET] character: @角色A_ref.png | location: @场景1_ref.png | prop: @道具1_ref.png | costume: @服装A_ref.png
  ```

### ⑪ ★ 前景层覆盖检查（v1.2新增）
- **级别**：⚠️（警告）
- **检查**：画面主体前方是否有前景层描述（物理遮挡或氛围遮挡）
  - 物理遮挡词：柱子/百叶窗/树枝/肩膀/门框/窗框/椅背/酒杯
  - 氛围遮挡词：灰尘/薄雾/雪花/雨丝/丁达尔效应/光柱/镜头光晕
- **翻车预判**：画面缺乏机位感，像"悬浮的全知之眼"拍的，塑料AI味浓
- **FAIL条件**：物理遮挡和氛围遮挡两类都没有
- **特殊降级**：极特写/微距镜头、纯产品白底展示 → 可跳过此项

### ⑫ ★ 开发注释残留检测（v1.3新增）
- **级别**：⚠️（警告）
- **检查**：提示词中是否含有开发/调试注释文本，如 `(改：...)` `(TODO)` `(FIXME)` `（注：...）` `(待确认)` `(临时)` 等括号开头的非画面描述
- **翻车预判**：注释文本被 AI 当作画面指令解析 → 生成乱码式画面元素或异常构图
- **FAIL条件**：时间段描述/动作描述中含有括号开头的注释文本且括号内是元指令而非画面描述
- **特殊降级**：产品参数类括号（如 `(50ml)` `(#E8D44D)`）→ 不属于注释，是正常数据标注，可跳过此项
- **修复方法**：删除所有开发注释，或将注释内容改写为自然语言描述
- **案例**：`[2-4s] 景别稍拉近（改：固定景别不推）` — AI 可能试图同时执行「拉近」和「不推」两个矛盾指令

### ⑬ ★ 跨段资产锚点一致性（v1.4 新增）
- **级别**：⛔（阻断）
- **检查**：多段提示词之间的资产一致性（单段项目跳过此项）
  - 检查同一角色的 [ASSET] 标签是否在所有段中指向同一文件路径
  - 检查同一角色的种子词中的不可变属性（毛色/眼睛颜色/体型）是否跨段漂移
  - 检查同一场景的 SCENE 种子词是否跨段一致
- **翻车预判**：段1角色蓝眼(blue eyes) → 段3角色绿眼(green eyes)，AI跨段人脸不一致
- **FAIL条件**：
  - 同一角色在不同段中 [ASSET] 标签路径不一致
  - 同一角色种子词中的不可变属性出现跨段漂移
  - 同一场景种子词在不同段中描述矛盾
- **特殊降级**：
  - 单段项目（段数=1）→ 自动跳过此项，标注 "N/A (单段)"
  - SCENE 种子词含过渡/转场/从X到Y标注 → 跳过场景维度检查（标注 "过渡豁免"）

### ⑭ ★ ASSET_DEFORMATION_GUARD（v4.3 新增 · 扩展项）
- **级别**：⛔（阻断）
- **输入**：`p2_assets.json → object_lock_blocks[]` + `p3_shot_spatial_references.json → asset_locks / deformation_guards` + `p4_prompts.json → object_locks_applied / negative_en / negative_zh`
- **检查规则**：

| 子项 | 级别 | 规则 |
|:---:|:----:|------|
| ADG-1 | ⛔ | 所有 `object_locks_applied[]` 都能追溯到 `object_lock_blocks[]` |
| ADG-2 | ⛔ | 每个 object lock 的 `negative_prompt` 已出现在对应 segment 的 negative_en / negative_zh |
| ADG-3 | ⛔ | `deformation_guards[]` 已进入 positive_en / positive_zh 或 object lock block |
| ADG-4 | ⛔ | 高风险硬质物体包含基础防变形词：no warping / no melting / no bending / no duplicated object / no shape morphing / no asymmetric geometry |
| ADG-5 | ⚠️ | 有标签的产品包含 label layout / color blocks / silhouette persistence |
| ADG-6 | ⛔ | 跨 segment 同一 object_lock_id 的几何描述一致 |

- **翻车预判**：缺少防变形词 → AI 可能生成扭曲酒瓶、融化摇壶等
- **特殊降级**：旧项目 `_data_contract_version < "0.3"` 且无 object_lock_blocks → 全部 N/A，标注 "LEGACY: no object lock data"

### ⑮ ★ EMPTY_SCENE_PLATE_COMPLIANCE（v4.3 新增 · 扩展项）
- **级别**：⛔（阻断）
- **输入**：`p2_assets.json → empty_scene_plates[]`
- **检查规则**：

| 子项 | 级别 | 规则 |
|:---:|:----:|------|
| ESP-1 | ⛔ | 每个 empty_scene_plate 必须有 `empty_plate_policy` |
| ESP-2 | ⛔ | forbidden_elements 必须包含 characters / people / humans / animals / hands / faces / temporary_action_props / active_motion |
| ESP-3 | ⛔ | prompt_en / prompt_zh 不得主动要求人物、角色、手、脸、动物、背影、影子、摆拍 |
| ESP-4 | ⚠️ | allowed_elements 必须区分 environment_fixtures / architecture / permanent_furniture / lighting_sources |
| ESP-5 | ⛔ | 空镜 prompt 不得包含正在被使用的临时动作道具（held shaker / pouring bottle / hand holding / character using） |
| ESP-6 | ⚠️ | 动物角色项目中必须把 animals 加入 forbidden_elements |

- **翻车预判**：空镜出现角色 → AI 在场景空镜中插入人物/动物，破坏空镜定位
- **特殊降级**：旧项目 `_data_contract_version < "0.3"` 且无 empty_scene_plates → 全部 N/A，标注 "LEGACY: no empty scene plate data"

## 输出格式

```markdown
## Prompt Quality Report

**Prompt**: [原文]

| # | 维度 | 判定 | 备注 |
|---|------|------|------|
| ① | 日夜景 | ✅/❌ | ... |
| ② | 主体 | ✅/❌ | ... |
| ③ | 空间 | ✅/❌ | ... |
| ④ | 光源 | ✅/❌ | ... |
| ⑤ | 阴影 | ✅/❌ | ... |
| ⑥ | 质感 | ✅/❌ | ... |
| ⑦ | 纵深 | ✅/❌ | ... |
| ⑧ | 景别 | ✅/❌ | ... |
| ⑨ | 投影 | ✅/❌ | ... |
| ⑩ | 资产 | ✅/❌ | ... |
| ⑪ | 前景层 | ✅/❌ | ... |
| ⑫ | 注释残留 | ✅/❌ | ... |
| ⑬ | 跨段资产 | ✅/❌ | ... |

### 扩展项（v4.3 新增 — 单独计分，不混入基础 13 项评分）
| ⑭ | ASSET_DEFORMATION_GUARD | ✅/❌ | ... |
| ⑮ | EMPTY_SCENE_PLATE_COMPLIANCE | ✅/❌ | ... |

**基础项总判定**: PASS ✅ / FAIL ❌ (N项未通过)
**扩展项总判定**: PASS ✅ / FAIL ❌ (N项未通过)

### 基础项量化摘要（1-13）

| 指标 | 值 |
|------|:--:|
| 总检查项 | 13 |
| 通过 | {pass_count} |
| 失败 | {fail_count} |
| ⛔ 阻断 | {block_count} |
| ⚠️ 警告 | {warn_count} |
| 通过率 | {score_pct}% |
| 失败项 | {fail_items} |

### 扩展项量化摘要（14-15）

| 指标 | 值 |
|------|:--:|
| 总检查项 | 2 |
| 通过 | {ext_pass_count} |
| 失败 | {ext_fail_count} |
| ⛔ 阻断 | {ext_block_count} |
| ⚠️ 警告 | {ext_warn_count} |
| 通过率 | {ext_score_pct}% |
| 失败项 | {ext_fail_items} |

### 预判翻车风险
- [如果FAIL] 以下问题大概率导致生成效果不佳：
  - ❌ ① 日夜景：无时间标注 → AI随机猜测光线，氛围可能完全偏离
  - ...

### 修复建议
- ① 补充 "golden hour" 时间标注
- ④ 将 "自然光" 改为 "warm side light from left at 30°"
- ...
```

## 工作流

1. 用户提供一条或多条 prompt
2. 逐条执行 13 项基础核查 + 2 项扩展核查
3. 输出 PASS/FAIL 报告 + 翻车预判 + 修复建议（基础项和扩展项分开统计）
4. 如有 FAIL → 用户修改 → 重新核查 → 全部 PASS → 执行生成

## 特殊场景

- **纯黑背景产品镜头**（如FELIPEGARI调酒广告）：③空间坐标/⑦纵深可降级，但⑤接触阴影仍需检查产品底部阴影
- **抽象/极简风格**：③空间/⑦纵深可适当放宽，但④光源/⑨投影仍需一致
- **无人物镜头**：②主体改为产品/道具描述，⑤阴影改为产品投影
- **v1.2 第⑪项前景层降级**：极特写/微距镜头、纯产品白底展示 → 可跳过此项

## Setup

Read `config.json` for runtime preferences.
If config.json is missing, ask the user:
- 目标生成引擎？(Seedance 2.0 / Midjourney / SD)
- 严格模式还是宽松模式？
Save to config.json.

## Gotchas

<!-- 2026-05 实战发现 -->
- **antislop 静默污染**：提示词中含 "beautiful""stunning" 等词时检查可能PASS但生成质量差 → 核查项⑥（质感统一）的 FAIL 条件已覆盖 antislop 词检测，补充在备注中标注
- **contact shadow 遗漏**：6/6 Shot 系统性缺少接触阴影 → 核查项⑤强制检查
- **前景层遗漏**：画面只有主体无前景层 → 核查项⑪强制检查
- **修复后再引入新问题**：修复一个FAIL项后立即提交，不重跑全量核查 → 工作流第4步强制重跑
- **开发注释残留**：提示词在迭代修改过程中遗留 `(改：XXX)` `（注：XXX）` 等注释 → 核查项⑫强制检查。AI 无法识别「注释」vs「画面描述」，会将其全部解析为生成指令。 <!-- 猫的晚安特调 2026-05 复盘 -->
- **短句截断假阳性**：旧版短句检测将所有 < 20 字的行一律标记为截断，导致 `MOOD: tense and watchful` / `CAMERA: fixed` 等模板标签行被误报 → 检测逻辑需排除以大写字母开头或仅含英文关键词的模板标签行（MOOD/FORMAT/CAMERA/SFX/SUBJECT/PRODUCT/ENVIRONMENT/LIGHTING 等前缀）。同时优先检测中文半句截断特征：中文末尾带 `.` 且仅 1-4 汉字（如「鬣.」「持.」）。<!-- 夜行酒馆 Phase 5 复盘 2026-05 -->

## Metrics

每次调用后记录：
- `{skill}: {pass_count}/{total_items}, {fail_items: [...]}, {fix_applied: bool}, {retry_count}`
