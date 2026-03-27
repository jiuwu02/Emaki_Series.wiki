# Emaki Attribute - 安装指南

## 概述

本文档详细介绍 Emaki Attribute 插件的安装步骤、配置说明及部署注意事项。

***

## 环境要求

### 服务端要求

| 项目           | 要求                                    |
| -------------- | --------------------------------------- |
| 服务端类型     | Paper 或其分支（Purpur、Pufferfish 等） |
| Minecraft 版本 | 1.21+                                   |
| Java 版本      | 21+                                     |

### 依赖插件

| 插件                                    | 是否必需 | 说明                    |
| --------------------------------------- | -------- | ----------------------- |
| [Emaki CoreLib](Emaki_CoreLib-安装指南) | **必需** | 核心基础库，版本 1.4.0+ |
| MythicMobs                              | 可选     | 怪物与技能系统集成      |
| PlaceholderAPI                          | 可选     | 占位符支持              |

***

## 安装步骤

### 第一步：安装依赖

确保已正确安装 Emaki CoreLib：

1. 下载 `Emaki_CoreLib-1.5.0.jar`
2. 放入 `plugins/` 目录
3. 启动服务器验证插件加载成功

### 第二步：安装 Emaki Attribute

1. 下载 `Emaki_Attribute-1.1.0.jar`
2. 放入 `plugins/` 目录
3. 启动服务器

### 第三步：验证安装

启动日志应显示：

```
[Emaki_Attribute] Emaki_Attribute 已启用.
```

使用命令验证：

```
/emakiattribute lint
```

***

## 配置文件结构

首次启动后，插件会在 `plugins/Emaki_Attribute/` 目录下生成以下配置文件：

```
Emaki_Attribute/
    └── defaults/
        ├── config.yml              # 主配置文件
        ├── global.yml              # 全局默认配置
        ├── attribute_balance.yml   # 属性语义与权重表
        ├── lang/                   # 语言文件
        │   └── zh_CN.yml
        ├── attributes/             # 属性定义目录
        │   ├── health.yml
        │   ├── mana.yml
        │   ├── physical_attack.yml
        │   ├── physical_defense.yml
        │   ├── physical_crit_rate.yml
        │   ├── physical_crit_damage.yml
        │   ├── physical_damage_bonus.yml
        │   ├── projectile_attack.yml
        │   ├── projectile_defense.yml
        │   ├── projectile_crit_rate.yml
        │   ├── projectile_crit_damage.yml
        │   ├── projectile_damage_bonus.yml
        │   ├── spell_attack.yml
        │   ├── spell_defense.yml
        │   ├── spell_crit_rate.yml
        │   ├── spell_crit_damage.yml
        │   ├── spell_damage_bonus.yml
        │   ├── health_regen.yml
        │   ├── mana_regen.yml
          │   ├── skill_damage_bonus.yml
          │   ├── skill_crit_rate.yml
          │   ├── skill_crit_damage.yml
          │   └── skill_cdr.yml
          │   ├── attack_speed.yml
          │   ├── movement_speed.yml
          │   ├── speed.yml
          │   ├── lifesteal.yml
          │   ├── percentage_lifesteal.yml
          │   ├── lifesteal_resistance.yml
          │   ├── dodge_chance.yml
          │   ├── real_damage.yml
          │   └── attribute_power.yml
        ├── damage_types/           # 伤害类型目录
        │   ├── physical.yml
        │   ├── projectile.yml
        │   ├── spell.yml
        │   └── skill.yml
        └── lore_formats/           # 词条格式目录
            ├── default_flat.yml
            ├── default_percent.yml
            ├── default_regen.yml
            └── default_resource.yml
```

***

## 主配置说明

### config.yml

```yaml
config_version: "1.0"
debug: false                      # 调试模式
hard_lock_damage: true            # 是否硬锁定伤害（取消原版伤害，由插件接管）
default_damage_type: physical     # 默认伤害类型
regen_interval_ticks: 20          # 资源回复检测间隔（tick）
sync_delay_ticks: 1               # 属性同步延迟（tick）
allowed_damage_causes:
  - cause: SUFFOCATION
    damage_type: physical
    damage: 1         # 允许的伤害来源（可映射到伤害类型与固定伤害）
```

### 配置项详解

| 配置项                  | 类型    | 默认值   | 说明                                                              |
| ----------------------- | ------- | -------- | ----------------------------------------------------------------- |
| `debug`                 | boolean | false    | 启用调试日志输出                                                  |
| `hard_lock_damage`      | boolean | true     | 是否完全接管伤害计算。true 时取消原版伤害事件，由插件计算最终伤害 |
| `default_damage_type`   | String  | physical | 未指定伤害类型时使用的默认类型                                    |
| `regen_interval_ticks`  | int     | 20       | 资源回复检测间隔，20tick = 1秒                                    |
| `sync_delay_ticks`      | int     | 1        | 装备变更后属性同步延迟                                            |
| `allowed_damage_causes` | List    | []       | 允许的伤害来源白名单，可映射伤害类型与固定伤害                     |

***

## global.yml 配置

`global.yml` 定义了全局默认配置，包括资源定义和属性默认值：

```yaml
id: global
priority: 0

resources:
  health:
    display_name: "生命值"
    default_max: 20.0          # 默认最大值
    min_max: 1.0               # 最小上限
    max_max: 2048.0            # 最大上限
    sync_to_bukkit: true       # 是否同步到 Bukkit 生命值
    full_on_init: true         # 初始化时是否填满
  mana:
    display_name: "法力值"
    default_max: 100.0
    min_max: 0.0
    max_max: 99999.0
    sync_to_bukkit: false
    full_on_init: true

attributes:
  physical_attack: 0.0
  physical_defense: 0.0
  physical_damage_bonus: 0.0
  # ... 其他属性默认值
```

### 资源定义参数

| 参数             | 类型    | 说明                                |
| ---------------- | ------- | ----------------------------------- |
| `display_name`   | String  | 显示名称                            |
| `default_max`    | double  | 默认最大值                          |
| `min_max`        | double  | 最小上限                            |
| `max_max`        | double  | 最大上限                            |
| `sync_to_bukkit` | boolean | 是否同步到 Bukkit（仅 health 有效） |
| `full_on_init`   | boolean | 玩家首次加入时是否填满              |

***

## 自定义配置目录

插件支持在 `defaults/` 目录外创建自定义配置：

```
Emaki_Attribute/
    ├── defaults/           # 默认配置（版本同步时只补缺失项）
    ├── attributes/         # 自定义属性
    ├── damage_types/       # 自定义伤害类型
    ├── lore_formats/       # 自定义词条格式
    └── profiles/           # 自定义默认配置
```

### 加载顺序

1. 加载 `defaults/` 目录下的默认配置
2. 如果版本号变化，只补齐默认文件中新增加的缺失键
3. 加载根目录下的自定义配置（覆盖同名配置）
4. 按文件名字母顺序加载

***

## 管理命令

### 命令列表

| 命令                                   | 权限                  | 说明             |
| -------------------------------------- | --------------------- | ---------------- |
| `/emakiattribute reload`               | emakiattribute.reload | 重载配置         |
| `/emakiattribute resync [player\|all]` | emakiattribute.resync | 重新同步属性     |
| `/emakiattribute preview [slot]`       | -                     | 预览物品词条解析 |
| `/emakiattribute dump [player]`        | emakiattribute.debug  | 导出玩家属性快照 |
| `/emakiattribute lint`                 | emakiattribute.debug  | 检查配置错误     |
| `/emakiattribute help`                 | -                     | 显示帮助         |

### 权限节点

| 权限                    | 说明                         |
| ----------------------- | ---------------------------- |
| `emakiattribute.admin`  | 管理员权限（包含所有子权限） |
| `emakiattribute.reload` | 重载配置权限                 |
| `emakiattribute.resync` | 同步属性权限                 |
| `emakiattribute.debug`  | 调试命令权限                 |

***

## 与 MythicMobs 集成

### 自动集成

当检测到 MythicMobs 时，插件会自动注册桥接监听器。

### 技能伤害配置

在 MythicMobs 技能配置中使用自定义伤害类型：

```yaml
Skills:
  - damage{amount=100;damageType=spell} @target
```

***

## 常见问题

### Q: 插件无法启动？

检查以下事项：

1. 确认 Emaki CoreLib 已正确安装
2. 确认服务端版本为 Paper 1.21+
3. 确认 Java 版本为 21+
4. 查看启动日志中的错误信息

### Q: 伤害计算不生效？

1. 确认 `hard_lock_damage` 设置为 `true`
2. 检查伤害类型配置是否正确
3. 使用 `/emakiattribute dump` 查看玩家属性快照

### Q: 物品词条不解析？

1. 检查词条格式是否匹配 `lore_patterns` 正则
2. 使用 `/emakiattribute preview` 测试词条解析
3. 检查属性定义是否正确

***

## 下一步

- [属性系统](Emaki_Attribute-属性系统) - 了解属性定义与词条解析
- [伤害系统](Emaki_Attribute-伤害系统) - 配置伤害计算流程
- [属性平衡](Emaki_Attribute-属性平衡) - 理解属性语义与默认权重
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者集成指南
