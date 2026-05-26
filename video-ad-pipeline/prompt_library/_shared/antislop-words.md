# AntiSlop 清洗词库

> video-ad-pipeline Phase 4/5 质量清洗专用 | 版本 v1.0 | 适配 Seedance 2.0+

## 泛化赞美词 (Fluff Praise Words)

Seedance 对以下泛化赞美词不敏感甚至产生反效果，**Phase 4 生成时必须自动清除**。

| 词 (EN) | 替换建议 | 严重度 |
|:--------|---------|:------:|
| beautiful | artisanal / precise / quiet / gentle / warm | ⛔ |
| stunning | vivid / rich / deep | ⛔ |
| masterpiece | — 直接删除 | ⛔ |
| breathtaking | immersive / enveloping | ⛔ |
| magnificent | grand / stately | ⛔ |
| spectacular | striking / bold | ⛔ |
| incredible | remarkable / notable | ⛔ |
| amazing | wonderful / delightful | ⛔ |
| perfect | complete / polished | ⛔ |
| epic | grand / sweeping | ⛔ |
| gorgeous | elegant / refined / subtle | ⚠️ |
| excellent | precise / well-crafted | ⚠️ |
| wonderful | warm / inviting | ⚠️ |
| fantastic | dramatic / vivid | ⚠️ |
| extraordinary | distinct / memorable | ⚠️ |

## 模糊质感词 (Vague Quality Terms)

| 词 (EN) | 问题 | 替换建议 |
|:--------|------|---------|
| cinematic | 过于泛化，AI不知何种风格 | "filmic grade, 35mm texture, anamorphic bokeh" |
| high quality | 无具体参照 | "crisp 8K detail, sharp focus, no noise" |
| ultra realistic | 易触发 uncanny valley | "photorealistic, natural skin texture" |
| professional | AI无视 | "broadcast-grade lighting, studio composition" |

## 空泛艺术词 (Empty Artistic Terms)

| 词 (EN) | 问题 | 替换建议 |
|:--------|------|---------|
| artistic | 无方向 | "painterly style, soft brushstroke texture" |
| creative | 无信息量 | 直接删除或用具体技法替代 |
| unique | 空洞 | 描述具体差异点 (如 "unconventional angle") |
| award-winning | 无意义 | 直接删除 |

---

## 使用规则

1. **Phase 4**: 生成提示词后自动扫描，⛔ 词必须清除，⚠️ 词建议替换
2. **Phase 5.1**: 前置清洗步骤使用本词库
3. **Phase 5.2**: 核查项⑩ asset 中如有残留 → 标记为 ⛔ 阻断
4. 替换时优先使用具体视觉描述词，而非同义词
5. 本词库随 Seedance 版本更新动态维护

## 维护记录

| 日期 | 变更 |
|------|------|
| 2026-05-24 | 从 SKILL.md Gotchas 迁移建立，新增模糊质感词和空泛艺术词两节 |
