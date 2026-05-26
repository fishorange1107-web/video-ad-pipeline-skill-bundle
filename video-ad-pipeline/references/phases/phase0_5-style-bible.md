# Phase 0.5 — Style Bible / 风格圣经生成

> **位置**：Phase 0 之后、Phase 1 之前
> **目的**：将用户模糊的风格参考/关键词转化为可执行的视觉特征契约，供 Phase 1-5 强制引用。
> **版本**：v1.0 · v4.3 新增

---

## 1. 触发条件

Phase 0.5 在以下情况启动：

| 条件 | 处理 |
|------|------|
| 用户在 Phase 0 前置确认中提供了视觉风格参考（电影/游戏/广告/美学关键词） | 正常生成 Style Bible |
| 用户没有提供风格参考 | 根据品类自动推荐默认风格，并询问用户确认 |
| 用户说"跳过风格设定，用默认" | 使用品类默认风格（如酒类→cinematic_warm_luxury） |
| 旧项目升迁到 v4.3 | 从 `config.style` 字符串自动推导 Style Bible |

---

## 2. 生成规则

### 2.1 输入

- `project_index.json`（品牌/品类/平台/时长/模式）
- `p0_strategy.json`（创意方向、目标受众、竞品风格）
- 用户在 Phase 0 前置确认中提供的风格参考（电影名/游戏名/美学关键词）

### 2.2 输出

写入 `{project_root}/p0_style_bible.json`，字段结构如下：

```json
{
  "_version": "1.0",
  "_schema": "p0_style_bible",
  "_pipeline_version": "v4.3",
  "main_style": "",
  "secondary_style": [],
  "render_medium": "",
  "shape_language": "",
  "lighting_rules": {
    "primary_lighting": "",
    "secondary_lighting": "",
    "light_direction": "",
    "color_temp_range_K": [],
    "shadow_style": "",
    "ambient_light_policy": ""
  },
  "color_palette": {
    "dominant_hex": [],
    "accent_hex": [],
    "tone": "",
    "saturation_range": ""
  },
  "camera_rules": {
    "preferred_focal_lengths": [],
    "preferred_angles": [],
    "preferred_movements": [],
    "forbidden_movements": [],
    "depth_of_field": ""
  },
  "texture_rules": {
    "material_consistency": "",
    "fur_or_skin_detail": "",
    "surface_detail": ""
  },
  "forbidden_styles": [],
  "style_lock_block": "",
  "style_consistency_score_required": 85,
  "created_by_phase": "p0_5"
}
```

### 2.3 用户参考→视觉特征拆解规则

当用户提供命名参考（如电影/游戏/动画等）时，必须将其转化为可执行的视觉特征，**不得只写作品名**。

| ❌ 错误写法 | ✅ 正确写法 |
|------------|------------|
| `Puss in Boots 2 style` | `stylized cinematic 3D animation, painterly hand-painted texture, expressive animal proportions, strong rim lighting, warm amber palette, high-contrast silhouettes, storybook adventure atmosphere` |
| `Blade Runner 2049` | `neon-noir cyberpunk, cool desaturated blue-teal palette, volumetric fog with laser shafts, heavy rain-wet surfaces, low-key lighting with strong contrast, large monolithic architecture` |
| `Ghibli style` | `hand-painted 2D cel animation aesthetic, soft warm pastel palette, organic rounded shapes, detailed natural landscapes, gentle diffuse sky lighting, whimsical atmosphere` |
| `《穿靴子的猫2》质感` | `风格化3D动画, 油画笔触纹理, 夸张的动物比例, 强烈轮廓光, 暖琥珀色调, 高对比剪影, 童话冒险氛围` |

### 2.4 main_style 命名建议

使用 'ArtStyle_Descriptor' 格式：

```
Film_Noir_Cinematic
Western_Desaturated
Ghibli_Warm_Pastel
Cyberpunk_Neon_Noir
Cocktail_Luxury_Glossy
Pet_Nature_Documentary
Kpop_Music_Video
Minimalist_Product_Lightbox
```

### 2.5 forbidden_styles 必填项

每条 Style Bible 必须包含至少 5 条禁止风格。对于动物角色项目，以下为高优先级禁止项：

- `photorealistic documentary`（写实纪录片）
- `plastic toy look`（塑料玩具感）
- `flat anime shading`（平涂动画）
- `claymation`（黏土动画）
- `human hands on animal characters`（动物角色出现人手）
- `AI artifacts`（AI 伪影）
- `watercolor or charcoal rendering`（水彩/炭笔渲染——除非是项目目标风格）

### 2.6 style_lock_block 写法

`style_lock_block` 是一条完整的风格锁定指令，直接注入 Phase 4 的 STYLE 段。必须同时包含正向风格锚定 + 禁止风格反向约束。

**格式**：

```
SHOT_STYLE: {main_style 的视觉特征拆解}, no {forbidden_styles 前3条}, no {额外排除项}. Every frame must match this style signature.
```

**示例**：

```
SHOT_STYLE: Film Noir puss-in-boots-2 hybrid, stylized 3D CG fur with painterly hand-painted textures, strong hard rim lighting from low angle, warm amber western-desaturated palette, high-contrast silhouettes against dark backgrounds, no photorealistic documentary, no plastic toy look, no flat anime shading, no claymation, no human hands on animal characters. Every frame must match this style signature.
```

---

## 3. G0.5 门禁

Phase 0.5 完成后，执行以下门禁自检。所有阻断项（⛔）必须通过才能进入 Phase 1。

| # | 检查项 | 判定来源 | 级别 |
|---|--------|---------|:--:|
| G0.5-1 | `main_style` 非空（至少含风格描述） | p0_style_bible.json | ⛔ 阻断 |
| G0.5-2 | `render_medium` 非空（渲染介质明确） | 同上 | ⛔ 阻断 |
| G0.5-3 | `shape_language` 非空（造型语言明确） | 同上 | ⛔ 阻断 |
| G0.5-4 | `lighting_rules.light_direction` 非空 | 同上 | ⛔ 阻断 |
| G0.5-5 | `color_palette.dominant_hex` 至少 3 个 | 同上 | ⛔ 阻断 |
| G0.5-6 | `forbidden_styles` 至少 5 条 | 同上 | ⛔ 阻断 |
| G0.5-7 | `style_lock_block` 必须包含正向风格 + 禁止风格 | 同上 | ⛔ 阻断 |
| G0.5-8 | `style_consistency_score_required >= 80` | 同上 | ⚠️ 建议 |

门禁全部通过后 → 写入 `p0_style_bible.json` → 更新 `project_index.json` → 进入 Phase 1。

---

## 4. 向后兼容（旧项目无 Style Bible 时）

当旧项目进入 Phase 0.5 但文件不存在时：

1. 尝试从 `project_index.json → config.style` 读取风格描述
2. 如果 config.style 为空，使用品类默认风格（详见 `templates/default-styles.json`）
3. 自动生成 Style Bible，写入 `p0_style_bible.json`
4. 在用户确认阶段展示："⚠️ 当前项目未配置 Style Bible，已自动从 config.style 生成。请确认是否满足需求。"
5. 不阻断流程，输出 ⚠️ WARN

---

## 5. 执行方式

Phase 0.5 不依赖外部子技能。由 video-ad-pipeline 主控技能的内联 Prompt 生成：

1. 用户提供风格参考（命名参考/美学关键词/参考图描述）
2. 主控构造 Style Bible 生成 Prompt（含字段要求和拆解规则）
3. 模型（当前会话模型）推理产出完整 `p0_style_bible.json`
4. G0.5 门禁校验
5. 写入文件系统 + 更新 project_index.json

**Phase 0.5 在 SubAgent 中执行**，与 Phase 0-5 一致。主会话只接收摘要和门禁结果。
