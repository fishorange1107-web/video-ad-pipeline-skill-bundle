---
name: scene-style-judge
version: "1.0.0"
description: "风格遵循检查引擎（Phase 5.3）。检查视频提示词的 STYLE_ADHERENCE——Style Bible 是否已注入、style_lock_block 是否存在于 STYLE 段、forbidden_styles 是否在 NEGATIVE 段、跨段风格一致性。无 API 依赖，纯分析引擎。触发词：风格检查、风格一致性、Style Bible 检查、STYLE_ADHERENCE、style drift check。"
triggers:
  - "风格检查"
  - "风格一致性"
  - "Style Bible 检查"
  - "STYLE_ADHERENCE"
  - "style drift"
  - "风格漂移检查"
  - "禁止风格检查"
---

# Scene Style Judge — 风格遵循检查引擎

> video-ad-pipeline v4.3 · Phase 5.3（新增）
> 在 scene-logic-judge (5.1) 和 prompt-quality-checklist (5.2) 之后执行，构成 Phase 5 三层验证体系的第三层。

---

## 1. 定位

scene-logic-judge 查画面内容逻辑（9 维），prompt-quality-checklist 查提示词格式（13+2 项），scene-style-judge 查风格遵循——三层互补。

```
Phase 5 Quality Validation
  ├─ 5.1 scene-logic-judge  — 画面内容逻辑（9 维）
  ├─ 5.2 prompt-quality-checklist — 提示词格式（13 基础 + ⑭⑮ 扩展）
  └─ 5.3 scene-style-judge ← 本技能：风格遵循检查（8 项 STYLE 检查）
```

## 2. 输入

```json
{
  "p0_style_bible": "p0_style_bible.json",
  "p4_prompts": "p4_prompts.json"
}
```

可选读取（提高检查精度）：

```json
{
  "p2_assets": "p2_assets.json",
  "p3_shot_spatial_references": "p3_shot_spatial_references.json"
}
```

## 3. 检查项

### STYLE-1：style_lock_block_applied 标志

| 字段 | 值 |
|------|----|
| 检查 | 每个 segment 的 `style_injection.style_lock_block_applied = true` |
| 级别 | ⛔ 阻断 |
| 输入 | `p4_prompts.json → style_injection.style_lock_block_applied` |
| FAIL | `false` 或字段缺失 |

### STYLE-2：style_lock_block 在 positive 中的存在性

| 字段 | 值 |
|------|----|
| 检查 | 每个 `positive_en / positive_zh` 都包含 style_lock_block 的核心视觉特征 |
| 级别 | ⛔ 阻断 |
| 输入 | `p4_prompts.json → positive_en / positive_zh` + `p0_style_bible.json → style_lock_block` |
| FAIL | 未找到 style_lock_block 中的关键视觉特征词（至少 3 个特征词缺失） |

### STYLE-3：forbidden_styles 在 negative 中的存在性

| 字段 | 值 |
|------|----|
| 检查 | 每个 `negative_en / negative_zh` 都包含 forbidden_styles 或其等价负面表达 |
| 级别 | ⛔ 阻断 |
| 输入 | `p4_prompts.json → negative_en / negative_zh` + `p0_style_bible.json → forbidden_styles` |
| FAIL | 至少 3 条 forbidden_styles 未在 negative 中出现 |

### STYLE-4：跨 segment 风格一致性

| 字段 | 值 |
|------|----|
| 检查 | main_style / render_medium / shape_language 跨所有 segment 一致 |
| 级别 | ⛔ 阻断 |
| 输入 | `p4_prompts.json → style_injection` 所有 segment |
| FAIL | 任意 segment 的 main_style/render_medium/shape_language 与其他 segment 不一致 |

### STYLE-5：色彩/光影可追溯

| 字段 | 值 |
|------|----|
| 检查 | color_palette / lighting_rules 的关键词在关键镜头中可追溯 |
| 级别 | ⚠️ 警告 |
| 输入 | `p0_style_bible.json → color_palette / lighting_rules` + `p4_prompts.json → positive_en` |
| FAIL | 所有 segment 的正向提示词中均无 color_palette / lighting_rules 的关联关键词 |

### STYLE-6：禁止只出现作品名

| 字段 | 值 |
|------|----|
| 检查 | style_lock_block 不得只写作品名，必须有视觉特征拆解 |
| 级别 | ⚠️ 警告 |
| 输入 | `p0_style_bible.json → style_lock_block` |
| FAIL | style_lock_block 只包含电影/游戏/动画名，无视觉特征描述 |

### STYLE-7：动物角色手/爪一致性

| 字段 | 值 |
|------|----|
| 检查 | 动物角色项目不得出现 human hands / human fingers / human-like palms |
| 级别 | ⛔ 阻断 |
| 输入 | `p2_assets.json → characters[]`（判定是否为动物角色）+ `p4_prompts.json → negative_en / negative_zh` |
| FAIL | 动物角色项目的 negative 中未包含 hand/finger/palm 相关禁止词 |

### STYLE-8：prompt_injection_audit.style_lock_block

| 字段 | 值 |
|------|----|
| 检查 | `prompt_injection_audit.style_lock_block = PASS`，新项目必须 PASS |
| 级别 | ⛔ 阻断 |
| 输入 | `p4_prompts.json → prompt_injection_audit.style_lock_block` |
| FAIL | 新项目 style_lock_block audit ≠ PASS |

## 4. 评分规则

```text
总分 100 分 = 8 项检查加权

STYLE-1: 20 分 (⛔)
STYLE-2: 15 分 (⛔)
STYLE-3: 15 分 (⛔)
STYLE-4: 15 分 (⛔)
STYLE-5: 10 分 (⚠️)
STYLE-6: 5 分  (⚠️)
STYLE-7: 10 分 (⛔)
STYLE-8: 10 分 (⛔)

PASS:  ≥ 90 分  且 无 ⛔ 项失败
WARN:  75-89 分  且 无 ⛔ 项失败
BLOCK: < 75 分  或 任意 ⛔ 项失败
```

## 5. 输出格式

```json
{
  "scene_style_judge": {
    "status": "PASS_WARN_BLOCK",
    "score": 0,
    "max_score": 100,
    "checks": [
      {
        "check_id": "STYLE-1",
        "name": "style_lock_block_applied",
        "level": "⛔",
        "result": "PASS_FAIL",
        "detail": ""
      }
    ],
    "summary": "all segments passed style adherence check"
  }
}
```

## 6. 向后兼容

| 场景 | 行为 | 级别 |
|------|------|:----:|
| 旧项目缺 p0_style_bible.json | 跳过 STYLE-1~6，仅检查 STYLE-7/8（从 p2_assets 推导动物角色） | ⚠️ WARN |
| 旧项目缺 object_lock_blocks | STYLE-8 从 audit 取 WARN 而非 BLOCK | ⚠️ WARN |
| new v0.3 项目全字段 | 全部 8 项检查，PASS 要求 ≥90 且无阻断失败 | ⛔ |
