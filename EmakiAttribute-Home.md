# EmakiAttribute

EmakiAttribute 是一个强大的 Minecraft RPG 属性系统插件，提供完整的自定义属性框架和伤害计算引擎。

## 概述

EmakiAttribute 允许服务器管理员自定义任意属性，并通过灵活的伤害类型系统实现复杂的战斗计算逻辑。插件完全接管原版伤害系统，提供更精细的控制能力。

### 核心功能

- **自定义属性系统** - 定义任意属性，支持多种数值类型
- **伤害类型系统** - 创建不同的伤害类型，配置独立的计算流程
- **伤害阶段计算** - 通过阶段划分实现复杂的伤害计算逻辑
- **属性快照** - 高效的属性收集与缓存机制
- **原版同步** - 自动同步属性到原版机制
- **Lore解析** - 从物品描述中提取属性值
- **PAPI支持** - 提供占位符供其他插件使用

## 架构设计

```
EmakiAttribute
├── api/                        # 公开API
│   ├── EmakiAttributeDamageEvent.java
│   └── AttributeContribution.java
├── loader/                     # 数据加载器
│   ├── AttributeRegistry.java  # 属性注册表
│   ├── DamageTypeRegistry.java # 伤害类型注册表
│   ├── LoreFormatRegistry.java # Lore格式注册表
│   └── DefaultProfileRegistry.java
├── model/                      # 数据模型
│   ├── AttributeDefinition.java
│   ├── DamageTypeDefinition.java
│   ├── DamageContext.java
│   └── DamageResult.java
├── service/                    # 服务层
│   ├── AttributeService.java   # 属性服务
│   ├── DamageEngine.java       # 伤害引擎
│   ├── DamageCalculationService.java
│   └── ResourceManagementService.java
└── bridge/                     # 外部插件桥接
    ├── MmoItemsBridge.java
    └── MythicBridge.java
```

## 属性系统

### 属性类型

EmakiAttribute 支持以下属性类型：

| 类型         | 说明       | 示例           |
| ------------ | ---------- | -------------- |
| **FLAT**     | 固定数值   | 物理攻击 +100  |
| **PERCENT**  | 百分比加成 | 伤害加成 +10%  |
| **RESOURCE** | 资源值     | 生命值、法力值 |
| **REGEN**    | 资源恢复   | 每秒恢复 5 HP  |

### 内置属性

插件提供丰富的内置属性：

**攻击类属性**：
- `physical_attack` - 物理攻击力
- `projectile_attack` - 远程攻击力
- `spell_attack` - 法术攻击力
- `skill_damage_bonus` - 技能伤害加成

**防御类属性**：
- `physical_defense` - 物理防御
- `projectile_defense` - 远程防御
- `spell_defense` - 法术防御

**暴击类属性**：
- `physical_crit_rate` - 物理暴击率
- `physical_crit_damage` - 物理暴击伤害
- `physical_crit_evasion` - 暴击闪避

**资源类属性**：
- `health` - 生命值
- `mana` - 法力值
- `health_regen` - 生命恢复
- `mana_regen` - 法力恢复

**其他属性**：
- `lifesteal` - 生命偷取
- `dodge_chance` - 闪避几率
- `movement_speed` - 移动速度
- `attack_speed` - 攻击速度

## 伤害系统

### 伤害类型

伤害类型定义了特定伤害的计算流程：

- **physical** - 物理伤害（近战）
- **projectile** - 远程伤害（弓箭）
- **spell** - 法术伤害
- **skill** - 技能伤害

### 伤害阶段

每种伤害类型可以配置多个计算阶段：

```yaml
stages:
  - id: attack        # 基础攻击
    kind: FLAT_PERCENT
    source: ATTACKER
    flat_attributes: [physical_attack]
    percent_attributes: [physical_damage_bonus]
    
  - id: crit          # 暴击计算
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [physical_crit_rate]
    multiplier_attributes: [physical_crit_damage]
    
  - id: defense       # 防御减免
    kind: CUSTOM
    source: TARGET
    flat_attributes: [physical_defense]
```

### 伤害流程

```
攻击者发起攻击
      │
      ▼
┌─────────────┐
│ 收集攻击者属性 │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 执行攻击阶段  │  ← 基础伤害计算
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 执行暴击阶段  │  ← 暴击判定与加成
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 收集目标属性  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 执行防御阶段  │  ← 伤害减免
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 计算最终伤害  │
└──────┬──────┘
       │
       ▼
   造成伤害
```

## 与其他插件的关系

### 依赖关系

| 插件           | 必需性 | 说明         |
| -------------- | ------ | ------------ |
| EmakiCoreLib   | 必需   | 核心库       |
| PlaceholderAPI | 推荐   | 占位符支持   |
| MythicMobs     | 可选   | 怪物属性支持 |
| MMOItems       | 可选   | 物品属性来源 |

### 桥接功能

**MMOItems 桥接**：自动读取 MMOItems 物品的属性数据

**MythicMobs 桥接**：为 MythicMobs 怪物应用属性系统

## 快速开始

### 1. 安装插件

将 EmakiAttribute.jar 放入 plugins 目录，确保 EmakiCoreLib 已安装。

### 2. 配置属性

在 `attributes/` 目录下创建属性定义文件。

### 3. 配置伤害类型

在 `damage_types/` 目录下配置伤害计算流程。

### 4. 应用属性

通过物品 Lore 或其他方式为玩家/装备添加属性。

## 下一步

- [安装指南](EmakiAttribute-Installation) - 详细的安装步骤
- [配置说明](EmakiAttribute-Configuration) - 完整配置参数参考
- [属性定义](EmakiAttribute-Attribute-Definition) - 自定义属性创建指南
- [伤害类型](EmakiAttribute-Damage-Types) - 伤害类型配置详解
- [API参考](EmakiAttribute-API-Reference) - 开发者集成指南
