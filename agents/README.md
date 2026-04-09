# Agents

这个目录存放 `docs-sync-check` 的界面元数据文件，供支持技能列表、技能卡片和默认提示词的客户端读取。

## 文件

- `openai.yaml`：定义该 skill 的显示名、简短说明和默认提示词。

## 维护说明

- 当 `SKILL.md` 的定位、触发场景或默认使用方式发生变化时，同步检查 `openai.yaml` 是否仍然准确。
- 如需调整 UI 展示文案，优先修改 `openai.yaml`，并同步更新上层 `README.md` 的说明。

## 最近变更

- 2026-04-09：新增 `openai.yaml`，用于发布 `docs-sync-check` 的 UI 元数据。
