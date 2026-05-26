# 6种镜头衔接手法 — 完整词库 & SSCP/CSLV 兼容矩阵

> 基于 marsoyang1/awesome-seedance-prompts 社区验证的6种衔接手法。
> Phase 4 编写提示词时，根据分镜表的"衔接手法"字段自动匹配对应词库和协议。

---

## 手法 ① 动作连续性衔接 (Match on Action)

**原理：** 前一个镜头的动作自然引出下一个镜头，通过物理因果关系实现无缝衔接。

**适用：** 一镜到底(SSCP) 或 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `naturally transitions to`, `smoothly continues to`, `as the action flows into`, `the movement carries into` |
| ZH | `自然衔接至`、`动作顺延至`、`随动作过渡到`、`顺势转入` |

**模板：**
```
[角色动作]触发→镜头[运镜方式]。
EN: As the bartender tilts the bottle, camera smoothly pushes in to close-up on the pour.
ZH: 调酒师倾斜瓶身时，镜头顺滑推近至倒酒特写。
```

**SSCP兼容：** ✅ 使用路径导航词 (`推近至特写 → 顺滑过渡环绕 → 自然衔接后拉`)
**CSLV兼容：** ✅ 切点处用 `动作延续` 作为因果词

---

## 手法 ② 情绪反差衔接 (Emotional Contrast Cut)

**原理：** 通过前后镜头情绪的极端对比制造戏剧冲击。

**适用：** 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `hard cut to`, `abrupt shift to`, `stark contrast with`, `jarring transition to` |
| ZH | `硬切至`、`情绪骤转至`、`强烈对比转入`、`反差切入` |

**模板：**
```
EN: Calm static close-up of the empty glass... HARD CUT to explosive pour, liquid splashing, camera shaking on impact.
ZH: 平静静态特写空杯... 硬切至爆发式倒酒，液体飞溅，镜头受冲击微震。
```

**SSCP兼容：** ❌ 不兼容（需要硬切）
**CSLV兼容：** ✅ 切点后强制执行空间重锚 + 光源确认

---

## 手法 ③ VFX桥梁衔接 (VFX Bridge)

**原理：** 用视觉特效产物（粒子、光晕、烟雾）作为跨越镜头的桥梁。

**适用：** 一镜到底(SSCP) 或 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `particles dissolve to reveal`, `light trails lead into`, `smoke clears to show`, `energy burst transitions to` |
| ZH | `粒子消散显露出`、`光轨牵引至`、`烟雾散开展现`、`能量爆发过渡至` |

**模板：**
```
EN: Blue liquid splash sends light particles drifting upward... particles dissolve to reveal the finished cocktail.
ZH: 蓝色酒液飞溅，光粒子向上飘散... 粒子消散显露出成品鸡尾酒。
```

**SSCP兼容：** ✅ 粒子路径 = 运镜路径
**CSLV兼容：** ✅ VFX产物作为切点后的空间锚定参照物

---

## 手法 ④ 物理遮挡转场 (Lens Obstruction Wipe)

**原理：** 物体经过镜头完全遮挡画面，画面恢复时已切换场景。

**适用：** 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `object passes across lens obscuring view`, `screen goes black as [object] fills frame`, `darkness lifts to reveal` |
| ZH | `物体经过遮挡镜头`、`画面被[物体]完全覆盖`、`黑暗消退显露出` |

**模板：**
```
EN: A cardboard box slides past on conveyor belt, filling the entire frame, blocking all light... darkness lifts to reveal X-ray machine interior.
ZH: 纸箱沿传送带滑过，填满整个画面，遮挡全部光线... 黑暗消退显露出X光机内部。
```

**SSCP兼容：** ❌ 不兼容（物理遮挡本质上是硬切）
**CSLV兼容：** ✅ 遮挡后强制执行空间重锚（新场景位置+光源确认）
**Seedance特殊规则：** 遮挡镜头时需描述"画面全黑/全白"，避免生成半透明遮挡效果

---

## 手法 ⑤ POV切换衔接 (POV Shift)

**原理：** 在主观视角（角色所见）和客观视角（观众所见）之间切换。

**适用：** 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `cut to what [character] sees`, `shift to observer's perspective`, `POV switches to`, `first-person view of` |
| ZH | `切至[角色]所见`、`转为观众视角`、`主观视角切换至`、`第一人称视角` |

**模板：**
```
EN: Bartender's hands working behind the bar (objective)... CUT TO first-person view through the bar counter glass, watching the pour from below (subjective)... CUT BACK TO objective wide shot of the finished drink.
ZH: 调酒师双手在吧台后操作(客观视角)... 切至第一人称视角透过吧台玻璃仰视倒酒(主观)... 切回客观广角成品展示。
```

**SSCP兼容：** ❌ 不兼容（POV切换需要切镜）
**CSLV兼容：** ✅ 每次POV切换后强制空间重锚 + 朝向声明

---

## 手法 ⑥ 节奏密度切换 (Pace Variation)

**原理：** 在15秒内通过速度变化制造完整的叙事曲线。

**适用：** 一镜到底(SSCP) 或 多切镜(CSLV)

| 语言 | 衔接词 |
|------|--------|
| EN | `pace accelerates through rapid cuts`, `tempo slows to a crawl`, `time seems to freeze`, `rhythm builds to a climax then drops` |
| ZH | `节奏加速至快切`、`速度放缓至慢镜`、`时间仿佛凝固`、`节奏攀升至高潮后骤降` |

**标准15秒节奏曲线模板：**
```
EN: 
[00:00-00:03] Slow atmospheric push-in, establishing mood. Gentle ambient sounds.
[00:03-00:08] Pace accelerates — rapid cuts, dynamic camera movement. Percussive beats kick in.
[00:08-00:12] Peak intensity — extreme close-ups, camera shake on impact. Full audio landscape.
[00:12-00:15] Deceleration — slow-motion pull-back, audio fades to heartbeat. Cut to black.

ZH:
[00:00-00:03] 缓慢氛围推镜，建立情绪基调。轻柔环境音。
[00:03-00:08] 节奏加速 — 快速剪辑，运镜动态化。打击乐节拍进入。
[00:08-00:12] 强度峰值 — 极特写，镜头随冲击微震。全频音效景观。
[00:12-00:15] 减速收束 — 慢动作拉远，音效渐弱至心跳声。切至黑屏。
```

**SSCP兼容：** ✅ 用运镜速度描述控制节奏 (`slow push-in → accelerates to tracking → decelerates to static hold`)
**CSLV兼容：** ✅ 每个速度段切换点执行双重对比验证

---

## SSCP/CSLV 兼容矩阵

| 衔接手法 | SSCP(一镜到底) | CSLV(多切镜) | 特殊约束 |
|---------|:--:|:--:|---------|
| ① 动作连续性 | ✅ | ✅ | CSLV需因果词连接 |
| ② 情绪反差 | ❌ | ✅ | 必须硬切 |
| ③ VFX桥梁 | ✅ | ✅ | VFX产物作为锚定参照 |
| ④ 物理遮挡 | ❌ | ✅ | 遮挡后空间重锚 |
| ⑤ POV切换 | ❌ | ✅ | 每次POV切换后朝向声明 |
| ⑥ 节奏密度 | ✅ | ✅ | 速度段切换时双对比验证 |

> **规则：** 如果镜头模式选择"一镜到底"，但在分镜表中标注了不兼容的衔接手法（②④⑤），系统自动降级为"多切镜"模式并激活CSLV。
