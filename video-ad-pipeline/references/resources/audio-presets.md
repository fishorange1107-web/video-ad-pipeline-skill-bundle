# 音效预设库

> video-ad-pipeline v3.4 音效预设库。
> Phase 4 生成视频提示词时按场景匹配音效方案。

---

## 按氛围分类

### 1. ASMR调酒（ASMR Cocktail）

```
Audio: crisp ice clinking against glass, 
liquid pouring with soft glug sound, 
metal spoon stirring with delicate clink, 
lemon squeeze with subtle sizzle, 
ambient silence between sounds for ASMR effect.
```

**关键词：** ice clink, pouring glug, stirring clink, lemon squeeze, ambient silence

### 2. 节奏驱动（Beat Driven）— KPOP/快节奏

```
Audio: subtle minimal beat throughout, 
beat intensifies at pour moment, 
actions synced to beat drops, 
no vocal, instrumental only, 
crisp action sounds layered on beat.
```

**关键词：** minimal beat, beat drop, synced to music, instrumental, action sounds layered

### 3. 优雅氛围（Elegant Atmosphere）— 高端/奢侈品

```
Audio: soft jazz piano in background, 
delicate glassware clink, 
quiet ambient room tone, 
no harsh sounds, everything smooth and refined.
```

**关键词：** soft jazz piano, delicate clink, quiet ambient, smooth refined

### 4. 自然治愈（Natural Healing）— 清新/夏日

```
Audio: gentle ocean waves in distance, 
soft breeze through leaves, 
glass clink as accent, 
warm ambient nature sounds, 
no music, pure natural atmosphere.
```

**关键词：** ocean waves, soft breeze, nature ambient, pure atmosphere

### 5. 科技现代（Tech Modern）— 实验室/科技

```
Audio: subtle electronic hum, 
precise mechanical clicks, 
clean digital reverb, 
minimalist sound design, 
no organic sounds.
```

**关键词：** electronic hum, mechanical clicks, digital reverb, minimalist

---

## 按动作分类

### 倒酒动作

| 液体类型 | 音效描述 |
|---------|---------|
| 金酒 | crisp pour, bright tone, short splash |
| 利口酒 | thick glug, slower pour, viscous sound |
| 柠檬汁 | quick splash, bright citrus sizzle |
| 冰块 | clink, rattle, crackling as liquid hits |

### 搅拌动作

```
Audio: metal spoon against glass with delicate ring,
ice cubes shifting and clicking,
liquid swirling with soft movement.
```

### 成品展示

```
Audio: single crisp glass tap as accent,
satisfying clink on final product reveal,
ambient silence for 2 seconds to let image breathe.
```

---

## 时间码节拍绑定（v3.4 Oimi技巧集成）

```
Audio: 
0-3s: ambient silence + subtle room tone,
3-5s: ice clink + pour sound starts,
5-8s: beat drops, all actions synced to beat,
8-10s: music fades, single crisp glass clink,
10-12s: absolute silence, product reveal breathes.
```

**格式规范：**
```
{起始时间}-{结束时间}: {音效描述}
```

**节拍绑定标记：**
```
[节拍强化, Ns-Ms]: 动作与音乐完全同步
[音效收束, Ns]: 音效突然收束，接闪黑
```

---

## 音效质量自检

- [ ] 音效与画面动作匹配（倒酒时写pour sound）
- [ ] 环境音不覆盖动作细节音（ASMR需间隙静音）
- [ ] 有音效变化节奏（不变全程同样音效）
- [ ] 成品展示段有静音呼吸空间（2-3s silence）
- [ ] 无矛盾音效（如同时"安静"和"爆裂鼓声"）
