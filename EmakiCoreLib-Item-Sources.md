# EmakiCoreLib Item Sources

物品源系统负责把“一个配置字符串”转换成“可识别、可创建、可比对的物品来源”。

## 为什么需要物品源抽象

因为项目里的物品不只来自原版：

- 可能来自 Vanilla
- 可能来自 MMOItems
- 可能来自 NeigeItems
- 可能来自 CraftEngine

如果没有统一抽象，配方、材料、GUI、装配系统都会被不同插件的格式拖散。

## 当前支持的来源类型

| 类型 | 典型写法 |
| --- | --- |
| Vanilla | `diamond_sword` |
| MMOItems | `mi-sword:cutlass` |
| NeigeItems | `ni-example_item` |
| CraftEngine | `ce-namespace:item_id` |

## 当前运行时行为

- CoreLib 默认一定能处理原版来源
- 其他来源由外部解析器注册进来
- Forge 会在启动时把自己的外部物品来源解析器接入 CoreLib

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
- 物品源一旦用于配方和材料，就要在重载后检查依赖插件是否仍然可用

## 配合阅读

- 装配系统： [CoreLib Item Assembly](CoreLib-Item-Assembly)
- Forge 配方： [EmakiForge Recipes](EmakiForge-Recipes)
- Forge 材料： [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints)
