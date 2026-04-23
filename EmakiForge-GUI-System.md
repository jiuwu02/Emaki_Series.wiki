# EmakiForge GUI System

> [!IMPORTANT]
> Forge 当前可用且持续维护的 GUI 文档已经合并到 [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)。如果你正在配置当前版本，请优先阅读新页。

## 当前应该看哪一页

请优先查看：

1. [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)
2. [EmakiForge-Workflow](./EmakiForge-Workflow.md)
3. [EmakiForge-Recipes](./EmakiForge-Recipes.md)

这三页分别负责：

- 当前默认 GUI 文件与槽位
- 玩家实际锻造流程
- 配方与 GUI 输入之间的对应关系

## 当前默认 Forge GUI 文件

```text
plugins/EmakiForge/gui/
├── editor_gui.yml
├── forge_gui.yml
└── recipe_book.yml
```

## 当前最关键的两个玩家界面

### `forge_gui.yml`

当前默认是 5 行 GUI，核心槽位包括：

- `blueprint_inputs`: `10, 19`
- `capacity_display`: `16`
- `required_materials`: `20, 11, 29`
- `optional_materials`: `13, 14, 22, 23, 31, 32`
- `confirm`: `34`

需要特别注意：当前默认 `forge_gui.yml` 没有单独声明 `target_item` 逻辑槽位，`25` 号位仍在 `core_frame` 区域里，不能再按旧 Wiki 把它写成固定的“目标物品槽”。

### `recipe_book.yml`

当前默认是 6 行 GUI，核心槽位包括：

- `recipe_list`: `0-44`
- `prev_page`: `45`
- `close`: `49`
- `next_page`: `53`
