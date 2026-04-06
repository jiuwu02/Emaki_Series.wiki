# EmakiAttribute Integrations

`EmakiAttribute` 当前主要和 PlaceholderAPI、MMOItems、MythicMobs、CoreLib 动作系统协作。

## PlaceholderAPI

安装 PlaceholderAPI 后，Attribute 会注册 `emakiattribute` 变量前缀。

### 常见变量

- `%emakiattribute_power%`
- `%emakiattribute_physical_attack%`
- `%emakiattribute_resource_health_current%`
- `%emakiattribute_resource_mana_percent%`

## MMOItems

MMOItems 集成用于把装备上的 Stat 映射为 Emaki 属性贡献。

### 当前行为特点

- 只会读取那些明确配置了 `mmoitems_stat` 的属性
- 主手、副手、四件护甲都会参与统计
- 读取失败时给出桥接警告，而不是直接让插件崩溃

### 适合什么时候启用

- 你已经有 MMOItems 装备生态
- 你想让装备数值进入 Emaki 伤害体系

## MythicMobs

MythicMobs 集成主要解决：

- Mythic 怪物自身属性进入 Emaki 快照
- 条件判断中直接读取属性或资源
- 在 Mythic 技能里显式调用 Emaki 的伤害结算

### 当前支持的机制名

- `emaki_damage`
- `emakiattribute_damage`
- `attribute_damage`

### 当前支持的条件名

- `emaki_attribute`
- `emakiattribute_attribute`
- `attribute_value`
- `attribute_resource`

## CoreLib 动作系统

Attribute 会向动作系统额外注册一个属性伤害动作，方便配置驱动地触发 Emaki 伤害。

这意味着业务层可以在动作模板里直接调用属性伤害，而不必再绕回原版伤害逻辑。

## 使用建议

- 展示类需求优先用 PlaceholderAPI
- 装备生态接入优先用 MMOItems 映射
- 需要在 Mythic 技能中触发属性伤害时，优先用 `emaki_damage` 并显式指定已有 `damage_type`
- 配置驱动的战斗流程优先用动作系统

> 当前默认配置不再内置 `skill_*` 属性和 `skill` 伤害类型；如果你需要独立的技能伤害流派，需要自行补充对应属性与 `damage_types/*.yml`。
