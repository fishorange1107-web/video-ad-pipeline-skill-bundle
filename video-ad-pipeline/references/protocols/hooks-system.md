# Hooks 自动化系统

> video-ad-pipeline Hook系统，在关键事件点自动触发状态更新、重试、上下文瘦身和复盘归档。

---

## 核心 Hook

### 1. onPhaseComplete

**触发时机：** 任一Phase完成（含所有子步骤确认完毕）

**自动操作：**
1. 更新 `project_index.json` 中该Phase的 `status: "completed"` + `completed_at` + `output_file`
2. 更新 `updated_at` 字段
3. 自检：依赖该Phase的下游Phase是否需要标记为pending（查回溯修改协议的影响矩阵）
4. 向用户展示："✅ Phase N 完成。已自动保存状态。"

```json
// 自动更新的JSON路径
phases.{N}.status = "completed"
phases.{N}.completed_at = "<ISO8601>"
phases.{N}.output_file = "<phase-output-file>"
updated_at = "<ISO8601>"
```

---

### 2. onFailRetry

**触发时机：** 任一 Phase SubAgent 失败，或 Phase 5 质量验证出现可自动修复的阻断项

**自动操作：**
1. 查失败/阻断原因，定位受影响的 Phase 和输出文件
2. 若属于可自动修复问题，应用最小修复并重跑对应检查
3. 自动重试最多2次
4. 仍失败→在 `project_index.json` 标记 `status: "failed"`，向用户展示失败原因和建议处理方式

```
Phase X FAIL / Gate FAIL
  ↓ 定位原因+最小修复+重试(1)
  ↓ 仍FAIL→再次修复+重试(2)
  ↓ 仍FAIL→标记failed+通知用户
  ↓ PASS→更新project_index.json并继续
```

---

### 3. onContextThreshold

**触发时机：** 上下文使用率达到80%

**自动操作：**
1. 自动执行 `/save-session`（如环境支持）
2. 提醒用户："上下文使用率已达80%，建议保存进度后 /compact"
3. 将当前Phase编号+未完成组写入 `project_index.json` 的 `open_issues` 字段

---

### 4. onAssetChange

**触发时机：** `assets/` 目录下任一JSON文件被修改

**自动操作：**
1. 查修改影响矩阵，确定哪些下游Phase受影响
2. 将受影响的Phase状态重置为 `pending`
3. 向用户展示："检测到 assets/{文件名} 变更。受影响Phase: {列表}。已自动标记为待重跑。"

```
assets/CHAR_MANGO.json 变更
  ↓ 扫描依赖矩阵
  ↓ Phase 3→pending, Phase 4→pending, Phase 5→pending, Phase 6→pending
  ↓ 通知用户 + 更新project_index.json
```

---

## v3.4 新增：SubAgent 并行化 Hook

### onPhaseParallel

**触发时机：** Phase 4 进入批量生成模式（5组以上）

**自动操作：**
1. 将A/B/C/D/E五组分叉为5个独立 SubAgent（context: fork）
2. 并行执行生成+自动3项优化+@引用完整性注入+SSCP/CSLV执行
3. 汇总结果展示给用户

```
主会话：Step 4.0 路由确认
    ↓
├─ fork-A: 组A 7元素生成 + 优化 + SSCP/CSLV
├─ fork-B: 组B 7元素生成 + 优化 + SSCP/CSLV
├─ fork-C: 组C 7元素生成 + 优化 + SSCP/CSLV
├─ fork-D: 组D 7元素生成 + 优化 + SSCP/CSLV
└─ fork-E: 组E 7元素生成 + 优化 + SSCP/CSLV
    ↓ 全部返回
主会话：汇总展示 → 用户统一确认
```

### onPipelineComplete

**触发时机：** Phase 5 交付完成或 Phase 6 复盘完成

**自动操作：**
1. 归档本项目的提示词包、质量报告和关键 Gotchas
2. 若用户要求复盘，调用 `pipeline-retrospective`
3. 将用户勾选的改进项写回对应 skill / phase 文档 / config

---

## Hook 配置说明

Hooks 由 pipeline SKILL.md 在运行时按需激活：

```yaml
# SKILL.md frontmatter 示例
hooks:
  onPhaseComplete: true
  onFailRetry: true
  onContextThreshold: true
  onAssetChange: true
  onPhaseParallel: true   # v3.4 新增
  onPipelineComplete: true
```

所有Hook默认激活。可通过 `phases.{N}.hooks` 按Phase粒度覆盖。
