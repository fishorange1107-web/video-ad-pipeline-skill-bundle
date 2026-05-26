# 提示词家族管理协议

> 本文档是 video-ad-pipeline 提示词家族管理系统的完整规范。
> v3.5 新增：跨技能提示词家族同步机制（P2.3）。
>
---

## 家族分类体系

按 **场景原型 × 产品品类 × 风格标签** 三维分类：

| 维度 | 值域 | 示例 |
|------|------|------|
| 场景原型 | Atmosphere / Impact / Reveal / Story / Product | Atmosphere |
| 产品品类 | 酒类 / 美妆 / 家居 / 食品 / 3C / 通用 | 酒类 |
| 风格标签 | KPOP / 电影暗调 / 极简 / Ghibli / 赛博 / 国潮 | KPOP |

**家族命名：** `{场景原型}_{产品品类}_{风格标签}`

---

## 家族库目录结构

```
prompt_library/
├── index.json                       ← 家族索引
├── graveyard/                     ← v3.5 新增：失败案例归档（P0.2）
│   ├── README.md
│   ├── consistency-failures/
│   ├── motion-failures/
│   ├── multi-action-failures/
│   ├── lighting-failures/
│   └── reject-reasons.md
├── Atmosphere_酒类_KPOP/
│   ├── family.json                  ← 家族元数据
│   ├── v1/
│   │   ├── base_prompt.json         ← 基础7元素模板（占位符变量）
│   │   ├── cases/
│   │   │   └── FELIPEGARI_蓝金酒.md ← 成功案例归档
│   │   └── changelog.md
│   └── v2/
│       └── ...
├── Product_美妆_极简/
│   └── ...
└── _shared/                       ← v3.5 强化：所有子 skill 统一引用此处
    ├── antislop_list.md            ← 负面词：所有子 skill 共用
    ├── negative_prompts.md        ← 通用负面提示词
    ├── camera_presets.md          ← v3.5 已更新：基础+进阶+景别术语
    ├── lighting_presets.md        ← 光影方案+三层光模板
    ├── audio_presets.md           ← 氛围+动作分类+时间码绑定
    └── style-quality-modifiers.md ← v3.5 新增：风格/氛围/音频修饰词库
```

---

## 跨技能提示词家族同步机制（P2.3 · v3.5 新增）

> **问题**：`seedance-director` / `seedance2-prompt` / `scene-asset-judge` 各自维护运镜/风格术语，重复且可能不一致。
> **解决**：`prompt_library/_shared/` 是唯一真相源（Single Source of Truth），所有子 skill 强制引用此目录。

### 共享文件清单

| 文件 | 内容 | 引用者 |
|------|------|---------|
| `_shared/camera_presets.md` | 基础+进阶运镜术语（21条）+ 景别术语（6条） | seedance-director / phase4-视频提示词 |
| `_shared/lighting_presets.md` | 5种光影方案 + 三层光模板 | seedance-director / phase4-视频提示词 |
| `_shared/audio_presets.md` | 5种氛围+动作分类 + 时间码绑定 | seedance-director / phase4-视频提示词 |
| `_shared/style-quality-modifiers.md` | 视觉风格+氛围情绪+音频指导修饰词 | seedance2-prompt / seedance-director |
| `_shared/antislop_list.md` | antislop 词表（社区共识） | 所有子 skill |
| `_shared/negative_prompts.md` | 通用负面提示词 | 所有子 skill |

### 子 Skill 引用规范

每个子 skill 的 `SKILL.md` 必须在顶部 `allowed-tools:` 下方声明：

```yaml
shared-refs:
  - prompt_library/_shared/camera_presets.md
  - prompt_library/_shared/lighting_presets.md
  - prompt_library/_shared/audio_presets.md
  - prompt_library/_shared/style-quality-modifiers.md
```

### 同步触发机制（Hooks 集成）

```
_shared/ 中某文件被更新（如 camera_presets.md 新增运镜术语）
    ↓
onSharedUpdate Hook 触发
    ↓
扫描所有子 skill 的 SKILL.md 中的 `shared-refs:` 声明
    ↓
发现引用了该文件的 skill → 自动通知用户：
  "📚 共享库已更新（camera_presets.md），
   seedance-director 的运镜术语已同步。"
    ↓
用户确认 → 更新对应 skill 的引用说明章节
```

### 版本对齐检查（每次 Phase 启动时自动执行）

| 检查项 | 方法 | 失败处理 |
|---------|------|---------|
| `_shared/` 文件版本 | 检查文件头部的 `version:` 字段 | 版本落后 → 提示用户更新 |
| 子 skill 引用存在 | 检查 `shared-refs:` 声明中的文件是否实际存在 | 文件缺失 → 自动从 `prompt_library/_shared/` 复制 |
| 术语一致性 | 抽检：子 skill 中的运镜术语是否在 `_shared/camera_presets.md` 中 | 发现未收录术语 → 追加到 `_shared/` 并提出更新 PR |

### 初始化迁移步骤（v3.5 首次运行）

1. ✅ `camera_presets.md` 已更新（含 dexhunter 完整术语）
2. ✅ `style-quality-modifiers.md` 已创建（P1.2 完成）
3. ⚠️ `seedance-director` SKILL.md 中是否有 `shared-refs:` 声明？→ 如无，需手动添加
4. ⚠️ `seedance2-prompt` SKILL.md 中是否有 `shared-refs:` 声明？→ 如无，需手动添加
5. ⚠️ `scene-asset-judge` SKILL.md 中是否有 `shared-refs:` 声明？→ 如无，需手动添加

---

## 归档协议（Phase 5 交付后或 Phase 6 复盘时触发）

### Step A.1 — 家族匹配

1. 读取当前项目的场景原型路由表（Phase 4 输出）
2. 按 `场景原型 × 产品品类 × 风格标签` 在 `index.json` 中查找匹配家族
3. 匹配结果 → 归入已有 或 创建新家族

### Step A.2 — 归入已有家族

- 差异 ≤30%（仅替换变量）→ 作为新 case 归入 `cases/`
- 差异 >30%（结构性改变）→ 创建新版本 `v{N+1}/`

### Step A.3 — 创建新家族

1. 提取通用模板（产品名/品牌/颜色/尺寸 → 占位符变量）
2. 写入 `base_prompt.json`
3. 当前案例作为首 case
4. 在 `index.json` 注册

### 归档内容清单

| 项目 | 说明 |
|------|------|
| 完整7元素提示词 | EN+ZH 双语JSON |
| 变量替换记录 | 哪些占位符被替换为什么值 |
| 渐进验证路径 | L0→L3 / L2→L3 / 直出 |
| 生成结果描述 | 用户满意度、重试次数、最终效果 |
| 关键教训 | 本案例特有的坑和修复方法 |

---

## 复用协议（Phase 2 完成后，Hooks自动触发）

### Step R.1 — 家族检索

1. 读取项目信息（产品品类 + 风格标签 + 场景原型路由表）
2. 在 `index.json` 中按标签搜索匹配家族
3. 展示匹配结果给用户

### Step R.2 — 复用策略

| 策略 | 操作 | 适用场景 |
|------|------|---------|
| **直接复用** | 加载 `base_prompt.json`，替换占位符变量 | 同品类、同风格 |
| **参考调整** | 加载 `base_prompt.json` 作为起点，按需修改 | 同品类、风格微调 |
| **跨家族组合** | 从多个家族各取部分元素组合 | 复合风格 |
| **不复用** | 从零写 | 全新品类/风格 |

### Step R.3 — 占位符替换

| 占位符 | 替换为 | 来源 |
|--------|-------|------|
| `{{PRODUCT_NAME}}` | 实际产品名 | Phase 1 |
| `{{BRAND}}` | 实际品牌名 | Phase 1 |
| `{{COLOR}}` | 产品主色hex | Phase 2 |
| `{{SIZE}}` | 产品尺寸描述 | Phase 2 |
| `{{CHAR_SEED}}` | 角色种子词 | Phase 2 |
| `{{SCENE_SEED}}` | 场景种子词 | Phase 2 |
| `{{LIGHT_SEED}}` | 光影种子词 | Phase 2 |

---

## index.json 模板

```json
{
  "version": "1.0",
  "last_updated": "2026-05-15",
  "families": [{
    "name": "Atmosphere_酒类_KPOP",
    "path": "Atmosphere_酒类_KPOP/",
    "current_version": 2,
    "tags": ["酒类", "KPOP", "调酒", "氛围", "纯黑背景"],
    "product_categories": ["洋酒", "利口酒", "预调酒"],
    "style_tags": ["KPOP", "简约", "干净"],
    "success_count": 5,
    "total_count": 6,
    "success_rate": 0.83,
    "last_updated": "2026-05-15",
    "avg_api_calls": 3.2,
    "avg_cost_rmb": 1.6
  }]
}
```

## family.json 模板

```json
{
  "name": "Atmosphere_酒类_KPOP",
  "created": "2026-05-15",
  "current_version": 2,
  "scene_prototype": "Atmosphere",
  "product_category": "酒类",
  "style_tags": ["KPOP", "简约", "干净"],
  "common_elements": {
    "background": "pure black background",
    "lighting": "spotlight from above, no ambient light",
    "camera_default": "slow push-in or orbit",
    "audio_default": "ASMR pouring sound + subtle music"
  },
  "variable_slots": ["PRODUCT_NAME", "BRAND", "COLOR", "SIZE", "CHAR_SEED", "SCENE_SEED", "LIGHT_SEED"],
  "validation_shortcut": "L2",
  "version_history": [],
  "stats": {
    "success_count": 5,
    "total_count": 6,
    "common_fixes": ["追加3次尺寸锚定", "手部改为俯拍"]
  }
}
```

---

## v3.5 新增：相似度去重检查

Phase 4 生成提示词前，先与家族库做相似度匹配：

```
新提示词 → 家族库相似度计算
    ↓
相似度 >80%？→ 标记为"可复用"，展示已有成功案例
相似度 50-80%？→ 提供"参考调整"建议
相似度 <50%？→ 正常生成
```

相似度计算维度：产品品类(20%) + 风格标签(20%) + 场景原型(20%) + 种子词重叠(20%) + 7元素结构(20%)

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v3.5 | 2026-05-15 | 新增：跨技能提示词家族同步机制（P2.3）；`prompt_library/_shared/` 强化；新增 `style-quality-modifiers.md` 引用 |
| v3.4 | 2026-05-14 | 新增：相似度去重检查 + 音效预设 `audio_presets.md` |
| v3.3 | 2026-05-14 | 新增：提示词家族管理（归档+复用） |
