# Emaki Attribute - 属性系统

## 概述

属性系统是 Emaki Attribute 的核心模块，负责属性定义、词条解析、属性收集与缓存管理。该系统支持从物品描述（Lore）自动解析属性值，并提供灵活的属性贡献机制供第三方插件扩展。

***

## 核心概念

### 属性定义（AttributeDefinition）

属性定义描述了一个属性的所有元信息：

```java
public record AttributeDefinition(
    String id,                  // 属性标识
    String displayName,         // 显示名称
    List<String> aliases,       // 别名列表
    AttributeValueKind valueKind,   // 值类型
    AttributeTargetType targetType, // 目标类型
    String targetId,            // 目标ID
    double defaultValue,        // 默认值
    Double minValue,            // 最小值
    Double maxValue,            // 最大值
    boolean allowNegative,      // 是否允许负值
    int priority,               // 优先级
    String loreFormatId,        // 词条格式ID
    List<String> lorePatterns,  // 词条匹配正则
    String description,         // 描述
    double attributePower       // 属性战斗力权重
)
```

***

## 属性值类型

`AttributeValueKind` 定义了属性值的计算方式：

| 类型       | 说明       | 示例               |
| ---------- | ---------- | ------------------ |
| `FLAT`     | 固定数值   | 物理攻击 +50       |
| `PERCENT`  | 百分比加成 | 物理伤害 +15%      |
| `CHANCE`   | 几率值     | 暴击率 10%         |
| `REGEN`    | 每秒回复量 | 生命回复 +5/秒     |
| `RESOURCE` | 资源上限   | 生命值 +100        |
| `SKILL`    | 技能相关   | 技能冷却缩减       |
| `DERIVED`  | 派生属性   | 由其他属性计算得出 |

***

## 属性目标类型

`AttributeTargetType` 定义了属性作用的目标：

| 类型       | 说明     | 示例               |
| ---------- | -------- | ------------------ |
| `DAMAGE`   | 伤害计算 | 物理攻击、暴击率   |
| `RESOURCE` | 资源系统 | 生命值、法力值上限 |
| `SKILL`    | 技能系统 | 技能伤害加成       |
| `GENERIC`  | 通用属性 | 无特定目标         |

***

## 属性配置

### 配置文件格式

在 `attributes/` 目录下创建 YAML 文件：

```yaml
id: physical_attack
display_name: "物理伤害"
aliases: [atk, attack, physical_atk]
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: -999999.0
max_value: 999999.0
allow_negative: true
priority: 100
lore_format_id: default_flat
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'
description: "Adds flat physical damage."
```

### 配置项说明

| 配置项           | 类型    | 必填 | 说明                                 |
| ---------------- | ------- | ---- | ------------------------------------ |
| `id`             | String  | 是   | 属性唯一标识，自动转为小写下划线格式 |
| `display_name`   | String  | 否   | 显示名称，默认使用 id                |
| `aliases`        | List    | 否   | 别名列表，用于匹配                   |
| `value_kind`     | Enum    | 否   | 值类型，默认 FLAT                    |
| `target_type`    | Enum    | 否   | 目标类型，默认 GENERIC               |
| `target_id`      | String  | 否   | 目标ID，用于关联伤害类型或资源       |
| `default_value`  | double  | 否   | 默认值，默认 0.0                     |
| `min_value`      | Double  | 否   | 最小值限制                           |
| `max_value`      | Double  | 否   | 最大值限制                           |
| `allow_negative` | boolean | 否   | 是否允许负值，默认 false             |
| `priority`       | int     | 否   | 优先级，用于排序                     |
| `lore_format_id` | String  | 否   | 词条格式ID                           |
| `lore_patterns`  | List    | 否   | 词条匹配正则表达式列表               |
| `description`    | String  | 否   | 属性描述                             |
| `attribute_power`| double  | 否   | 属性战斗力权重，供 `attribute_power` 计算 |

### 词条书写建议

当前默认的 `lore_patterns` 仍然建议使用“名称在前、数值在后”的写法，例如：

```yaml
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'
```

这种写法更适合中文或国风物品文案，也更容易和 MiniMessage 展示保持一致。

***

## 词条解析

### 解析流程

```
物品 Lore
    │
    ▼
LoreParser.normalizeLore()    # 标准化（去颜色、去空格）
    │
    ▼
AttributeRegistry.matchLine() # 正则匹配属性
    │
    ▼
LoreParser.parseValue()       # 解析数值
    │
    ▼
AttributeDefinition.clamp()   # 数值约束
    │
    ▼
AttributeSnapshot             # 生成快照
```

### 词条格式定义

在 `lore_formats/` 目录下定义词条显示格式：

```yaml
id: default_flat
format: "{name} {sign}{value}"
precision: 2
```

| 占位符    | 说明                   |
| --------- | ---------------------- |
| `{name}`  | 属性显示名称           |
| `{sign}`  | 正负号（+/-）          |
| `{value}` | 数值                   |
| `{id}`    | 属性ID                 |
| `{unit}`  | 单位（百分比属性为 %） |

### 正则匹配示例

```yaml
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'     # 物理伤害 +50
  - '^攻击力\s*([+-]?\d+(?:\.\d+)?)$'        # 攻击力 +30
  - '^ATK\s*([+-]?\d+(?:\.\d+)?)$'           # ATK +25
```

### 解析示例

物品 Lore：
```
物理伤害 +50
暴击率 +10%
生命值 +100
```

解析结果：
```json
{
  "physical_attack": 50.0,
  "physical_crit_rate": 10.0,
  "health": 100.0
}
```

***

## 属性快照

### 快照结构

```java
public record AttributeSnapshot(
    int schemaVersion,          // 版本号
    String sourceSignature,     // 来源签名
    Map<String, Double> values, // 属性值映射
    long timestamp              // 时间戳
)
```

### 快照收集

属性服务从多个来源收集属性值：

1. **默认配置**：`DefaultProfile` 中定义的默认值
2. **装备物品**：玩家身上装备的物品词条
3. **贡献提供者**：第三方插件通过 API 贡献的属性

```
AttributeSnapshot
    │
    ├── 默认属性值（DefaultProfile）
    │
    ├── 主手武器（Main Hand）
    │
    ├── 副手物品（Off Hand）
    │
    ├── 头盔（Helmet）
    │
    ├── 胸甲（Chestplate）
    │
    ├── 护腿（Leggings）
    │
    ├── 靴子（Boots）
    │
    └── 贡献提供者（Contribution Providers）
```

***

## 属性缓存

### 物品缓存

解析后的物品属性快照会缓存到物品的 PDC 中：

- **分区**：`item`
- **键**：`snapshot`、`source_signature`、`schema_version`
- **失效条件**：物品 Lore 变更（签名不匹配）

### 战斗快照缓存

玩家战斗属性快照缓存到玩家的 PDC 中：

- **分区**：`combat`
- **键**：`snapshot`、`source_signature`
- **失效条件**：装备变更、贡献提供者变更

***

## 属性平衡与战斗力

属性平衡表会为每个属性维护一个默认权重，最终由 `attribute_balance.yml` 统一参与 `attribute_power` 计算。

相关页面： [属性平衡](Emaki_Attribute-属性平衡)

***

## 属性贡献系统

### AttributeContributionProvider 接口

第三方插件可实现此接口贡献属性值：

```java
public interface AttributeContributionProvider {
    
    String id();
    
    int priority();
    
    Collection<AttributeContribution> collect(Player player);
}
```

### 实现示例

```java
public class ClassBonusProvider implements AttributeContributionProvider {
    
    @Override
    public String id() {
        return "class_bonus";
    }
    
    @Override
    public int priority() {
        return 100;
    }
    
    @Override
    public Collection<AttributeContribution> collect(Player player) {
        List<AttributeContribution> contributions = new ArrayList<>();
        
        String playerClass = getPlayerClass(player);
        if ("warrior".equals(playerClass)) {
            contributions.add(new AttributeContribution(
                "physical_attack", 20.0, "warrior_bonus"
            ));
            contributions.add(new AttributeContribution(
                "physical_crit_rate", 5.0, "warrior_bonus"
            ));
        }
        
        return contributions;
    }
}
```

### 注册贡献提供者

```java
AttributeService attributeService = plugin.attributeService();
attributeService.registerContributionProvider(new ClassBonusProvider());
```

***

## 内置属性列表

### 伤害类属性

| ID                        | 显示名称     | 值类型  | 目标类型 | 目标ID     |
| ------------------------- | ------------ | ------- | -------- | ---------- |
| `physical_attack`         | 物理伤害     | FLAT    | DAMAGE   | physical   |
| `physical_defense`        | 物理防御     | FLAT    | DAMAGE   | physical   |
| `physical_damage_bonus`   | 物理伤害加成 | PERCENT | DAMAGE   | physical   |
| `physical_crit_rate`      | 物理暴击率   | CHANCE  | DAMAGE   | physical   |
| `physical_crit_damage`    | 物理暴击伤害 | PERCENT | DAMAGE   | physical   |
| `projectile_attack`       | 远程伤害     | FLAT    | DAMAGE   | projectile |
| `projectile_defense`      | 远程防御     | FLAT    | DAMAGE   | projectile |
| `projectile_damage_bonus` | 远程伤害加成 | PERCENT | DAMAGE   | projectile |
| `projectile_crit_rate`    | 远程暴击率   | CHANCE  | DAMAGE   | projectile |
| `projectile_crit_damage`  | 远程暴击伤害 | PERCENT | DAMAGE   | projectile |
| `spell_attack`            | 法术伤害     | FLAT    | DAMAGE   | spell      |
| `spell_defense`           | 法术防御     | FLAT    | DAMAGE   | spell      |
| `spell_damage_bonus`      | 法术伤害加成 | PERCENT | DAMAGE   | spell      |
| `spell_crit_rate`         | 法术暴击率   | CHANCE  | DAMAGE   | spell      |
| `spell_crit_damage`       | 法术暴击伤害 | PERCENT | DAMAGE   | spell      |
| `skill_damage_bonus`      | 技能伤害加成 | PERCENT | SKILL    | -          |
| `skill_crit_rate`         | 技能暴击率   | CHANCE  | SKILL    | -          |
| `skill_crit_damage`       | 技能暴击伤害 | PERCENT | SKILL    | -          |
| `skill_cdr`               | 技能冷却缩减 | PERCENT | SKILL    | -          |

### 资源类属性

| ID             | 显示名称 | 值类型   | 目标类型 | 目标ID |
| -------------- | -------- | -------- | -------- | ------ |
| `health`       | 生命值   | RESOURCE | RESOURCE | health |
| `mana`         | 法力值   | RESOURCE | RESOURCE | mana   |
| `health_regen` | 生命回复 | REGEN    | RESOURCE | health |
| `mana_regen`   | 法力回复 | REGEN    | RESOURCE | mana   |

***

## 自定义属性示例

### 创建新属性

在 `attributes/fire_damage.yml` 中：

```yaml
id: fire_damage
display_name: "火焰伤害"
aliases: [fire_atk, flame_damage]
value_kind: FLAT
target_type: DAMAGE
target_id: fire
default_value: 0.0
min_value: 0.0
max_value: 10000.0
allow_negative: false
priority: 100
lore_format_id: default_flat
lore_patterns:
  - '^火焰伤害\s*([+-]?\d+(?:\.\d+)?)$'
  - '^Fire DMG\s*([+-]?\d+(?:\.\d+)?)$'
description: "Adds fire damage to attacks."
```

### 创建对应伤害类型

在 `damage_types/fire.yml` 中：

```yaml
id: fire
display_name: "火焰伤害"
aliases: [flame, burn]
allowed_events: []
hard_lock: false
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [fire_damage]
description: "Fire damage type."
```

***

## 调试命令

### 预览物品词条

```
/emakiattribute preview hand
```

输出：
```
[Emaki_Attribute] 物品: DIAMOND_SWORD
[Emaki_Attribute] 名称: 烈焰之剑
[Emaki_Attribute] 签名: abc123...
[Emaki_Attribute] 值: {physical_attack=50.0, physical_crit_rate=10.0}
```

### 导出玩家快照

```
/emakiattribute dump Steve
```

输出：
```
[Emaki_Attribute] 玩家: Steve
[Emaki_Attribute] 快照: def456...
[Emaki_Attribute] 属性: {physical_attack=150.0, physical_defense=80.0, ...}
[Emaki_Attribute] health => default=20.0, bonus=180.0, currentMax=200.0, current=200.0
[Emaki_Attribute] mana => default=100.0, bonus=50.0, currentMax=150.0, current=150.0
```

***

## 下一步

- [伤害系统](Emaki_Attribute-伤害系统) - 了解伤害计算流程
- [资源系统](Emaki_Attribute-资源系统) - 生命值与法力值管理
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口参考
