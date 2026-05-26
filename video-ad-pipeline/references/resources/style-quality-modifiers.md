# 风格与质量修饰词库

> 本文档是 video-ad-pipeline v3.5 风格/质量/氛围/音频修饰词完整库。
> 子 skill（seedance-director / seedance2-prompt / scene-asset-judge）共用此库，避免各自维护导致不一致。
> 在 Phase 4 编写提示词时按需从此库选用。

---

## 一、视觉风格修饰词（Visual Style Modifiers）

### 通用画质修饰

| 修饰词 | 效果说明 | 适用场景 |
|---------|---------|---------|
| `cinematic quality` | 电影级质感 | 通用 |
| `film grain, 35mm` | 胶片颗粒感 | 复古/文艺 |
| `2.35:1 anamorphic` | 宽银幕比例 | 电影感广告 |
| `8K resolution, ultra-detailed` | 超高清细节 | 产品特写 |
| `shallow depth of field` | 浅景深，背景虚化 | 主体突出 |
| `ray tracing` | 光线追踪，真实反射 | 玻璃/液体产品 |
| `subsurface scattering` | 次表面散射（皮肤/液体透光） | 人物/酒类 |
| `macro photography` | 微距摄影质感 | 细节特写 |

### 艺术风格修饰

| 修饰词 | 效果说明 | 适用场景 |
|---------|---------|---------|
| `anime style, Ghibli-inspired` | 吉卜力动画风 | 治愈系广告 |
| `cyberpunk, neon-lit` | 赛博朋克/霓虹光 | 科技产品/夜景 |
| `ink wash painting aesthetic` | 水墨画风格 | 国潮/文化类 |
| `ukiyo-e inspired` | 浮世绘风格 | 东方美学 |
| `pop art, bold colors` | 波普艺术/高饱和 | 年轻化产品 |
| `minimalist, Muji style` | 无印良品极简风 | 日系产品 |
| `noir lighting, high contrast` | 黑色电影/高对比 | 高端/神秘感 |
| `vintage film, 1970s Kodak` | 复古胶片感 | 怀旧/经典产品 |

---

## 二、氛围/情绪修饰词（Mood & Atmosphere Modifiers）

| 修饰词 | 氛围 | 适用场景 |
|---------|------|---------|
| `warm healing atmosphere` | 温暖治愈 | FELIPEGARI 调酒类 |
| `tense suspense, dramatic` | 紧张悬疑 | 剧情类短片 |
| `epic and grand` | 史诗恢宏 | 品牌宣传片 |
| `comedy, exaggerated expression` | 喜剧夸张 | 搞笑短剧 |
| `documentary style, restrained voiceover` | 纪录片克制 | 科普/教育 |
| `dark fantasy, mystical` | 暗黑奇幻 | 游戏PV |
| `romantic, soft focus` | 浪漫柔焦 | 美妆/婚庆 |
| `nostalgic, sun-faded` | 怀旧褪色感 | 复古品牌 |
| `energetic, high-tempo` | 活力高节奏 | 运动/饮品 |
| `zen, minimalist calm` | 禅意极简 | 高端家居/茶 |

---

## 三、音频指导修饰词（Audio Guidance Modifiers）

### 背景音乐（BGM）修饰

| 修饰词 | 效果 | 适用场景 |
|---------|------|---------|
| `epic orchestral BGm` | 恢宏管弦 BGM | 品牌宣传片 |
| `lo-fi hip hop, chill` | 轻快 Lo-fi | Vlog/生活类 |
| `KPOP dance track, upbeat` | KPOP 舞曲 | 年轻化广告 |
| `jazz piano, cocktail lounge` | 爵士钢琴/酒吧感 | 调酒/夜生活 |
| `ambient, subtle, non-intrusive` | 环境音/不抢戏 | 产品展示 |
| `traditional Chinese instrument` | 中国传统乐器 | 国潮/文化 |
| `electronic, synthesizer-heavy` | 电子合成器 | 科技/未来感 |

### 音效设计修饰

| 修饰词 | 效果 | 适用场景 |
|---------|------|---------|
| `ASMR: ice clinking, liquid pouring` | ASMR 冰块/倾倒声 | 调酒视频 |
| `footsteps, breathing, fabric rustle` | 脚步/呼吸/衣料摩擦 | 人物镜头 |
| `crowd murmur, distant traffic` | 人群/远交通 | 户外场景 |
| `mechanical sound: click, snap, slide` | 机械音效 | 产品操作 |
| `whoosh, impact bass` | 冲击音效 | 动作/转场 |
| `silence, 2s pause before punchline` | 静默停顿 | 喜剧/反转 |

### 唇形同步修饰（角色对话场景）

| 修饰词 | 效果 | 说明 |
|---------|------|------|
| `lip-sync: precise, mouth matches audio` | 精准唇形同步 | 对话场景必用 |
| `voice: warm baritone, slightly raspy` | 温暖男中音/微哑 | 旁白人声设计 |
| `emotion: laughter, natural pause` | 情绪：笑声/自然停顿 | 对话表演 |

---

## 四、负面修饰词（Negative Modifiers）

> 与 dexhunter skill 2.7 对齐，从提示词中移除这些词（Seedance 对它们不敏感甚至反效果）。

### Antislop 词表（dexhunter 2.7.1 + seedance2-prompt 社区共识）

```
beautiful, stunning, masterpiece, best quality, amazing, gorgeous,
perfect, flawless, 8K, 4K, UHD, HDR, cinematic lighting
（注意：cinematic 本身可用，但 cinematic lighting 是 antislop）
```

### 矛盾材质词（自动检测 + 移除）

| 矛盾组合 | 正确写法 |
|---------|---------|
| `metalic fabric` | `metallic thread fabric` 或 `fabric with metallic sheen` |
| `transparent solid` | `translucent` |
| `matte glossy` | 二选一：`matte` 或 `glossy` |
| `soft rigid` | 矛盾，删除其中一个 |

---

## 五、质量强化修饰词（Quality Enhancement）

| 修饰词 | 作用 | 使用建议 |
|---------|------|---------|
| `consistent character design throughout` | 全片角色一致 | 每段提示词末尾追加 |
| `temporal stability, no flickering` | 时间稳定性/无闪烁 | 长视频/续写段 |
| `sharp focus on [subject]` | 主体锐利对焦 | 产品/角色特写 |
| `physicaly accurate [property]` | 物理精确（液体/光影） | 产品展示 |
| `no deformations, no extra limbs` | 无变形/无多余肢体 | 人物/动物镜头 |

---

## 六、dexhunter skill 2.7 完整对照

本库覆盖了 dexhunter skill 2.7 的三类修饰词：
- ✅ 2.7.1 视觉风格修饰词 → 本文档第一节
- ✅ 2.7.2 氛围/情绪修饰词 → 本文档第二节
- ✅ 2.7.3 音频指导修饰词 → 本文档第三节

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.0 | 2026-05-15 | 初始版本，整合 dexhunter 2.7 + seedanceai.cc 风格库 + antislop 共识 |
| v1.1 | 2026-05-19 | 新增⑦前景遮挡词库、⑧室内灯光词库、⑨微表情描写词库、⑩创意手法参考词库 |

---

## 七、前景遮挡词库（v1.1新增）

**来源：** §39 两大前景遮挡神技

### 物理遮挡前景词（建立机位感）

| 场景 | 可用的遮挡物 | 提示示例 |
|------|------------|---------|
| 室内 | 柱子/门框/窗框/百叶窗/窗帘/椅背/桌沿/酒杯 | "隔着一根极度虚化的纹理大理石柱边缘" |
| 室外 | 树枝/树叶/花瓣/栏杆/肩膀/雨伞/招牌 | "大片的原始绿色树叶极度虚化遮挡住部分画面" |
| 墙面 | 砖墙拐角/拱门边缘/楼梯扶手 | "朦胧的拱门边缘处于极度失焦状态" |

### 氛围遮挡前景词（打破真空感）

| 类型 | 介质词 | 提示示例 |
|------|--------|---------|
| 室内 | 灰尘颗粒/烟雾/蒸汽/丁达尔效应/光柱 | "空气中漂浮着微尘颗粒，丁达尔光穿透窗玻璃" |
| 室外 | 薄雾/雾气/雪花/雨丝/落叶/花瓣飘落 | "浓郁的氛围薄雾弥漫在房间里" |
| 特殊 | 镜头光晕/胶片颗粒/磨砂玻璃 | "镜头前方有极轻微的磨砂玻璃质感" |

> **使用铁律**：物理遮挡必须与环境逻辑一致（室内不能有树叶，沙漠不能有窗户）。氛围遮挡必须同时具备"发光源"和"受光介质"才生效。

---

## 八、室内灯光词库（v1.1新增）

**来源：** §20 室内光线的终极逻辑 + §47 AI光影重构大师课

| 灯光类型 | 指定方式 | 提示示例 | 情绪倾向 |
|---------|---------|---------|---------|
| 台灯光 | 灯具类型+色温+照亮范围 | "桌面暖色复古台灯只照亮角色半张脸" | 私密/安全感/怀旧 |
| 窗光（自然） | 窗户位置+透射物+时间 | "左侧百叶窗透进的冷色月光，在地板上投下几何阴影" | 孤独/压抑/清冷 |
| 门缝/壁灯光 | 光源位置+方向+强度 | "门缝中透出的一线白光" | 悬念/紧张/窥视感 |
| 混合光（最高张力） | 外冷+内暖 | "窗外冷色月光（主）+ 桌暖色台灯（辅）→ 角色内心冲突外化" | 角色内心冲突 |
| 顶光 | 位置+是否装扩散器 | "头顶一盏未装灯罩的裸灯泡，冷色硬光垂直打下" | 审讯感/冷漠/压抑 |

> **核心原则**：室内光必须锚定实体光源，拒绝"暖光洒满房间"等模糊描述。详见 `scene-lighting-engine` 技能。

---

## 九、微表情描写词库（v1.1新增）

**来源：** §29 AI微表情精准控制心法 + §51 告别NPC感

可直接套用于提示词 SUBJECT/MOOD 字段的面部细节描述语：

| 部位 | 描写语 |
|------|--------|
| 眼部 | "眼神快速向一侧闪躲" / "睫毛优雅且轻微地颤动" / "眼神失去焦点空洞地凝视远方" / "眼眶泛起泪水但强忍着不让落下" / "瞳孔轻微放大" / "视线极其轻微向下垂" / "向上快速且犹豫地瞥了一眼" |
| 唇部 | "下意识地轻咬下唇" / "双唇随着一次颤抖的呼吸微张" / "嘴角隐约抽动了一下" / "双唇紧抿成一条细线" / "强行挤出一个僵硬、礼貌但紧张的微笑" / "一个转瞬即逝、苦甜参半的微笑" |
| 眉骨与下颌 | "下颌骨隐蔽地紧绷咬合" / "眉头极其快速轻微地皱了一下" / "紧锁的眉头渐渐舒展开来" / "下巴产生极其不易察觉的微颤" / "单侧眉毛极其微小地上挑" |
| 呼吸与生理 | "胸口因深呼吸而轻微起伏" / "鼻翼微微扩张后又放松" / "喉结上下滚动吞咽动作" / "手指无意识地摩挲衣服边缘" / "呼吸明显变得短促而浅" |

> **使用铁律**：选择2-3个部位组合使用，不要全部堆砌。配合 B4 scene-micro-expression 的情绪拆解表。

---

## 十、创意手法参考词库（v1.1新增）

**来源：** §35 3个高级思路重塑AI想象力

可在 Phase 4 E类(Suspense)或C类(Emotion)场景中选用，为画面注入创意突破：

### 1. 反重力 / 漂浮

| 提示词触发词 | 效果 |
|-------------|------|
| `defying gravity, floating subtly` | 轻微失重漂浮 |
| `levitating, hovering weightlessly` | 完全悬浮 |
| `flowing upward, reverse gravity` | 逆向流动 |
| `suspended mid-air, no visible support` | 空中悬停无支撑 |

### 2. 时空割裂

| 提示词触发词 | 效果 |
|-------------|------|
| `time desync, frozen subject vs blurred background` | 主角静止/背景快进 |
| `motion blur streaks surrounding a static figure` | 周围动态模糊拉丝 |
| `non-natural pause, movement abruptly stops` | 动作非自然中断 |

### 3. 非常规视角

| 提示词触发词 | 效果 |
|-------------|------|
| `extreme low angle, ant's POV looking up` | 蚂蚁仰视视角 |
| `first-person POV from inside a [object]` | 物品内部视角 |
| `impossible camera angle, shot from inside the liquid` | 液体内部视角 |

> **使用提示**：在 Phase 4 E类场景模板的 SUBJECT 或 CAMERA 字段开头插入上述触发词。
> 注意创意手法会降低写实感，不适合产品展示类广告。
