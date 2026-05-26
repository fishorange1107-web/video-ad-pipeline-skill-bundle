# v4.3 Migration Guide — 从 v4.2.5 升级到 v4.3

> **目标版本**：v4.3-rc1
> **旧版本**：v4.2.5（_data_contract_version: "0.2"）
> **适用对象**：已有 video-ad-pipeline v4.2.5 项目的用户

---

## 1. 旧项目兼容声明

v4.3 **完全向后兼容 v4.2.5 旧项目**。旧项目不需要修改任何现有文件，可以直接在 v4.3 runtime 中运行。

**旧项目运行方式**：
- 缺少 `p0_style_bible.json` → fallback `config.style` ⚠️ WARN
- `_data_contract_version: "0.2"` → Phase 3 走 Legacy Fallback ⚠️
- 缺少 `object_lock_blocks[]` → 跳过防变形注入 ⚠️
- 缺少新 Phase 3/4 产物 → 使用旧 p3_storyboard.json ⚠️
- Phase 5 新门禁 → 只 WARN 不阻断 ⚠️

---

## 2. 升级收益

从 v4.2.5 升级到 v4.3，旧项目可以获得的新能力：

| 能力 | 升级后获得 | 是否需要新文件 |
|------|----------|:-------------:|
| 风格锁定 | 跨镜头风格一致性，防漂移 | 需要 style_bible |
| Duration Buffer | 剪辑余量，防碎片 | 需要重新运行 Phase 1 |
| Asset Prompt Layers | 7 层标准资产流程 | 需要重新运行 Phase 2 |
| Object Lock | 防变形，稳定硬质物体 | 需要重新运行 Phase 2 |
| Spatial Reference | 每镜空间锁定 | 需要重新运行 Phase 3 |
| Arrow Storyboard | 3-5 panel 动作轨迹 | 需要重新运行 Phase 3 |
| 五大注入块 | 风格/空间/防变形/余量/负面保护 | 需要重新运行 Phase 4 |
| 三层验证 | 更全面的质量检查 | 需要重新运行 Phase 5 |

---

## 3. 推荐升级顺序

### 逐步升级（推荐）

```
旧 v4.2.5 项目
    │
    ├─ Step 1: 手动创建 p0_style_bible.json（从 config.style 迁移）
    │           → 获得风格锁定，Phase 5 不 WARN
    │
    ├─ Step 2: 重新运行 Phase 1（会读取 Style Bible + 应用 Duration Buffer）
    │           → 获得 generation_duration 和 style_bible_ref
    │
    ├─ Step 3: 重新运行 Phase 2（生成 v0.3 p2_assets.json）
    │           → 获得 asset_prompt_layers + object_lock_blocks
    │
    ├─ Step 4: 重新运行 Phase 3（走 Route A+B）
    │           → 获得 spatial_references + arrow_storyboards
    │
    ├─ Step 5: 重新运行 Phase 4（五大注入块）
    │           → 获得 style_lock/spatial/object_lock/duration/negative 注入
    │
    └─ Step 6: 重新运行 Phase 5（三层验证）
                → 获得完整质量报告
```

### 全量升级

直接重跑全链路（Phase 0 → Phase 6），适用于全新项目。

---

## 4. 需要补充的文件

| 文件 | 生成方式 | 缺省影响 |
|------|---------|---------|
| `p0_style_bible.json` | Phase 0.5 自动生成，或手动创建 | G1-7 WARN，G5-3 WARN |
| `p2_assets.json` v0.3 | 重跑 Phase 2 (scene-asset-judge v4.0) | G2-15 ⛔（新项目）/ ⚠️（旧项目） |
| `p3_shot_spatial_references.json` | 重跑 Phase 3 (storyboard-renderer v2.0 Route A) | G3-4 ⛔ |
| `p3_arrow_storyboards.json` | 重跑 Phase 3 (storyboard-renderer v2.0 Route B) | G3-7 ⛔ |
| 扩展后的 `p4_prompts.json` | 重跑 Phase 4 | G4-11~18 ⛔ |
| 扩展后的 `p5_quality_report.md` | 重跑 Phase 5 | G5-3~9 ⛔ |

---

## 5. 什么时候 fallback

| 场景 | Fallback 行为 |
|------|-------------|
| 旧项目直接打开，不重跑任何 Phase | 旧项目继续用旧逻辑运行，所有 v4.3 新门禁降级为 WARN |
| 旧项目中缺少个别新字段 | 只影响对应的门禁（如缺 object_lock 则防变形不生效） |
| 旧项目只重跑 Phase 2，不重跑 Phase 3/4 | Phase 3 会检测 `_data_contract_version: "0.3"` 但仍使用旧 p3_storyboard.json（因缺 spatial/arrow stub）⚠️ |

---

## 6. 什么时候阻断

| 场景 | 阻断门禁 |
|------|---------|
| 新项目执行但 Phase 0.5 未生成 Style Bible | G0.5-1~7 ⛔ |
| 新项目 Phase 2 仍输出 v0.2 p2_assets.json | G2-15 ⛔ |
| 新项目 Phase 3 未生成 spatial reference | G3-4 ⛔ |
| 新项目 Phase 3 未生成 arrow storyboard | G3-7 ⛔ |
| 新项目 Phase 4 未注入 style_lock_block | G4-11 ⛔ |
| 新项目 Phase 5 audit 未全 PASS | G5-9 ⛔ |
| 新项目 Phase 5 STYLE_ADHERENCE <75 | G5-3 ⛔ |

---

## 7. 命令速查

| 用户指令 | 启动 Phase | 说明 |
|---------|:---------:|------|
| "升级到 v4.3 但保留旧项目" | — | 保持运行，所有新检查降 WARN |
| "帮我补风格圣经" | Phase 0.5 | 从 config.style 或用户输入生成 style_bible |
| "从 Phase 1 重跑" | Phase 1 | 重新生成分镜+apply Duration Buffer |
| "从 Phase 2 重跑" | Phase 2 | 升级 p2_assets 到 v0.3 |
| "从 Phase 3 重跑" | Phase 3 | 生成 spatial reference + arrow storyboard |
| "全量升级" | Phase 0→6 | 全新全链路运行 |
