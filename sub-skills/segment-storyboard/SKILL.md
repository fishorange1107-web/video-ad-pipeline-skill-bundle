---
name: segment-storyboard
version: "2.0.0"
description: "Phase 4 桥接技能 v2.0（v4.3 Pipeline）。读取 Phase 2/3 产物 + Phase 0.5 Style Bible + Phase 3 Spatial Reference + Arrow Storyboard，组装为 seedance-director 兼容的段故事板，新增 style_injection / spatial_reference / object_locks_applied / duration_policy / arrow_storyboard_ref 传递。"
---

# Segment Storyboard（段故事板 v1.1）

## 角色

桥接技能：在 **Phase 4 起跑阶段**执行（此时 p2_assets.json 和 p3_storyboard.json 均已生成完毕），从项目根目录的 `project_index.json` 定位 Phase 2/3 输出文件，读取 Phase 2 的 assets、shot_plan 和 Phase 3 的 storyboard/reference_frames，**校验数据完整性后**为每段镜头组组装 `seedance-director` 可直接读取的段故事板。

> **v2.0 变更**：新增读取 p0_style_bible.json / p3_shot_spatial_references.json / p3_arrow_storyboards.json；新增 style_injection / spatial_reference / object_locks_applied / duration_policy / arrow_storyboard_ref 段字段。
> 
> **v1.1 调用时机修正**：本技能在 Phase 4 启动后、seedance-director 执行前调用。

## 输入

- `project_index.json`（必须存在，且 `phases.p2.status` 与 `phases.p3.status` 均为 `completed`）
- `p2_assets.json` 或 `project_index.json → phases.p2.output_file` 指向的 Phase 2 输出文件
- `p3_storyboard.json` 或 `project_index.json → phases.p3.output_file` 指向的 Phase 3 输出文件
- **v2.0 新增（v0.3 项目）：**
  - `p0_style_bible.json` — Style Bible（`files.p0_style_bible`）
  - `p3_shot_spatial_references.json` — 单镜空间参考（`files.p3_shot_spatial_references`）
  - `p3_arrow_storyboards.json` — 箭头故事板（`files.p3_arrow_storyboards`）

## 输出

- 段故事板列表（每段一组镜头，格式完全兼容 `seedance-director` v5.6）
- 数据校验报告（PASS/WARN/FAIL）

---

## 新增：数据校验步骤（v1.1）

> **在组装之前，必须执行以下校验。校验不通过不允许输出段故事板。**

### Level 1 — 阻断校验（任一 FAIL → 中止，报告错误）

| # | 检查项 | FAIL 条件 | 错误信息 |
|---|--------|---------|---------|
| L1-1 | 输入文件存在 | `project_index.json` 不存在 | `⛔ 项目索引未找到` |
| L1-2 | Phase 状态 | `phases.p2.status` ≠ `completed` | `⛔ Phase 2 未完成` |
| L1-3 | Phase 状态 | `phases.p3.status` ≠ `completed` | `⛔ Phase 3 未完成` |
| L1-4 | 输出文件存在 | `p2_assets.json` 文件不存在 | `⛔ Phase 2 输出文件未找到` |
| L1-5 | 输出文件存在 | `p3_storyboard.json` 文件不存在 | `⛔ Phase 3 输出文件未找到` |
| L1-6 | 版本兼容 | `p2_assets.json._pipeline_version` 与当前 pipeline 主版本号不兼容 | `⛔ Phase 2 产物版本不兼容（产物: {X}, 当前: {Y}）` |
| L1-7 | **v0.3 新项目：p0_style_bible 存在（v2.0 新增）** | `_data_contract_version = "0.3"` 但 `p0_style_bible.json` 不存在 | `⛔ v0.3 项目缺少 p0_style_bible.json，请返回 Phase 0.5` |
| L1-8 | **v0.3 新项目：spatial reference 存在（v2.0 新增）** | `_data_contract_version = "0.3"` 但 `p3_shot_spatial_references.json` 不存在 | `⛔ v0.3 项目缺少 p3_shot_spatial_references.json，请返回 Phase 3` |

### Level 2 — 警告校验（任一 FAIL → 输出警告，继续组装但标注风险）

| # | 检查项 | FAIL 条件 | 警告信息 |
|---|--------|---------|---------|
| L2-1 | 角色资产非空 | `p2_assets.json → assets.characters[]` 为空数组 | `⚠️ 角色资产列表为空` |
| L2-2 | 场景资产非空 | `p2_assets.json → assets.scenes[]` 为空数组 | `⚠️ 场景资产列表为空` |
| L2-3 | 分镜数据非空 | `p3_storyboard.json → shots[]` 为空数组 | `⚠️ 分镜数据为空` |
| L2-4 | 参考帧非空 | `p3_storyboard.json → reference_frames[]` 为空数组 | `⚠️ 参考帧列表为空` |
| L2-5 | 镜头连续性 | 镜号不连续（存在缺失的镜号） | `⚠️ 镜号不连续，缺失: [{missing}]` |
| L2-6 | 时长一致性 | 各镜时长之和不等于 `p3_storyboard.json.total_duration` | `⚠️ 镜号时长总和({sum}s) ≠ 总时长({total}s)` |
| L2-7 | **旧项目缺少 style_bible（v2.0 新增）** | `_data_contract_version < "0.3"` 且 `p0_style_bible.json` 不存在 | `⚠️ 旧项目未配置 Style Bible，从 config.style fallback` |
| L2-8 | **旧项目缺少 spatial reference（v2.0 新增）** | `_data_contract_version < "0.3"` 且 `p3_shot_spatial_references.json` 不存在 | `⚠️ 旧项目未配置 spatial reference，从 p3_storyboard.json fallback` |
| L2-9 | **旧项目缺少 object_lock_blocks（v2.0 新增）** | `_data_contract_version < "0.3"` 或 `object_lock_blocks[]` 不存在 | `⚠️ 旧项目未配置 object lock，跳过防变形注入` |

### Level 3 — 统计摘要（始终输出）

| 统计项 | 数据来源 |
|--------|---------|
| 总镜数 | `p3_storyboard.json → shots[].length` |
| 总段数 | 按段分组计数 |
| 角色数 | `p2_assets.json → assets.characters[].length` |
| 场景数 | `p2_assets.json → assets.scenes[].length` |
| 参考帧数 | `p3_storyboard.json → reference_frames[].length` |
| Phase 2 版本 | `p2_assets.json._pipeline_version` |
| Phase 3 版本 | `p3_storyboard.json._pipeline_version` |
| **数据契约版本（v2.0 新增）** | `p2_assets.json._data_contract_version` |
| **style_bible 状态（v2.0 新增）** | 存在 / fallback config.style / 缺失 |
| **spatial reference 覆盖（v2.0 新增）** | shot_spatial_references 数 / 总镜数 |
| **object lock 数（v2.0 新增）** | `object_lock_blocks[].length` |
| **generation_duration 范围（v2.0 新增）** | min_gen_dur ~ max_gen_dur |

---

## 组装规则

对 Phase 3 输出文件中的每个段（Segment，通常 3-5 镜）：

1. **基础信息**：段时长、镜号范围、情绪曲线
2. **角色资产**：从 `p2_assets.json → assets.characters[]` 提取种子词 + hex 色值
3. **场景资产**：从 `p2_assets.json → assets.scenes[]` 提取种子词
4. **参考帧**：从 `p3_storyboard.json → reference_frames[]` 提取已生成或待生成的分镜图路径/提示词编号
5. **视觉规格**：优先从 `p3_storyboard.json → shots[]` 读取；缺失时回退到 `p2_assets.json → shot_plan[]`
6. **★ action_poses 传递（Asset-C 新增）**：从 `p2_assets.json → action_poses[]` 读取，按当前 segment 的 shot_ids 匹配相关动作。将匹配到的 action_poses 写入段故事板输出。至少保留：`id` / `action_name` / `shot_ids` / `action_complexity` / `start_pose` / `motion_process` / `end_pose` / `body_mechanics` / `prop_contact_points` / `timing_note` / `reference_prompt_hint`。无匹配时写入 `WARN: 该段未匹配到 action_poses，seedance-director 回退使用人物动作字段`
7. **★ style_injection（v2.0 新增）**：从 `p0_style_bible.json` 读取 main_style / render_medium / shape_language / style_lock_block / forbidden_styles，写入每个 segment 的 `style_injection`
8. **★ spatial_reference（v2.0 新增）**：从 `p3_shot_spatial_references.json` 匹配当前 segment 各 shot_id 的 spatial reference，写入 `spatial_reference`（含 camera / spatial_layout / asset_locks / deformation_guards / negative_prompt）
9. **★ object_locks_applied（v2.0 新增）**：从 `p3_shot_spatial_references[].object_lock_inheritance.lock_ids` 汇总去重
10. **★ duration_policy（v2.0 新增）**：从 `p1_script.json` 读取每镜的 narrative_duration_sec / generation_duration_sec / editorial_handle_sec
11. **★ arrow_storyboard_ref（v2.0 新增）**：从 `p3_arrow_storyboards.json` 匹配 shot_id，记录引用路径（只作为 continuity reference，不将完整 panel 文字塞入视频 prompt）

### 输出格式（兼容 seedance-director v6.0）

```
SEGMENT {segment_id}
DURATION: {segment_duration_s}s | GENERATION_DURATION: {generation_duration_sec}s
SHOTS: {shot_id_start}-{shot_id_end}
EMOTION_CURVE: [{e1}, {e2}, {e3}, {e4}, {e5}]

CHARACTERS:
  - {char_name}: {seed_words} (hex: {hex_colors})

SCENE:
  - {scene_name}: {seed_words}

SHOT_DETAILS:
  - #{shot_id}: SIZE={shot_size} | CAM={camera} | BEAT={beat} | EMOTION={emotion} | REF={ref_frame_path}

ACTION_POSES:
  - {action_id}: {action_name} | complexity={action_complexity} | shots={shot_ids}
    start: {start_pose}
    process: {motion_process 简写}
    end: {end_pose}

★ STYLE_INJECTION (v2.0):
  style_bible_ref: {p0_style_bible.json}
  main_style: {main_style}
  render_medium: {render_medium}
  shape_language: {shape_language}
  style_lock_block: {style_lock_block}
  forbidden_styles: {forbidden_styles}

★ SPATIAL_REFERENCE (v2.0):
  spatial_reference_ref: {p3_shot_spatial_references.json#shot_id}
  camera: {camera info}
  spatial_layout: {foreground / midground / background / barriers / char_pos / prop_pos}
  asset_locks: {lock_ids}
  deformation_guards: {deformation_guards}
  negative_prompt: {spatial_negative_prompt}

★ OBJECT_LOCKS_APPLIED (v2.0):
  - {lock_id}: {asset_name} (risk={risk_level})

★ DURATION_POLICY (v2.0):
  narrative_duration_sec: {N}
  generation_duration_sec: {N}
  editorial_handle_sec: {N}
  reason: {duration_policy_reason}

★ ARROW_STORYBOARD_REF (v2.0):
  ref: {p3_arrow_storyboards.json#shot_id}
  (continuity reference only, not injected as prompt text)
```

---

## 数据校验报告输出格式

```markdown
## Segment Storyboard 数据校验报告

### 综合判定：✅ PASS / ⚠️ WARN / ⛔ BLOCK

### Level 1 阻断检查
| # | 检查项 | 判定 | 备注 |
|---|--------|:--:|------|
| L1-1 | 输入文件存在 | ✅ | project_index.json 已找到 |
| ... | ... | ... | ... |

### Level 2 警告检查
| # | 检查项 | 判定 | 备注 |
|---|--------|:--:|------|
| L2-1 | 角色资产非空 | ✅ | 2 个角色 |
| ... | ... | ... | ... |

### Level 3 统计摘要
| 统计项 | 值 |
|--------|----|
| 总镜数 | 7 |
| 总段数 | 2 |
| ... | ... |
```

---

## 错误处理

- `project_index.json` 不存在 → ⛔ 报错"项目索引未找到"
- `phases.p2.status` 不是 `completed` → ⛔ 报错"Phase 2 未完成"
- `phases.p3.status` 不是 `completed` → ⛔ 报错"Phase 3 未完成"
- Phase 2/3 输出文件缺失 → ⛔ 报错"阶段输出文件未找到，请按 project_index.json 检查路径或重跑对应 Phase"
- 版本不兼容 → ⛔ 报错，不继续组装
- L2 警告 → ⚠️ 输出警告，继续组装，标注风险字段

## Metrics

每次调用后记录：
- `{skill}: {validation_result}, {l1_fail_count}, {l2_warn_count}, {total_shots}, {total_segments}`
- **v2.0 新增**：`data_contract_version`, `style_bible_status`, `spatial_ref_coverage`, `object_lock_count`, `segments_with_injection`
