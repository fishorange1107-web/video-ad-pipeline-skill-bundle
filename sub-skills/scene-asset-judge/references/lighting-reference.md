# Lighting & Environment Reference — Scene Asset Judge

> 光线/时段速查表、运镜术语速查、场景氛围参数参考。供 Step 3（场景设定分析）和一致性预检使用。

## 1. 光线时段速查表（Time-of-Day Lighting Reference）

| 时段 | 光线特征 | 色温 | 适合氛围 |
|------|---------|------|---------|
| 黎明 | 柔和金色，长影 | 暖 | 希望、新开始 |
| 早晨 | 明亮清新 | 中性 | 活力、清醒 |
| 正午 | 强烈直射，短影 | 中性偏冷 | 高能量、紧张 |
| 下午 | 温暖柔和 | 暖 | 轻松、日常 |
| 黄昏 | 金橙色，长影 | 暖 | 浪漫、怀旧 |
| 傍晚 | 蓝紫色调 | 冷 | 神秘、过渡 |
| 夜晚 | 人造光源为主 | 混合 | 多种可能 |
| 室内棚拍 | 可控 | 按需 | 产品/广告 |

### 色温标注规范

| 色温类型 | 英文标注 | 典型场景 |
|---------|---------|---------|
| 暖色调 | warm | 日落、咖啡厅、卧室、浪漫 |
| 中性调 | neutral | 正午室外、办公室、医疗 |
| 冷色调 | cool | 夜景、科技、悬疑、产品蓝调 |
| 混合 | mixed | 室内+窗光、城市夜景、黄昏室内 |

### 光线方向标注规范

在场景设定中，光线方向必须使用以下标注格式：

- `front lighting` — 正面光（扁平、无阴影）
- `side lighting from left` — 左侧侧光
- `side lighting from right` — 右侧侧光
- `top lighting` — 顶光（戏剧性、高对比）
- `back lighting` — 背光（剪影、轮廓光）
- `top-left key light` — 左上主光 + 可加副光源
- `bottom-right fill` — 右下补光
- `Rembrandt lighting setup` — 伦勃朗光（三角光斑）
- `butterfly lighting` — 蝴蝶光（正上方面中光）

**重要**：同场景所有镜头的光线方向必须一致，否则会出现光影跳变。

---

## 2. 运镜术语速查（Camera Shot Reference）

| 缩写 | 英文 | 中文 | 典型用途 |
|------|------|------|---------|
| ECU | Extreme Close-Up | 极特写 | 眼睛/嘴唇/细节 |
| CU | Close-Up | 特写 | 面部表情/产品 |
| MCU | Medium Close-Up | 近景 | 头肩/半身 |
| MS | Medium Shot | 中景 | 腰部以上 |
| MLS | Medium Long Shot | 中远景 | 膝盖以上 |
| LS | Long Shot | 全景 | 全身 + 环境 |
| ELS | Extreme Long Shot | 远景 | 大环境交代 |

### 运镜类型（Camera Movement）

| 英文 | 中文 | 效果 |
|------|------|------|
| Static / Tripod | 固定镜头 | 稳定、注视感 |
| Pan Left/Right | 左右摇镜 | 展示空间横向关系 |
| Tilt Up/Down | 上下摇镜 | 展示垂直空间 |
| Push In | 推镜 | 情绪压迫、强调 |
| Pull Out | 拉镜 | 揭示环境、抽离 |
| Tracking Shot | 跟拍 | 跟随主体运动 |
| Dolly Zoom | 滑动变焦 | 空间扭曲、心理冲击 |
| Handheld | 手持 | 纪实感、紧张 |
| Crane Shot | 摇臂/无人机 | 大气场、上帝视角 |

---

## 3. 环境氛围参数参考（Atmosphere Parameters）

### 常用氛围关键词（Mood Keywords）

| 氛围大类 | 英文关键词 | 适合场景 |
|---------|-----------|---------|
| 温暖/舒适 | warm, cozy, inviting, soft | 咖啡厅、家居、午后 |
| 浪漫/怀旧 | romantic, nostalgic, dreamy, soft glow | 黄昏、约会、回忆 |
| 紧张/悬疑 | tense, moody, dark, high contrast, noir | 刑侦、惊悚、夜晚 |
| 清新/自然 | fresh, airy, natural, bright | 户外、早晨、植物 |
| 奢华/高端 | luxurious, elegant, premium, polished | 高端产品、酒类、珠宝 |
| 科技/未来 | sleek, futuristic, neon, cyberpunk | 科技产品、科幻 |
| 冷淡/极简 | minimal, clean, stark, monochrome | 纯色背景、北欧风 |
| 戏剧/电影感 | dramatic, cinematic, epic, high dynamic range | 高潮场景、动作 |

### 场景类型与默认光线配置

| 场景类型 | 默认光线类型 | 默认色温 | 光线方向 |
|---------|------------|---------|---------|
| INT. 室内日景 | mixed | warm | side lighting from window |
| INT. 室内夜景 | artificial | warm | top/lamps |
| EXT. 室外日景 | natural | neutral | front/key light |
| EXT. 室外夜景 | artificial / mixed | cool | street lamps / neon |
| STUDIO 棚拍 | studio | 按需 | top-left key + fill |
| SOLID_BG 纯色背景 | studio | 按需 | customizable |

---

## 4. 光线质量参数

| 质量类型 | 英文标注 | 效果 | 适合 |
|---------|---------|------|------|
| 硬光 | hard | 清晰锐利阴影、高对比 | 戏剧感、亮调产品 |
| 软光 | soft | 柔和平滑阴影过渡 | 人物肖像、美妆 |
| 柔光 | diffused | 无方向性泛光 | 阴天、柔和氛围 |
| 混合 | mixed hard key + soft fill | 主体锐利、暗部柔和 | 电影感人像 |
| 高反差 | high contrast | 明暗交界强烈 | noir、悬疑 |
| 低反差 | low contrast | 层次平滑、灰度过渡 | 日系清新 |

---

## 5. 光线一致性锚定规则

在生成跨镜头场景时，必须确保：

1. **光线方向不变**：同场景所有镜头的主光源方向一致
2. **色温不变**：色温标注在前 3 个镜头中显式提及，后续由 scene seed_word 承载
3. **光线质量不变**：硬/软/柔光描述在所有镜头中保持一致
4. **光源存在性一致**：自然光源 + 人造光源的组合方式不随意增减
