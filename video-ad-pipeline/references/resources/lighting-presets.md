# 光影预设库

> video-ad-pipeline v3.4 光影预设库。
> Phase 4 生成视频提示词时按场景原型匹配光影方案。

---

## 预设方案

### 1. 戏剧聚光（Dramatic Spotlight）— KPOP/产品冲击

```
Lighting: single spotlight from above at 45° angle, pure black background,
no ambient light, sharp shadow beneath subject, 
dramatic high contrast lighting, 
key light color temperature 5600K daylight, 
product catches specular highlight on glass surface.
```

**参数速查：**
- 色温：5600K（日光白）
- 对比度：高（>4:1）
- 阴影：锐利，正下方
- 适用：KPOP风、产品展示、冲击镜头

### 2. 暖调吧台（Warm Bar）— 调酒/氛围

```
Lighting: warm amber pendant lights overhead, 
soft golden glow on bar counter, 
backlight from liquor shelf creates rim light on glass,
ambient fill from dim wall sconces, 
shadow falls soft beneath glass on wood counter,
color temperature 2700K-3200K warm.
```

**参数速查：**
- 色温：2700-3200K（暖黄）
- 对比度：中（2:1-3:1）
- 阴影：柔和，下方
- 适用：吧台调酒、温馨氛围

### 3. 自然光（Natural Daylight）— 清新/夏日

```
Lighting: soft diffused daylight from large window left side,
fill bounce from white wall right side,
gentle shadows, natural skin tones,
color temperature 5000K-5500K neutral daylight,
subtle light wrap on product edges.
```

**参数速查：**
- 色温：5000-5500K（中性日光）
- 对比度：低（1.5:1-2:1）
- 阴影：柔和扩散
- 适用：夏日海滩、清新风格、自然感

### 4. 冷调实验室（Cool Lab）— 科技/现代

```
Lighting: cool white LED panel lights overhead,
sterile clean look, sharp reflections on glass surfaces,
metal accents catch specular highlights,
minimal shadows, high key lighting,
color temperature 4000K-4500K neutral white.
```

**参数速查：**
- 色温：4000-4500K（中性白）
- 对比度：低
- 阴影：极少
- 适用：实验室、现代感、科技产品

### 5. 纯黑背景（Pure Black）— 极简产品

```
Lighting: single directional key light from front-top,
pure black background absorbs all light,
no fill light, no ambient bounce,
sharp product shadow directly below on invisible surface,
product rim light for edge definition,
color temperature 5600K daylight.
```

**参数速查：**
- 色温：5600K
- 对比度：极高（>6:1）
- 阴影：锐利，下方
- 适用：极简产品、KPOP风格、纯黑背景

---

## 三层光结构模板

```
Lighting: [光源类型+方向] + [光的行为+与被摄物交互] + [色调+色温+对比度]
```

**示例：**

```
Lighting: single warm amber spotlight from above-right at 45°,
light pools on bar counter creating soft gradient falloff,
shadow beneath glass is soft and diffused,
color temperature 3000K, medium contrast 2.5:1 ratio.
```

---

## 光影质量自检

- [ ] 光源方向明确（上方/侧方/前方/逆光+角度）
- [ ] 阴影方向与光源物理一致
- [ ] 无色温矛盾（如"暖光"但色温写5600K）
- [ ] 有接触阴影描述（"shadow beneath glass/object"）
- [ ] 三层光结构完整（源+行为+色调）
