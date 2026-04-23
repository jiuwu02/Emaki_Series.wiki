# CoreLib GUI 系统 (GUI System) v3.2.0

本页只说明 `EmakiCoreLib` 当前通用 GUI 层真实支持的模板语法、运行时对象和边界。

如果你在 Forge、Gem 或其他模块的 GUI 文件里看到 `virtual_items`、`texts`、`pages`、`buttons` 之类字段，那是业务模块自己额外读取原始 YAML 的扩展能力，不是 `GuiTemplateParser` 的通用内置 DSL。

## 当前通用层负责什么

- 从各插件自己的 `gui/` 目录加载模板文件
- 把模板解析成 `GuiTemplate`
- 为玩家创建、打开、关闭和跟踪 `GuiSession`
- 按 `GuiRenderer` 返回值或模板默认物品渲染每个槽位
- 在点击、拖拽、关闭时回调 `GuiSessionHandler`
- 通过 `GuiService.openAsync(...)` 先异步准备渲染结果，再回主线程打开背包

## 当前通用层不解析什么

以下字段或设计在当前 CoreLib 通用层里都不是内置能力：

- `virtual_items`
- `item_ref`
- `pages`
- `buttons`
- `texts`
- `size`
- `render_mode`
- `default_sound`
- `positions`
- `material`
- `name`
- `name_dynamic`
- `lore_dynamic`
- `action`
- `condition`
- `fallback_item`
- `fallback_name`
- `accept_filter`
- `deny_filter`

如果某个模块文档里使用了这些字段，必须明确写成“该模块自己的扩展配置”，不能再把它们表述成 CoreLib 通用 GUI 语法。

## 模板文件与顶层字段

当前 `GuiTemplateLoader` 会从插件数据目录下的 `gui/` 读取模板。通用模板当前只解析这几个顶层字段：

| 字段 | 当前语义 |
| ---- | ---- |
| `id` | 模板唯一 ID；为空时模板无效 |
| `title` | 背包标题；支持 MiniMessage 文本和运行时替换 |
| `rows` | 行数，默认 `3`，最终会被限制在 `1-6` |
| `slots` | 槽位定义集合 |

当前推荐的通用模板写法：

```yaml
id: recipe_book
title: "<dark_gray>配方图鉴 {page}/{pages}</dark_gray>"
rows: 6

slots:
  recipe_list:
    slots: [0, 1, 2, 3, 4, 5]
    type: recipe_list
    item: "book"
    display_name: "<gray>暂无配方</gray>"
    lore:
      - "<gray>这一页没有更多配方</gray>"

  prev_page:
    slots: [45]
    type: prev_page
    item: "arrow"
    display_name: "<gray>上一页</gray>"
    lore:
      - "<gray>当前页码: <yellow>{page}/{pages}</yellow>"
    sounds:
      click:
        sound: "ui.button.click"
        volume: 1.0
        pitch: 1.0

  close:
    slots: [49]
    type: close
    item: "barrier"
    display_name: "<red>关闭</red>"
```

## 槽位定义规则

### 当前稳定写法

每个 `slots.<key>` 当前推荐都写成一个对象，并至少包含：

- `slots`
- `item` 或由渲染器完全接管该槽位

例如：

```yaml
slots:
  confirm:
    slots: [34]
    type: confirm
    item: "anvil"
    display_name: "<green>确认</green>"
```

### `slots` 位置语法

`SlotParser` 当前支持：

- 单个数字：`13`
- 范围字符串：`"0-8"`
- 逗号混合：`"0-3,5,7-8"`
- YAML 列表：`[10, 11, 12]`

当前**不支持**旧文档里写过的这些别名：

- `corners`
- `edges`
- `border`
- `center`

### 位置不再写在 key 上

当前 parser 不会把：

- `"13": { ... }`
- `"0-8": { ... }`

这种 map key 当作位置语法来解析。位置必须写在每个槽位对象内部的 `slots:` 字段里。

### 重叠槽位的实际行为

当前 `GuiTemplate` 构造时，如果多个定义命中同一个物理槽位，后写入的定义会覆盖前写入的解析结果。Wiki 不应再宣传不存在的“别名优先级规则”。

## 当前真正会进入 `GuiSlot` 的字段

`GuiSlot` 只保存下面这些内容：

| 字段 | 来源 | 说明 |
| ---- | ---- | ---- |
| `key` | `slots.<key>` 的键名 | 业务层可把它当逻辑槽名 |
| `slots` | `slots.<key>.slots` | 物理槽位列表 |
| `type` | `slots.<key>.type` | 业务层自定义逻辑类型 |
| `item` | `slots.<key>.item` 或可解析的 item source | 默认渲染物品来源 |
| `components` | 由 `ItemComponentParser` 解析 | 名称、Lore、模型、附魔、隐藏组件 |
| `sounds` | `slots.<key>.sounds.*` | 点击音效定义 |

### 物品字段

当前通用层读取的是 `item`，不是 `material`。`item` 会走 `ItemSourceUtil.parse(...)`，因此推荐写法是：

- 原版：`diamond_sword`、`minecraft-diamond_sword`、`mc-diamond_sword`
- MMOItems：`mmoitems-sword:starter`
- ItemsAdder：`itemsadder-my_pack:blade`
- NeigeItems：`neigeitems-rare_core`
- Nexo：`nexo-my_blade`
- CraftEngine：`craftengine-my_item`

注意：在 GUI `item` 字段里，原版物品同样不再推荐写 `minecraft:diamond_sword` 这种冒号形式。

### 文本与组件字段

当前 `ItemComponentParser` 真正支持的字段只有这些：

| 字段 | 说明 |
| ---- | ---- |
| `display_name` | MiniMessage 显示名 |
| `lore` | Lore 列表；配置为空会清空 Lore |
| `item_model` / `item-model` | 1.21 物品模型键 |
| `custom_model_data` / `custommodeldata` | 兼容旧写法的模型数据 |
| `enchantments` | 附魔映射或字符串列表 |
| `hidden_components` | 隐藏组件列表 |
| `hide_tooltip` / `hide-tooltip` / `tooltip_display` | 隐藏 tooltip 的兼容入口 |

当前通用层**不解析**：

- `name`
- `amount`
- `enchant_glow`
- `flags`
- `name_dynamic`
- `lore_dynamic`

### 音效字段

当前点击音效配置路径是：

- `sounds.click`
- `sounds.left_click`
- `sounds.right_click`

每个音效定义支持：

- `sound` 或 `type` 或 `key`
- `volume`
- `pitch`

也可以直接写成紧凑字符串，例如 `ui.button.click-1-1.2`。

## `type` 与自动补全规则

业务模块通常通过 `type` 来识别逻辑槽位。当前 `GuiTemplate.slotsByType(...)` 也只按 `type` 匹配，因此如果你要依赖这个 API，最好显式写出 `type`。

为了兼容现有模块，`GuiTemplateParser` 只会为少数固定键自动补 `type`：

| 槽位键 | 自动补成的 `type` |
| ---- | ---- |
| `blueprint_inputs` | `blueprint_inputs` |
| `target_item` | `target_item` |
| `required_materials` | `required_materials` |
| `optional_materials` | `optional_materials` |
| `recipe_list` | `recipe_list` |
| `capacity_display` | `capacity_display` |
| `prev_page` | `prev_page` |
| `next_page` | `next_page` |
| `close` | `close` |
| `confirm_button` | `confirm` |

除此之外，不要假设 CoreLib 会自动识别你的自定义键名。

## 运行时对象

### `GuiTemplate`

当前 `GuiTemplate` 负责：

- 暴露 `id()`、`title()`、`rows()`
- 通过 `slots()` 返回逻辑槽位映射
- 通过 `slot(key)` 按键名取槽位
- 通过 `resolvedSlotAt(inventorySlot)` 取物理槽位对应的 `ResolvedSlot`
- 通过 `slotsByType(type)` 找出所有同类型槽位

`ResolvedSlot` 当前包含三项：

- `definition`: 当前命中的 `GuiSlot`
- `inventorySlot`: 实际物理槽位
- `slotIndex`: 该定义内的第几个槽位索引

### `GuiSession`

当前 `GuiSession` 提供的核心能力包括：

- `open()`
- `refresh()`
- `renderSlots()`
- `applyRenderedSlots(...)`
- `replaceReplacements(...)`
- `putReplacement(...)`
- `replacements()`
- `template()`
- `viewer()`
- `getInventory()`

当前源码里并没有旧文档里写过的这些 API：

- `setItem(...)`
- `updateDynamicText(...)`
- `batchUpdate(...)`
- `getPlayerId()`
- `getState()`

### `GuiSessionHandler`

当前处理器接口只有这几个回调：

```java
public interface GuiSessionHandler {
    default void onSlotClick(GuiSession session, InventoryClickEvent event, GuiTemplate.ResolvedSlot slot) {}
    default void onPlayerInventoryClick(GuiSession session, InventoryClickEvent event) {}
    default void onDrag(GuiSession session, InventoryDragEvent event) {}
    default void onClose(GuiSession session, InventoryCloseEvent event) {}
}
```

当前并没有：

- `onOpen(...)`
- `onClick(GuiSession, int, GuiClickType)`
- `onContentChange(...)`
- `onTick(...)`

`GuiSessionHandler.isBlockedTransfer(event)` 仍然可以作为拦截 Shift 点击、双击收集等快捷操作的辅助方法。

### `GuiClickType`

当前点击类型枚举只有：

- `CLICK`
- `LEFTCLICK`
- `RIGHTCLICK`

Wiki 不应再列出 `SHIFT_LEFT`、`MIDDLE_CLICK`、`DROP_KEY` 等并不存在于当前枚举中的值。

## 打开与渲染 GUI 的当前方式

当前通用打开流程基于 `GuiOpenRequest`、`GuiService`、`GuiRenderer`：

```java
GuiTemplate template = guiTemplateLoader.get("recipe_book");
if (template == null) {
    return;
}

GuiOpenRequest request = new GuiOpenRequest(
        plugin,
        player,
        template,
        Map.of("page", 1, "pages", 5),
        itemSourceService::createItem,
        (session, slot) -> {
            if (slot != null && "recipe_list".equals(slot.definition().type())) {
                return renderRecipeEntry(session, slot);
            }
            return null; // 返回 null 时回退到模板默认 item + components
        },
        new GuiSessionHandler() {
            @Override
            public void onSlotClick(GuiSession session, InventoryClickEvent event, GuiTemplate.ResolvedSlot slot) {
                event.setCancelled(true);
                handleClick(session, event, slot);
            }
        }
);

guiService.open(request);
```

如果你要先异步准备渲染结果，再打开界面，当前用的是：

```java
guiService.openAsync(request);
```

这里的异步能力来自 `GuiService.openAsync(...)` 和 `AsyncGuiRenderer`，不是模板里的 `render_mode` 开关。

## 动态文本的当前做法

当前动态文本依赖 replacements + `refresh()`，而不是旧文档里的 `name_dynamic`、`lore_dynamic` 或 `updateDynamicText(...)`。

也就是说，当前通用做法是：

1. 用 `{placeholder}` 写 `title`、`display_name`、`lore`
2. 在会话里通过 `putReplacement(...)` 或 `replaceReplacements(...)` 更新值
3. 调用 `refresh()` 重新渲染

## 对业务模块文档最重要的边界

当你在写 Forge、Gem、Strengthen、Cooking 或其他模块的 Wiki 时，应该遵守这条边界：

1. `EmakiCoreLib-GUI-System.md` 只描述通用层当前真实支持的字段和 API。
2. 模块自己扩展读取的原始 YAML 字段，必须写在该模块自己的页面里。
3. 不要把某个模块的扩展字段再反向抬升成“CoreLib 通用能力”。

这也是为什么当前 Forge 文档里可以出现 `virtual_items.recipe_entry` 或 `pages.document.buttons.*`，但 CoreLib 通用页不能再把它们写成标准 DSL。

## 相关页面

- [动作系统](./EmakiCoreLib-Action-System.md)
- [物品源](./EmakiCoreLib-Item-Sources.md)
- [Forge GUI 模板](./EmakiForge-GUI-Templates.md)
- [Strengthen 工作流](./EmakiStrengthen-Workflow.md)
