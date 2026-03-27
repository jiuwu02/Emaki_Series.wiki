# Emaki Attribute - 项目概述

## 概述

Emaki Attribute 是 Emaki 系列插件的核心属性系统，为 Minecraft 服务器提供完整的 RPG 属性与战斗框架。该插件实现了属性定义、词条解析、伤害协议、资源管理（生命值/法力值）与战斗反馈等核心功能，支持与其他插件深度集成，打造沉浸式的 RPG 游戏体验。

***

## 核心特性

| 特性                | 说明                                                             |
| ------------------- | ---------------------------------------------------------------- |
| **属性系统**        | 灵活的属性定义，支持多种数值类型（固定值、百分比、几率、回复等） |
| **词条解析**        | 从物品描述（Lore）自动解析属性，支持自定义格式与正则匹配         |
| **伤害协议层**      | 伤害类型不只负责数值计算，还负责消息、吸血回复与伤害源接管       |
| **伤害引擎**        | 可配置的阶段化伤害计算流程，支持暴击、防御、上下文变量等         |
| **资源管理**        | 生命值、法力值等资源系统，支持上限计算与自动回复                 |
| **属性平衡**        | 通过属性语义表和默认权重表统一计算 `attribute_power`            |
| **迁移同步**        | 默认配置、语言与目录资源支持版本变化后的缺失键自动补全           |
| **MythicMobs 集成** | 与 MythicMobs 深度集成，支持技能伤害计算                         |
| **API 扩展**        | 完整的 API 接口，支持第三方插件贡献属性值                        |

***

## 架构概览

```
EmakiAttributePlugin
    │
    ├── AttributeRegistry (属性注册表)
    │       └── AttributeDefinition (属性定义)
    │
    ├── DamageTypeRegistry (伤害类型注册表)
    │       └── DamageTypeDefinition (伤害类型定义)
    │               └── DamageStageDefinition (伤害阶段)
    │
    ├── AttributeBalanceRegistry (属性平衡注册表)
    │       └── AttributeSemanticDefinition (属性语义定义)
    │
    ├── DefaultProfileRegistry (默认配置注册表)
    │       └── DefaultProfile (默认配置)
    │               ├── ResourceDefinition (资源定义)
    │               └── attributeDefaults (属性默认值)
    │
    ├── LoreFormatRegistry (词条格式注册表)
    │       └── LoreFormatDefinition (词条格式)
    │
    ├── AttributeService (属性服务)
    │       ├── LoreParser (词条解析器)
    │       ├── DamageEngine (伤害引擎)
    │       ├── DamageContextVariables / DamageContext
    │       └── 属性快照收集与缓存
    │
    └── AttributeListener (事件监听器)
            ├── 玩家装备变更同步
            ├── 伤害事件处理
            └── 资源回复调度
```

***

## 依赖关系

### 必需依赖

| 依赖                                    | 说明                                              |
| --------------------------------------- | ------------------------------------------------- |
| [Emaki CoreLib](Emaki_CoreLib-项目概述) | 核心基础库，提供 PDC 服务、表达式引擎、数学工具等 |
| Paper API                               | 服务端 API                                        |

### 可选依赖

| 依赖           | 说明                             |
| -------------- | -------------------------------- |
| MythicMobs     | 怪物与技能系统，支持技能伤害计算 |
| PlaceholderAPI | 占位符支持                       |

***

## 当前设计重点

- 伤害类型现在承担“战斗协议层”的职责，不只是数值公式容器。
- 默认配置、语言与目录资源都采用嵌套 YAML，并支持版本变化后的缺失键补全。
- `attribute_power` 的权重由 `attribute_balance.yml` 统一管理。
- 伤害上下文已经收敛到 `DamageContextVariables`，后续会继续减少松散 `Map` 入口。

***

## 模块组成

```
emaki.jiuwu.craft.attribute
    │
    ├── api/                    # 公开 API
    │   ├── AttributeContribution          # 属性贡献记录
    │   ├── AttributeContributionProvider  # 属性贡献提供者接口
    │   └── EmakiAttributeDamageEvent      # 伤害事件
    │
      ├── model/                  # 数据模型
      │   ├── AttributeDefinition      # 属性定义
      │   ├── AttributeSnapshot        # 属性快照
      │   ├── DamageContextVariables   # 伤害上下文变量
      │   ├── DamageContext            # 伤害上下文
      │   ├── AttributeValueKind       # 属性值类型
      │   ├── AttributeTargetType      # 属性目标类型
      │   ├── DamageTypeDefinition     # 伤害类型定义
    │   ├── DamageStageDefinition    # 伤害阶段定义
    │   ├── DamageRequest            # 伤害请求
    │   ├── DamageResult             # 伤害结果
    │   ├── ResourceDefinition       # 资源定义
    │   └── ResourceState            # 资源状态
    │
    ├── loader/                 # 配置加载器
    │   ├── AttributeRegistry        # 属性注册表
    │   ├── DamageTypeRegistry       # 伤害类型注册表
    │   ├── DefaultProfileRegistry   # 默认配置注册表
    │   ├── LoreFormatRegistry       # 词条格式注册表
    │   └── AttributePresetRegistry  # 属性预设注册表
    │
    ├── service/                # 核心服务
    │   ├── AttributeService    # 属性服务（主入口）
    │   ├── DamageEngine        # 伤害计算引擎
    │   └── LoreParser          # 词条解析器
    │
    ├── listener/               # 事件监听
    │   └── AttributeListener   # 主监听器
    │
    ├── bridge/                 # 第三方桥接
    │   └── MythicBridge        # MythicMobs 桥接
    │
    └── command/                # 命令处理
        └── AttributeCommand    # 管理命令
```

***

## 快速开始

### 1. 安装插件

将 `Emaki_Attribute-1.1.0.jar` 放入服务器的 `plugins/` 目录，确保已安装 Emaki CoreLib。

### 2. 首次启动

首次启动会自动生成默认配置文件：

```
plugins/Emaki_Attribute/
    ├── defaults/
    │   ├── config.yml              # 主配置
    │   ├── global.yml              # 全局默认配置
    │   ├── attribute_balance.yml   # 属性语义与权重表
    │   ├── attributes/             # 属性定义
    │   │   ├── health.yml
    │   │   ├── mana.yml
    │   │   ├── physical_attack.yml
    │   │   └── ...
    │   ├── damage_types/           # 伤害类型
    │   │   ├── physical.yml
    │   │   ├── projectile.yml
    │   │   └── ...
    │   └── lore_formats/           # 词条格式
    │       ├── default_flat.yml
    │       └── ...
    └── ...
```

### 3. 验证安装

使用命令检查插件状态：

```
/emakiattribute lint
```

如果你是从旧版本升级，插件会在加载时根据版本键自动补齐新增默认项，并保留你手动改过的配置值。

***

## 内置属性

Emaki Attribute 内置了完整的 RPG 属性体系：

### 伤害类属性

| 属性 ID                      | 显示名称     | 类型    | 说明               |
| ---------------------------- | ------------ | ------- | ------------------ |
| `physical_attack`            | 物理伤害     | FLAT    | 物理攻击力         |
| `physical_defense`           | 物理防御     | FLAT    | 物理防御力         |
| `physical_damage_bonus`      | 物理伤害加成 | PERCENT | 物理伤害百分比加成 |
| `physical_crit_rate`         | 物理暴击率   | CHANCE  | 物理暴击几率       |
| `physical_crit_damage`       | 物理暴击伤害 | PERCENT | 暴击伤害倍率       |
| `physical_armor_penetration` | 物理穿透     | PERCENT | 物理护甲穿透       |
| `projectile_attack`          | 远程伤害     | FLAT    | 远程攻击力         |
| `projectile_defense`         | 远程防御     | FLAT    | 远程防御力         |
| `projectile_damage_bonus`    | 远程伤害加成 | PERCENT | 远程伤害百分比加成 |
| `projectile_crit_rate`       | 远程暴击率   | CHANCE  | 远程暴击几率       |
| `projectile_crit_damage`     | 远程暴击伤害 | PERCENT | 远程暴击伤害倍率   |
| `projectile_penetration`     | 远程穿透     | PERCENT | 远程护甲穿透       |
| `spell_attack`               | 法术伤害     | FLAT    | 法术攻击力         |
| `spell_defense`              | 法术防御     | FLAT    | 法术防御力         |
| `skill_damage_bonus`         | 技能伤害加成 | PERCENT | 技能伤害百分比加成 |
| `skill_crit_rate`            | 技能暴击率   | CHANCE  | 技能暴击几率       |
| `skill_crit_damage`          | 技能暴击伤害 | PERCENT | 技能暴击伤害倍率   |
| `skill_cdr`                  | 技能冷却缩减 | PERCENT | 技能冷却时间缩减   |
| `magic_penetration`          | 法术穿透     | PERCENT | 法术护甲穿透       |

### 资源类属性

| 属性 ID        | 显示名称 | 类型     | 说明           |
| -------------- | -------- | -------- | -------------- |
| `health`       | 生命值   | RESOURCE | 最大生命值     |
| `mana`         | 法力值   | RESOURCE | 最大法力值     |
| `health_regen` | 生命回复 | REGEN    | 每秒生命回复量 |
| `mana_regen`   | 法力回复 | REGEN    | 每秒法力回复量 |

### 特殊属性

| 属性 ID                | 显示名称     | 类型    | 说明             |
| ---------------------- | ------------ | ------- | ---------------- |
| `attribute_power`      | 战斗力       | DERIVED | 综合战斗力评估   |
| `attack_speed`         | 物品冷却     | SKILL   | 手持物品使用冷却 |
| `dodge_chance`         | 闪避几率     | CHANCE  | 闪避攻击的几率   |
| `speed`                | 移动速度     | PERCENT | 按当前速度百分比增加 |
| `movement_speed`       | 移动速度     | FLAT    | 按每秒方块数增加 |
| `lifesteal`            | 百分比吸血   | PERCENT | 按造成伤害百分比回复 |
| `percentage_lifesteal` | 固定吸血     | FLAT    | 按固定数值回复生命 |
| `lifesteal_resistance` | 吸血抗性     | FLAT    | 降低敌方吸血效果 |
| `real_damage`          | 真实伤害     | FLAT    | 无视防御的伤害   |
| `entity_scale`         | 实体体型     | FLAT    | 调整实体体型大小 |
| `entity_interaction_range` | 交互范围 | FLAT    | 增加实体交互范围 |

***

## 内置伤害类型

| 伤害类型     | 触发事件                           | 说明           |
| ------------ | ---------------------------------- | -------------- |
| `physical`   | ENTITY_ATTACK, ENTITY_SWEEP_ATTACK | 近战物理伤害   |
| `projectile` | PROJECTILE_HIT                     | 远程投射物伤害 |
| `spell`      | 自定义                             | 法术伤害       |
| `skill`      | 自定义                             | 技能伤害       |

***

## 属性平衡表

当前版本新增了 `attribute_balance.yml`，用于维护属性语义和默认权重。

详情请见：[属性平衡](Emaki_Attribute-属性平衡)

***

## 后续阅读

- [安装指南](Emaki_Attribute-安装指南) - 详细的安装与配置说明
- [属性系统](Emaki_Attribute-属性系统) - 属性定义与词条解析
- [伤害系统](Emaki_Attribute-伤害系统) - 伤害计算流程
- [属性平衡](Emaki_Attribute-属性平衡) - 属性语义与默认权重
- [资源系统](Emaki_Attribute-资源系统) - 生命值与法力值管理
- [MythicMobs 集成](Emaki_Attribute-MythicMobs集成) - MythicMobs 技能与条件
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口参考
- [常见问题](Emaki_Attribute-常见问题) - 问题解答与故障排查

***

## 版本兼容性

| Attribute 版本 | CoreLib 版本 | Paper API | Minecraft |
| -------------- | ------------ | --------- | --------- |
| 1.1.0          | 1.4.0+       | 1.21+     | 1.21+     |

***

## 支持与反馈

- **作者**：JiuWu
- **项目地址**：Emaki Plugin Series
- **问题反馈**：请通过项目 Issue 提交
