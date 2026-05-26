# SubAgent 执行通用规范（v4.2.5）

> 本文件定义所有 Phase 的 SubAgent 执行流程。各 Phase 文件引用本规范，不再重复书写。

---

## 通用执行流程

适用于 Phase 0-5（Phase 6 在主会话执行，不走 SubAgent）。

### 主会话职责

1. 读取 `project_index.json`，确认上一 Phase 已完成
2. Spawn SubAgent：使用 `Agent` 工具，`description` 标注 Phase 编号，`prompt` 含项目路径和 Phase 指令，`subagent_type="general-purpose"`（详见下方"SubAgent 调用方法"章节）
3. 等待 SubAgent 返回摘要
4. 接收摘要后，**不保留** Phase X 完整输出，只保留 1-2 句摘要

### SubAgent 职责

1. 接收 task，解析 Phase 编号和项目路径
2. Read `project_index.json` → 获取上一 Phase 输出文件路径
3. Read 上一 Phase 输出文件 → 获取输入数据
4. 执行 Phase X 逻辑（调用子技能）
5. Write 本 Phase 输出文件 → 写入 `{project_root}/`
6. Update `project_index.json` → 标记本 Phase 完成
7. 返回摘要给主会话（格式："✅ Phase X 完成，{关键指标}"）

---

## 各 Phase 输出文件对照表

| Phase | 输出文件 | 输出格式 | 说明 |
|-------|----------|---------|------|
| 0 | `p0_strategy.json` | JSON | 选题/品类/画幅/时长/竞品分析 |
| 1 | `p1_script.md` | Markdown | 剧本（人类可读） |
| 1 | `p1_script.json` | JSON（可选） | 机器读，字段与 .md 对应 |
| 2 | `p2_assets.json` | JSON | 角色/场景/种子词/资产清单 |
| 3 | `p3_storyboard.json` | JSON | 分镜数据（机器读，不含格式） |
| 3 | `p3_storyboard_full.md` | Markdown | 22 列全息分镜总表（人类审阅） |
| 4 | `p4_prompts.json` | JSON | 视频提示词包（A-F 六类模板） |
| 5 | `p5_quality_report.md` | Markdown | 质量检查报告（scene-logic-judge + prompt-quality-checklist） |
| 6 | `p6_retrospective.md` | Markdown | 复盘报告（L1 统计 → L2 归因 → L3 预测） |

---

## project_index.json Schema

```json
{
  "project_name": "项目名称",
  "created_at": "2026-05-22T08:00:00Z",
  "updated_at": "2026-05-22T09:00:00Z",
  "phases": {
    "p0": {
      "status": "completed",
      "output_file": "p0_strategy.json",
      "completed_at": "2026-05-22T08:30:00Z"
    },
    "p1": {
      "status": "completed",
      "output_file": "p1_script.md",
      "completed_at": "2026-05-22T08:45:00Z"
    },
    "p2": {
      "status": "completed",
      "output_file": "p2_assets.json",
      "completed_at": "2026-05-22T09:00:00Z"
    },
    "p3": {
      "status": "in_progress",
      "output_file": "p3_storyboard.json",
      "completed_at": null
    },
    "p4": { "status": "pending", "output_file": null, "completed_at": null },
    "p5": { "status": "pending", "output_file": null, "completed_at": null },
    "p6": { "status": "pending", "output_file": null, "completed_at": null }
  }
}
```

**status 枚举**:
- `pending`: 未开始
- `in_progress`: 进行中
- `completed`: 已完成
- `failed`: 失败（需要重试）

---

## 上下文瘦身规则

### 主会话保留内容（每 Phase 完成后）

```
✅ Phase X 完成
输出：{output_file}
关键指标：{summary}
```

**示例**:
```
✅ Phase 3 完成
输出：p3_storyboard_full.md
关键指标：共 15 镜，30s，情绪曲线 [3,5,7,8,6,4]
```

### SubAgent 返回摘要格式

**成功**:
```
✅ Phase X 完成，{关键指标1}，{关键指标2}
```

**失败**:
```
❌ Phase X 失败：{错误原因}
```

**需要用户判断**:
```
⚠️ Phase X 完成，需要用户确认：{确认项}
```

---

## Phase 3 分镜表特殊处理

Phase 3 生成的 22 列全息分镜总表是**上下文最大元凶**（15镜 × 22列 ≈ 3000-5000 tokens）。

### 输出双文件

1. **`p3_storyboard.json`**（机器读）
   - 纯 JSON，无 Markdown 格式
   - 每镜一个对象，包含 22 个字段
   - Phase 4 SubAgent 通过 `read` 获取

2. **`p3_storyboard_full.md`**（人类审阅）
   - Markdown 表格，22 列全息分镜总表
   - 主会话展示**分页样本**（前 3 镜 + 后 2 镜）
   - 完整数据在文件中，用户可要求查看指定镜号

### 主会话展示规则

```
✅ Phase 3 完成，共 N 镜，M 秒

分镜表样本（前 3 镜）：
| 镜号 | 时长 | 情绪值 | ... |
|------|------|--------|-----|
| 1    | 5s   | 3      | ... |
| 2    | 8s   | 5      | ... |
| 3    | 6s   | 7      | ... |

分镜表样本（后 2 镜）：
| 镜号 | 时长 | 情绪值 | ... |
|------|------|--------|-----|
| 14   | 4s   | 6      | ... |
| 15   | 7s   | 4      | ... |

完整分镜表：`p3_storyboard_full.md`
```

---

## SubAgent 调用方法（WorkBuddy Agent 工具）

> v4.2.5 更新：以下案例使用 WorkBuddy 实际 `Agent` 工具 API，替代旧版 `sessions_spawn` 伪代码。

### 主会话

主会话通过 WorkBuddy `Agent` 工具 spawn SubAgent：

```
Agent(
  description="Phase 3 分镜参考帧生成",
  prompt="执行 video-ad-pipeline Phase 3，项目路径：{project_root}。读取 project_index.json 获取 p2 输出，完成后写入 p3_storyboard.json 并更新 project_index.json。",
  subagent_type="general-purpose",
  run_in_background=false
)
```

关键参数说明：
- `description`: 简短描述（3-5 词），用于任务列表标识
- `prompt`: 自包含任务指令，含项目路径和 Phase 编号
- `subagent_type`: 使用 `general-purpose`（可读写文件，调用子技能）；纯探索任务用 `Explore`
- `run_in_background`: `false`（默认）同步等待返回；`true` 后台运行（Phase 4 ≥5 组并行时用）
- `model`: 可选 `default` / `lite` / `reasoning`，复杂 Phase（如 Phase 2/3）建议 `reasoning`

### SubAgent 执行流程

SubAgent 收到 prompt 后执行以下标准流程：

1. 解析 Phase 编号和项目路径
2. `Read` 读取 `{project_root}/project_index.json` → 获取上一 Phase 输出文件路径
3. `Read` 读取上一 Phase 输出文件 → 获取输入数据
4. 调用对应子技能（`Skill` 工具）执行 Phase 逻辑
5. `Write` 写入本 Phase 输出文件到 `{project_root}/`
6. `Edit` 更新 `project_index.json` → 标记本 Phase `status: "completed"` + `completed_at`
7. 返回摘要给主会话（1-2 句，不含完整输出）

---

## 常见问题

### Q: SubAgent 失败怎么办？
A: `project_index.json` 中标记 `status: "failed"`，主会话提示用户，询问是否重试。

### Q: 用户想修改上一 Phase 的输出怎么办？
A: 用户直接编辑文件（如 `p2_assets.json`），然后主会话重新 spawn 当前 Phase SubAgent。

### Q: Phase 6 为什么在主会话执行？
A: Phase 6 需要跨项目访问 `p6_retrospective.md`（多个项目），SubAgent 隔离后无法访问其他项目的文件。

### Q: 上下文瘦身会不会丢失重要信息？
A: 不会。完整数据在文件中，后续 Phase 通过 `read` 获取。主会话只保留"索引+摘要"，需要时可以随时 `read` 完整文件。

---

**版本**: v4.2.5  
**最后更新**: 2026-05-24  
**维护者**: video-ad-pipeline 技能组
