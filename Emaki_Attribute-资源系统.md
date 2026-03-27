# Emaki Attribute - 资源系统

## 概述

资源系统负责管理玩家的资源属性，如生命值、法力值等。该系统支持动态上限计算、自动回复、与 Bukkit 生命值同步等功能。

***

## 核心概念

### 资源定义（ResourceDefinition）

资源定义描述了一个资源的基本属性：

```java
public record ResourceDefinition(
    String id,              // 资源ID
    String displayName,     // 显示名称
    double defaultMax,      // 默认上限
    double minMax,          // 最小上限
    double maxMax,          // 最大上限
    boolean syncToBukkit,   // 是否同步到Bukkit
    boolean fullOnInit,     // 初始化时是否填满
    double regenPerSecond   // 每秒回复量
)
```

### 资源状态（ResourceState）

资源状态记录了玩家当前的资源数据：

```java
public record ResourceState(
    String id,              // 资源ID
    double defaultMax,      // 基础上限
    double bonusMax,        // 加成上限
    double currentMax,      // 当前上限
    double currentValue,    // 当前值
    String sourceSignature, // 来源签名
    int schemaVersion       // 版本号
)
```

***

## 资源配置

### global.yml 配置

资源定义在 `global.yml` 的 `resources` 部分：

```yaml
id: global
priority: 0

resources:
  health:
    display_name: "生命值"
    default_max: 20.0
    min_max: 1.0
    max_max: 2048.0
    sync_to_bukkit: true
    full_on_init: true
  mana:
    display_name: "法力值"
    default_max: 100.0
    min_max: 0.0
    max_max: 99999.0
    sync_to_bukkit: false
    full_on_init: true
```

### 配置项说明

| 配置项             | 类型    | 必填 | 说明                                 |
| ------------------ | ------- | ---- | ------------------------------------ |
| `display_name`     | String  | 否   | 显示名称                             |
| `default_max`      | double  | 否   | 默认上限，默认 0.0                   |
| `min_max`          | double  | 否   | 最小上限，默认 0.0                   |
| `max_max`          | double  | 否   | 最大上限，默认无限制                 |
| `sync_to_bukkit`   | boolean | 否   | 是否同步到 Bukkit 生命值，默认 false |
| `full_on_init`     | boolean | 否   | 初始化时是否填满，默认 true          |
| `regen_per_second` | double  | 否   | 每秒回复量，默认 0.0                 |

***

## 上限计算

### 计算公式

```
currentMax = clamp((defaultMax + flatBonus) × (1 + percentBonus / 100))
```

其中：
- `defaultMax`：资源定义中的默认上限
- `flatBonus`：所有 FLAT 类型属性的加成总和
- `percentBonus`：所有 PERCENT 类型属性的加成总和

### 属性贡献

属性通过 `target_type: RESOURCE` 和 `target_id` 关联到资源：

```yaml
# 增加生命值上限（固定值）
id: health
value_kind: RESOURCE
target_type: RESOURCE
target_id: health

# 增加生命值上限（百分比）
id: health_percent
value_kind: PERCENT
target_type: RESOURCE
target_id: health
```

### 计算示例

假设：
- `default_max` = 20
- 装备提供 `health` = 100（固定值）
- 装备提供 `health_percent` = 50%（百分比）

计算：
```
flatBonus = 100
percentBonus = 50
currentMax = (20 + 100) × (1 + 50/100) = 120 × 1.5 = 180
```

***

## 资源回复

### 回复机制

系统按配置的间隔（`regen_interval_ticks`）检测并回复资源：

```java
public void regenerateOnlinePlayers() {
    for (Player player : Bukkit.getOnlinePlayers()) {
        AttributeSnapshot snapshot = collectCombatSnapshot(player);
        for (ResourceDefinition resource : resourceDefinitions().values()) {
            double regenPerSecond = resource.regenPerSecond();
            // 加上 REGEN 类型属性的回复量
            // ...
            double nextValue = currentValue + (regenPerSecond * intervalSeconds);
            syncResource(player, resource, snapshot, ResourceSyncReason.REGEN, nextValue);
        }
    }
}
```

### 回复属性配置

```yaml
# 生命回复属性
id: health_regen
display_name: "生命回复"
value_kind: REGEN
target_type: RESOURCE
target_id: health
default_value: 0.0
lore_format_id: default_regen
lore_patterns:
  - '^生命回复\s*([+-]?\d+(?:\.\d+)?)/秒$'
```

### 回复计算

```
totalRegenPerSecond = baseRegen + sum(health_regen attributes)
nextValue = currentValue + (totalRegenPerSecond × intervalSeconds)
```

***

## 同步机制

### 同步触发原因

`ResourceSyncReason` 枚举定义了同步触发的原因：

| 原因            | 说明         |
| --------------- | ------------ |
| `INITIALIZE`    | 玩家首次加入 |
| `EQUIPMENT`     | 装备变更     |
| `HEALTH_CHANGE` | 生命值变化   |
| `REGEN`         | 资源回复     |
| `MANUAL`        | 手动触发     |

### 与 Bukkit 同步

当 `sync_to_bukkit: true` 时，资源会同步到 Bukkit 的生命值：

```java
if (resourceDefinition.syncToBukkit()) {
    double bukkitMax = attributeService.toBukkitHealth(resourceState.currentMax());
    double bukkitCurrent = attributeService.toBukkitHealth(resourceState.currentValue());
    player.setMaxHealth(bukkitMax);
    player.setHealth(Math.min(bukkitCurrent, bukkitMax));
}
```

***

## 内置资源

### 生命值（health）

```yaml
health:
  display_name: "生命值"
  default_max: 20.0
  min_max: 1.0
  max_max: 2048.0
  sync_to_bukkit: true
  full_on_init: true
```

特性：
- 与 Bukkit 生命值同步
- 初始化时填满
- 上限范围：1-2048

### 法力值（mana）

```yaml
mana:
  display_name: "法力值"
  default_max: 100.0
  min_max: 0.0
  max_max: 99999.0
  sync_to_bukkit: false
  full_on_init: true
```

特性：
- 独立存储，不同步到 Bukkit
- 初始化时填满
- 上限范围：0-99999

***

## 自定义资源

### 创建新资源

在 `profiles/` 目录下创建配置文件：

```yaml
id: custom_resources
priority: 10

resources:
  stamina:
    display_name: "体力值"
    default_max: 100.0
    min_max: 0.0
    max_max: 500.0
    sync_to_bukkit: false
    full_on_init: true
  rage:
    display_name: "怒气值"
    default_max: 100.0
    min_max: 0.0
    max_max: 200.0
    sync_to_bukkit: false
    full_on_init: false
```

### 创建资源属性

```yaml
# attributes/stamina.yml
id: stamina
display_name: "体力值"
value_kind: RESOURCE
target_type: RESOURCE
target_id: stamina
default_value: 0.0
min_value: 0.0
max_value: 400.0
lore_format_id: default_resource
lore_patterns:
  - '^体力值\s*([+-]?\d+(?:\.\d+)?)$'

# attributes/stamina_regen.yml
id: stamina_regen
display_name: "体力回复"
value_kind: REGEN
target_type: RESOURCE
target_id: stamina
default_value: 0.0
lore_format_id: default_regen
lore_patterns:
  - '^体力回复\s*([+-]?\d+(?:\.\d+)?)/秒$'
```

***

## API 使用

### 读取资源状态

```java
AttributeService service = plugin.attributeService();
ResourceState healthState = service.readResourceState(player, "health");

if (healthState != null) {
    double current = healthState.currentValue();
    double max = healthState.currentMax();
    double percent = (current / max) * 100;
    player.sendMessage("生命值: " + current + "/" + max + " (" + percent + "%)");
}
```

### 修改资源值

```java
AttributeService service = plugin.attributeService();
ResourceDefinition healthDef = service.resourceDefinitions().get("health");
AttributeSnapshot snapshot = service.collectCombatSnapshot(player);

// 设置当前生命值
service.syncResource(player, healthDef, snapshot, ResourceSyncReason.MANUAL, 50.0);
```

### 消耗资源

```java
public boolean consumeMana(Player player, double amount) {
    AttributeService service = plugin.attributeService();
    ResourceState manaState = service.readResourceState(player, "mana");
    
    if (manaState == null || manaState.currentValue() < amount) {
        return false;
    }
    
    ResourceDefinition manaDef = service.resourceDefinitions().get("mana");
    AttributeSnapshot snapshot = service.collectCombatSnapshot(player);
    double newMana = manaState.currentValue() - amount;
    
    service.syncResource(player, manaDef, snapshot, ResourceSyncReason.MANUAL, newMana);
    return true;
}
```

***

## 数据存储

### PDC 存储

资源状态存储在玩家的 PDC 中：

- **分区**：`resource_<id>`
- **键**：`schema_version`、`default_max`、`bonus_max`、`current_max`、`current_value`、`source_signature`

### 数据持久化

资源数据会随玩家数据一起保存，服务器重启后自动恢复。

***

## 配置示例

### 完整资源配置

```yaml
# profiles/rpg_resources.yml
id: rpg_resources
priority: 100

resources:
  health:
    display_name: "生命值"
    default_max: 100.0
    min_max: 1.0
    max_max: 9999.0
    sync_to_bukkit: true
    full_on_init: true
  
  mana:
    display_name: "法力值"
    default_max: 50.0
    min_max: 0.0
    max_max: 9999.0
    sync_to_bukkit: false
    full_on_init: true
  
  stamina:
    display_name: "体力值"
    default_max: 100.0
    min_max: 0.0
    max_max: 500.0
    sync_to_bukkit: false
    full_on_init: true

attributes:
  health: 0.0
  mana: 0.0
  stamina: 0.0
  health_regen: 1.0
  mana_regen: 0.5
  stamina_regen: 5.0
```

***

## 调试命令

### 查看资源状态

```
/emakiattribute dump <player>
```

输出：
```
[Emaki_Attribute] health => default=20.0, bonus=180.0, currentMax=200.0, current=200.0
[Emaki_Attribute] mana => default=100.0, bonus=50.0, currentMax=150.0, current=150.0
```

### 重新同步

```
/emakiattribute resync <player>
```

***

## 常见问题

### Q: 生命值显示不正确？

1. 检查 `sync_to_bukkit` 是否为 `true`
2. 检查 `max_max` 是否限制了上限
3. 使用 `/emakiattribute dump` 查看实际状态

### Q: 资源不回复？

1. 检查 `regen_interval_ticks` 配置
2. 检查是否有 REGEN 类型属性
3. 检查资源定义中的 `regen_per_second`

### Q: 上限计算错误？

1. 使用 `/emakiattribute dump` 查看属性快照
2. 检查属性定义的 `target_type` 和 `target_id`
3. 检查 `value_kind` 是否正确

***

## 下一步

- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口参考
- [常见问题](Emaki_Attribute-常见问题) - 问题解答
