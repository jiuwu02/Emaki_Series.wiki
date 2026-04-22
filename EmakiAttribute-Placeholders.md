# EmakiAttribute 占位符

本页列出 EmakiAttribute 通过 PlaceholderAPI 注册的所有可用占位符。

## 前置要求

- 安装 [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) 插件
- 安装 EmakiAttribute 插件
- 服务器启动后，PlaceholderAPI 会自动识别并加载这些扩展

## 占位符标识符

所有属性相关的占位符都使用统一的前缀：

```
%emakiattribute_...%
```

## 基础属性占位符

读取实体或物品上某个属性的当前值。

**格式：**
```
%emakiattribute_<属性ID>%
```

**参数：**

| 参数       | 说明                   | 示例                              |
| ---------- | ---------------------- | --------------------------------- |
| `<属性ID>` | 要查询的属性ID（小写） | `physical_attack`、`dodge_chance` |

**使用示例：**

```yaml
# 记分板标题
title:
  title: "攻击力: %emakiattribute_physical_attack%"
  subtitle: "防御力: %emakiattribute_physical_defense%"
```

```
# 聊天格式
<player_name> 的暴击率: %emakiattribute_physical_crit_rate%
```

**返回值类型：** 数字（Double）

**特殊说明：**
- 如果属性不存在，返回 `0`
- 如果目标不是有效实体/物品，返回 `0`
- 数值会根据配置的数字格式化规则显示（如保留1位小数）

## 战斗力占位符

计算实体的综合战斗力评分。

**格式：**
```
%emakiattribute_power%
```

**使用示例：**

```
# 玩家列表显示
玩家: %player_name% | 战斗力: %emakiattribute_power%
```

**返回值类型：** 数字（Double）

**说明：**
- 战斗力是根据所有属性的加权计算得出的综合数值
- 具体的计算公式由 `attribute_balance.yml` 中的配置决定
- 值越高表示整体实力越强

## 资源状态占位符

读取资源（如生命值、法力值）的详细状态信息。

**格式：**
```
%emakiattribute_resource_<资源ID>_<字段>%
```

**参数：**

| 参数       | 说明                          | 可选值       |
| ---------- | ----------------------------- | ------------ |
| `<资源ID>` | 资源ID（如 `health`、`mana`） | 由默认组定义 |
| `<字段>`   | 要查询的字段名称              | 见下方表格   |

**可用字段：**

| 字段名    | 返回内容       | 说明                       |
| --------- | -------------- | -------------------------- |
| `current` | 当前值         | 如当前生命值               |
| `default` | 默认最大值     | 基础上限（不含加成）       |
| `bonus`   | 加成最大值     | 仅装备等带来的额外加成部分 |
| `max`     | 当前实际最大值 | default + bonus            |
| `percent` | 百分比         | current / max × 100        |

当前只接受规范占位符名，不再支持旧别名写法。

**使用示例：**

```yaml
# Boss血条显示
bossbar:
  name: "Boss HP: %emakiattribute_resource_health_current%/%emakiattribute_resource_health_max%"
  progress: "%emakiattribute_resource_health_percent%/100"
```

```
# 法力值显示
法力: %emakiattribute_resource_mana_current% / %emakiattribute_resource_mana_max%
```

**返回值类型：** 数字（Double），百分比字段为 0-100

## 实际应用场景

### 记分板 (Scoreboard)

使用 PlaceholderAPI + HolographicDisplays 或类似插件创建动态记分板：

```
=== 角色面板 ===
生命值: %emakiattribute_resource_health_current%/%emakiattribute_resource_health_max%
法力值: %emakiattribute_resource_mana_current%/%emakiattribute_resource_mana_max%

=== 属性 ===
物理攻击: %emakiattribute_physical_attack%
物理防御: %emakiattribute_physical_defense%
暴击率: %emakiattribute_physical_crit_rate%
闪避率: %emakiattribute_dodge_chance%

=== 综合 ===
战斗力: %emakiattribute_power%
```

### 物品 Lore 显示

在物品描述中嵌入占位符（需要支持PAPI解析的插件配合）：

```yaml
# MMOItems 或 NeigeItems 配置示例
lore:
  - "<gray>攻击力:</gray> <green>%emakiattribute_physical_attack%</green>"
  - "<gray>防御力:</gray> <green>%emakiattribute_physical_defense%</green>"
```

### 聊天前缀

通过聊天格式插件显示玩家属性：

```
[战士 Lv.%player_level%] %player_name% | ⚔%emakiattribute_physical_attack% ❤%emakiattribute_resource_health_current%
```

## 注意事项

1. **大小写不敏感** - 占位符中的属性ID和资源ID会自动转为小写处理
2. **实时更新** - 这些占位符在每次刷新时都会重新计算最新值
3. **性能考虑** - 在高频刷新的场景（如ActionBar每秒更新）中，避免同时使用过多占位符
4. **依赖检查** - 如果 PlaceholderAPI 未安装，这些占位符将不会注册且不会报错

## 与其他插件的兼容性

EmakiAttribute 的占位符可以与其他 PlaceholderAPI 扩展插件配合使用：

- **HolographicDisplays** - 全息图显示
- **TAB** - 玩家列表和标签页
- **CMI** - 自定义消息系统
- **VaultChat** - 聊天格式

只需要确保 PlaceholderAPI 正常工作即可。
