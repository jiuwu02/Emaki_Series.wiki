# EmakiCoreLib Item Sources

物品源系统负责把“一个配置字符串”转换成“可识别、可创建、可比对的物品来源”。

## 为什么需要物品源抽象

因为项目里的物品不只来自原版：

- 可能来自 Vanilla
- 可能来自 MMOItems
- 可能来自 ItemsAdder
- 可能来自 Nexo
- 也可能来自你自己注册进来的外部物品源

如果没有统一抽象，配方、材料、GUI、装配系统都会被不同插件的格式拖散。

## 当前支持的来源类型

| 类型 | 规范写法 | 可解析简写 | 当前状态 |
| --- | --- | --- | --- |
| Vanilla | `diamond_sword` 或 `minecraft-diamond_sword` | `v-diamond_sword` | 内建完整支持 |
| MMOItems | `mmoitems-sword:cutlass` | `mi-sword:cutlass` | 内建完整支持 |
| ItemsAdder | `itemsadder-my_pack:obsidian_blade` | `ia-my_pack:obsidian_blade` | 内建完整支持 |
| Nexo | `nexo-blazing_edge` | `no-blazing_edge` | 内建完整支持 |
| CraftEngine | `craftengine-my_namespace:obsidian_blade` | `ce-my_namespace:obsidian_blade` | 内建完整支持 |
| NeigeItems | `neigeitems-weapon_blade` | `ni-weapon_blade` | 内建完整支持 |

## 当前运行时行为

- CoreLib 默认一定能处理原版来源
- CoreLib 内建会尝试接入 `MMOItems`、`ItemsAdder`、`Nexo`、`CraftEngine`、`NeigeItems`
- `ItemsAdder` 会等待官方 `ItemsAdderLoadDataEvent` 之后再进入可用状态
- `Nexo` 会等待官方 `NexoItemsLoadedEvent` 之后再进入可用状态
- `CraftEngine` 会在官方 `CraftEngineReloadEvent` 后刷新可用状态
- `NeigeItems` 会在官方 `PluginReloadEvent.Post` 后刷新可用状态
- 如果依赖插件不存在、API 版本不兼容或其数据尚未完成加载，CoreLib 会优雅降级并在控制台给出状态日志
- 物品源本身只负责提供基础 `ItemStack`
- 后续名称修改、Lore 修改、展示层叠与发放流程仍然交给 CoreLib 现有的 Item Assembly / Action 链继续处理

## 物品源在项目中的用途

- 配方目标物品
- 材料定义
- 蓝图定义
- GUI 默认物品
- 装配系统的底材来源

## 物品源系统解决的核心问题

### 识别

从一个真实 `ItemStack` 反推出它属于哪个来源。

### 创建

从一个来源描述重新生成目标物品。

### 匹配

让业务层不用知道外部插件 API，就能比较“这个物品是不是我想要的那个来源”。

## 配置建议

- 对纯示例配置，优先使用原版物品，减少外部依赖
- 对正式服内容，只有在确实需要外部生态能力时再接入第三方物品源
- 新配置优先使用完整前缀，例如 `mmoitems-`、`itemsadder-`、`nexo-`、`craftengine-`、`neigeitems-`
- `ItemsAdder` 的标识符应使用 `namespace:item_id`
- `Nexo` 的标识符应使用该物品在 Nexo 中的 `item_id`
- `ItemsAdder` 与 `Nexo` 当前也支持 `ia-` / `no-` 简写解析，但对外文档和新配置仍建议使用完整前缀
- `CraftEngine` 与 `NeigeItems` 当前虽然能解析 `ce-` / `ni-`，但新配置仍建议写完整前缀，方便后续统一维护
- 物品源一旦用于配方和材料，就要在重载后检查依赖插件是否仍然可用
- 如果控制台出现“物品源桥未启用”或“等待外部物品注册完成”的提示，先确认依赖插件版本、加载顺序和资源是否已完成构建
- 如果你要继续改名称和 Lore，不需要在物品源层额外处理，直接让 Item Assembly 或 `edititem` 动作继续接管即可

## 配合阅读

- 装配系统： [CoreLib Item Assembly](CoreLib-Item-Assembly)
- Forge 配方： [EmakiForge Recipes](EmakiForge-Recipes)
- Forge 材料： [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints)
