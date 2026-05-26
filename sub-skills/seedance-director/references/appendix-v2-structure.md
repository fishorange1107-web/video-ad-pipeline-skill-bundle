# Appendix B: v2 优化提示词结构 — Optimized Prompt Structure

> 实战验证升级项。橘猫酒馆项目对比 MapleShaw + Oimi + 参考提示词 三方精华后融入。
> 触发条件：用户要求"电影级""高品质"或场景细节丰富的视频时，自动启用 v2 结构。

---

## v2 Prompt Sections (7-element aligned — v3.1)

```
1. Quality Anchor         品质锚定 — MUST come first
2. @Reference Legend      @引用声明 — 素材映射表
3. Subject                主体 — 绝对焦点+不可变特征
4. Lighting (3-Layer)     三层光结构 — source + behavior + tone
5. Action + Camera        动作+运镜 — 含时间戳分段 + SSCP衔接词(一镜到底时)
6. Environment            环境 — 空间锚点 + 接触阴影
7. Style                  风格 — 美学+胶片质感
8. Audio                  音效 — ALL scene types, not just dialogue
9. Consistency Anchors    种子词 — [CHAR] [SCENE] [LIGHT] [PRODUCT] [PROP]
10. Negative Prompt Block  负向提示词 — 30+ common failure modes
```

---

## 1. Quality Anchor (品质锚定)

**MUST** be the very first thing in the prompt. Sets rendering quality bar.

```
EN: ultra-photorealistic 8K video, 24fps, cinematic lighting, warm golden tungsten key light,
    soft rim lighting, moody low-key dark tones, deep rich shadows, subtle 35mm film grain,
    Kodak Portra 400 film stock, anamorphic lens, beautiful circular bokeh

ZH: 超写实8K视频，24fps，电影级布光，暖金钨丝主光，柔和轮廓光，暗调低饱和，
    深邃丰富的阴影，细微35mm胶片颗粒，Kodak Portra 400胶片质感，变形宽银幕镜头，优美圆形散景
```

### Material-Specific Terms

Add after the global quality anchor:

| Material | EN Terms |
|----------|----------|
| 写实毛发 | `hyper-realistic orange cat fur texture, individual whisker detail` |
| 木纹 | `detailed dark walnut wood grain, polished surface reflections` |
| 玻璃 | `clear glass bottle reflections, liquid pour refraction, condensation droplets` |
| 金属 | `metallic shaker reflections, polished brass texture` |

---

## 2. Three-Layer Lighting (三层光结构)

Always describe lighting in three explicit layers (source → behavior → tone):

```
LIGHTING —
Source layer: [what emits light + position + color temp]
Behavior layer: [how light spreads/falls/fades + atmospheric particles]
Tone layer: [color palette + contrast relationship]

Example:
Source: single brass pendant lamp above bar, warm tungsten 2800K
Behavior: light pools on bar surface, fades to deep shadow at room edges,
          hazy atmospheric diffusion in the beam, dust particles drifting
Tone: golden amber warmth (#D4A017) against rich brown-black shadow (#3E2723)
```

---

## 3. Timestamp Segmentation

**ALWAYS** segment Dynamic Description with `[00:00-00:03]` timestamps. Each segment:
- Starts from `[00:00]` for every independent shot
- Contains: visual content + camera movement + focus description
- Transitions between segments use bridging language

> For camera precision vocabulary and SSCP transition terms, see `references/appendix-camera-language.md`.

### Standard Multi-Cut Format

```
[00:00-00:03] Wide locked-off shot. [画面]. Camera: extremely slow smooth push-in begins,
steady movement, no camera shake, focus gradually sharpens on [subject].
Soft shadow beneath [subject] on [surface].

[00:03-00:07] Hard cut to medium shot. Camera: stabilized tracking,
[CSLV: re-anchor position, direction, prop state, light source].

[00:07-00:10] Hard cut to close-up. Camera: static hold.
[CSLV: re-anchor spatial logic].
```

### One-Shot Continuous Format (SSCP Activated)

See `references/7-element-formula.md` for full SSCP protocol.

```
[00:00-00:03] Wide shot, continuous one-shot, no cuts throughout. [画面].
Camera: slow push-in begins, smooth steady movement.

[00:03-00:07] Camera continues the seamless smooth forward push-in,
naturally transitions to medium shot as [action triggers camera movement].
[SSCP衔接词: smooth transition / 自然衔接 / 顺滑过渡]

[00:07-00:10] Camera push-in ends, seamlessly orbiting around subject
to reveal [new angle]. [SSCP衔接词: fluent transition / 流畅衔接]
Throughout: smooth steady movement, consistent speed, no jerky motion.
```

---

## 4. Contact Shadow Injection

Every timestamp segment that includes a character or object on a surface MUST include contact shadow:

```
EN: Soft shadow beneath the cat on the wooden floor.
    Soft contact shadow beneath paws on the bar surface.
    Condensation ring visible on the polished wood.

ZH: 猫脚下木地板柔和接触阴影。
    吧台上爪下柔和接触阴影。
    抛光木面上可见冷凝水圈。
```

---

## 5. Audio for All Scenes

Audio section is **mandatory for all scene types**, not just dialogue:

```
AUDIO: Faint ticking of wall clock, soft purring from cat (last seconds),
       gentle creak of wood, distant ambient silence.

音效：挂钟滴答、猫呼噜(末尾几秒)、木地板轻微吱响、远处静谧环境。
```

---

## 6. Negative Prompt Block

**ALWAYS** append a complete negative prompt block:

```
EN NEGATIVE: cartoon, anime, illustration, painting, drawing, deformed, disfigured,
extra limbs, missing limbs, bad anatomy, blurry, out of focus, overexposed, underexposed,
ugly, plastic fur texture, fake wood, text, watermark, logo, human beings, human hands,
bright neon colors, harsh flash lighting, messy cluttered background, distorted perspective,
floating objects, sudden camera movement, camera shake, jump cuts, style drift,
character face change, identity swap, sudden color shift, unrelated characters appearing,
sudden lighting change

ZH 负向: 卡通、动漫、插画、绘画、素描、变形、残缺、多余肢体、缺失肢体、解剖错误、模糊、
失焦、过曝、欠曝、丑陋、塑料毛发、假木纹、文字、水印、LOGO、人类、人手、荧光色、生硬闪光、
杂乱背景、透视扭曲、漂浮物、镜头突动、镜头抖动、跳切、风格漂移、角色变脸或换人、突然偏色、
新增无关人物、光线突变
```

### Scene-Specific Negatives

| Scene type | Additional negative terms |
|------------|--------------------------|
| 猫爪场景 | `third paw, hind paw visible` (only when 2-paw constraint) |
| 特写场景 | `human body, human face, background characters` |
| 产品场景 | `fake reflections, wrong bottle shape, missing label` |

---

## 7. Post-Generation Checklist (5 auto-optimizations — v3.1)

After generating each prompt, immediately verify:

1. **Antislop clean**: 0 forbidden words (`breathtaking, stunning, masterpiece, beautiful, exquisite...`)
2. **Contact shadow present**: EVERY segment with character/object on surface has shadow description
3. **Double contrast verified**: Each timestamp segment's shot size AND camera character both change (multi-cut only)
4. **7-element completeness**: All 7 elements (Subject/Action/Environment/Camera/Lighting/Style/Audio) present in EN prompt
5. **SSCP/CSLV compliance**:
   - One-shot: SSCP 5 rules all satisfied? (声明+路径导航+衔接词+速度均匀+物理合理)
   - Multi-cut: CSLV 4 verifications all satisfied? (空间连续+道具状态+光影一致+时间因果)
