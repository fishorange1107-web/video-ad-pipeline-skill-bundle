# 7-Element Formula + SSCP / CSLV Protocols (v3.1)

> 社区验证的最佳结构。7个元素按顺序排列，模型先识别主体，再理解动作，最后锁定环境与风格。

---

## 7-Element Table

| # | Element | Label | Description | Priority |
|---|---------|-------|-------------|----------|
| 1 | **Subject** | `Subject:` | Who/what is the absolute focus. Appearance + clothing + immutable features | Must not omit |
| 2 | **Action** | `Action:` | What is happening. 1 core coherent action per shot | Must not omit |
| 3 | **Environment** | `Environment:` | Where it happens. Frame boundary + spatial anchors | Must not omit |
| 4 | **Camera** | `Camera:` | How camera moves. Shot size + movement + speed | Must not omit |
| 5 | **Lighting** | `Lighting:` | Light and color design. Three-layer light structure (source + behavior + tone) | Must not omit |
| 6 | **Style** | `Style:` | Visual aesthetics. Quality + style + film texture | Can simplify |
| 7 | **Audio** | `Audio:` | Sound design. Ambience + action sounds + key sounds (mandatory for ALL scene types) | Can simplify |

---

## 旧3段式映射 (Legacy 3-Section Mapping)

For backward compatibility — 7-element content auto-maps to 3-section format:

| Legacy Section | Maps to New Elements |
|---------------|---------------------|
| Style & Mood | Camera + Lighting + Style |
| Dynamic Description | Subject + Action + Camera |
| Static Description | Environment + Lighting |

---

## 7-Element Inline Format

Continuous string format — no line breaks inside the prompt:

```
@Image1 Subject: [精准描述，含不可变特征] Action: [单一核心连贯动作，含物理细节] Environment: [空间位置+画面边界+3个硬质锚点] Camera: [景别+运镜+速度，一镜到底时加SSCP衔接词] Lighting: [光源+光的行为+色调+hex色值] Style: [画质+美学风格+胶片质感] Audio: [环境音+动作音+重点音]
```

**Backward compatibility:** If user/caller still needs 3-section output (Style & Mood → Dynamic → Static), 7-element content auto-maps back without information loss.

---

## SINGLE-SHOT CONTINUITY PROTOCOL (SSCP — v3.1)

> **场景：** 不切镜（一镜到底/长镜头）时，运镜、动作、转场必须连贯自然、符合逻辑。
> **核心原则：** 单镜头内的每一处运镜变化都必须有明确的路径描述和物理衔接词。

### Activation

SSCP auto-activates when the user requests "一镜到底""全程不切镜""单镜头""长镜头".

### 5 Mandatory Rules

| # | Rule | Implementation |
|---|------|---------------|
| ① | **Declare one-shot** | Prompt MUST start with: `一镜到底运镜，全程无剪辑断点` / `continuous one-shot, no cuts throughout` |
| ② | **Path-navigated camera** | Precisely describe camera spatial path: `慢拉穿过A → 顺滑摇移至B → 慢推向C → 穿出至D` |
| ③ | **Transition bridging words** | Use at every camera change point: `自然衔接` / `顺滑过渡` / `无缝摇移` / `流畅衔接` / `camera continues seamlessly` / `smooth transition to` |
| ④ | **Uniform camera speed** | Must include speed constraint: `全程运镜丝滑连贯、速度均匀不卡顿` / `smooth steady movement throughout, consistent speed, no jerky motion` |
| ⑤ | **Physical plausibility** | Must include physics constraint: `人物比例符合现实世界物理规律` / `figures maintain realistic proportions and physical plausibility` |

### Camera Movement Templates

See `references/appendix-camera-language.md` for the SSCP single-shot camera movement combo templates.

### Action-Camera Coupling

Single-shot camera movement must be narratively motivated. See `references/appendix-camera-language.md` for the coupling table and examples.

---

## CROSS-SHOT LOGIC VERIFICATION (CSLV — v3.1)

> **场景：** 镜头切换后，画面必须符合空间/时间/物理逻辑。
> **核心原则：** 每个切点都是逻辑断点——必须显式重建空间关系。

### Activation

CSLV auto-activates for all scenes involving hard cut / smash cut / whip-pan transitions.

### 4 Verification Dimensions

| # | Dimension | Check | Fix on Failure |
|---|-----------|-------|----------------|
| ① | **Spatial continuity** | After cut, is character facing/position consistent with pre-cut? | Explicitly re-state position: `Fighter A still in right corner, facing center` |
| ② | **Prop state continuity** | Is prop state after cut a logical continuation? | Explicitly describe current prop state: `glass now half-filled with blue liquid` |
| ③ | **Light consistency** | After cut, is light direction/color temp same as pre-cut? | Re-state light source: `same overhead tungsten key light, warm amber` |
| ④ | **Time causality** | Is post-cut action a logical consequence of pre-cut action? | Connect with causal words: `as a result` / `in response` / `following through` |

### CSLV Mandatory Format

First description after a cut MUST include 3 anchors:

```
[切镜方式] → [新景别+运镜] → [空间重锚：谁在哪朝哪 + 道具当前状态 + 光源确认]
```

Example:
```
EN: Hard cut to medium close-up, stabilized tracking —
    Bartender still behind bar (left side), facing right toward guest,
    shaker now in right hand mid-shake, same overhead amber key light.

ZH: 硬切至中近景，稳定跟拍——
    调酒师仍在吧台后方（左侧），面朝右侧朝向客人，
    摇酒壶现位于右手正在摇动，同一顶光暖琥珀主光。
```

### 180° Rule — Upgraded to Mandatory Under CSLV

Under CSLV the 180° rule upgrades from "suggestion" to "mandatory":
- Pre-cut: character moves left-to-right → Post-cut: same direction
- Pre-cut: light source upper-left → Post-cut: same position
- Pre-cut: character faces camera → Post-cut: still faces camera (unless narrative demands turn)
- Violating 180° rule = auto-flagged ⚠️, must explicitly state reason for turn
