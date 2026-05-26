# Schema 文件说明

此目录存放 video-ad-pipeline 的系统级格式定义。与 `config.json`（用户项目配置）分离管理。

## 文件列表

| 文件 | 用途 | 修改者 |
|------|------|:--:|
| `phase3-schema.json` | Phase 3 分镜参考帧字段定义+排版配置 | 系统维护 |
| (预留) `phase4-schema.json` | Phase 4 视频提示词输出格式 | 未来版本 |
| (预留) `state-schema.json` | 项目状态 JSON 格式 | 未来版本 |

## 与 config.json 的关系

```
config.json         → 用户项目配置（品牌/平台/时长/风格/模式）
schemas/*.json      → 系统 Schema 定义（字段/排版/格式）
```

**关键规则**：
- Schema 文件是**只读**的，用户不应手动修改
- 版本升级时 Schema 文件随 SKILL.md 一起更新
- config.json 中不再内嵌任何 Schema 定义
- Phase 3 启动时读取 `schemas/phase3-schema.json` 而非 `config.json.phase3_reference_frame_schema`

## 版本管理

- `_schema_version` 字段标识格式版本
- `_compatibility` 字段标注最低兼容的 pipeline 版本
- 修改 Schema 时递增 `_schema_version`，更新 `_compatibility`
