# 蓝图系统

本文档介绍锻造蓝图的设计与配置。

## 蓝图文件位置

蓝图定义文件位于 `plugins/EmakiForge/blueprints/` 目录下。

```
blueprints/
├── universal_blueprint.yml
├── weapon_sword.yml
└── ...
```

## 蓝图概述

蓝图是锻造系统的解锁凭证。玩家需要拥有对应的蓝图才能使用特定的锻造配方。蓝图系统提供了灵活的配方权限控制机制。

### 蓝图的作用

1. **配方解锁** - 拥有蓝图才能使用对应配方
2. **配方分类** - 通过标签组织相关配方
3. **进度系统** - 玩家需要收集蓝图来解锁更多配方

## 蓝图结构

### 完整示例

```yaml
id: "weapon_sword"
display_name: "<gold>剑类锻造蓝图</gold>"
description:
  - "<gray>记载着剑类武器锻造方法的蓝图"
  - "<gray>可用于锻造各种剑类武器"

item: "ni-blueprint_sword"

tags:
  - "weapon"
  - "sword"
  - "melee"

recipes:
  - "flame_sword"
  - "ice_sword"
  - "thunder_sword"
```

## 配置项详解

### 基础配置

#### id

| 属性 | 值               |
| ---- | ---------------- |
| 类型 | String           |
| 必需 | 是               |
| 说明 | 蓝图的唯一标识符 |

***

#### display\_name

| 属性 | 值             |
| ---- | -------------- |
| 类型 | String         |
| 必需 | 是             |
| 说明 | 蓝图的显示名称 |

***

#### description

| 属性 | 值             |
| ---- | -------------- |
| 类型 | List           |
| 必需 | 否             |
| 说明 | 蓝图的描述文本 |

***

#### item

| 属性 | 值           |
| ---- | ------------ |
| 类型 | String       |
| 必需 | 是           |
| 说明 | 蓝图物品来源 |

### 标签配置 (tags)

标签用于配方匹配和蓝图分类。

```yaml
tags:
  - "weapon"
  - "sword"
  - "melee"
```

配方可以通过标签匹配蓝图：

```yaml
blueprint_requirements:
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "tag"
          value: "weapon"
        count: 1
```

### 配方关联 (recipes)

指定蓝图可以解锁的配方列表。

```yaml
recipes:
  - "flame_sword"
  - "ice_sword"
  - "thunder_sword"
```

## 蓝图类型示例

### 通用蓝图

通用蓝图可以用于多种配方。

```yaml
id: "universal_blueprint"
display_name: "<aqua>通用锻造蓝图</aqua>"
description:
  - "<gray>记载着基础锻造方法的蓝图"
  - "<gray>可用于多种配方的锻造"

item: "ni-blueprint_universal"

tags:
  - "universal"

recipes:
  - "basic_sword"
  - "basic_pickaxe"
  - "basic_armor"
```

### 专用蓝图

专用蓝图只能用于特定类型的配方。

```yaml
id: "weapon_sword"
display_name: "<gold>剑类锻造蓝图</gold>"
description:
  - "<gray>记载着剑类武器锻造方法的蓝图"

item: "ni-blueprint_sword"

tags:
  - "weapon"
  - "sword"

recipes:
  - "flame_sword"
  - "ice_sword"
  - "thunder_sword"
  - "shadow_blade"
```

### 高级蓝图

高级蓝图用于稀有配方。

```yaml
id: "legendary_blueprint"
display_name: "<dark_purple>传说锻造蓝图</dark_purple>"
description:
  - "<gold>记载着传说武器锻造方法的蓝图"
  - "<dark_purple>极其珍贵..."

item: "ni-blueprint_legendary"

tags:
  - "legendary"
  - "weapon"

recipes:
  - "excalibur"
  - "muramasa"
  - "durandal"
```

## 配方蓝图需求

配方可以配置多种蓝图需求模式。

### 必须拥有特定蓝图

```yaml
blueprint_requirements:
  - requirement_mode: "all_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
```

### 拥有任一蓝图即可

```yaml
blueprint_requirements:
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
      - selector:
          kind: "id"
          value: "universal_blueprint"
        count: 1
```

### 按标签匹配

```yaml
blueprint_requirements:
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "tag"
          value: "weapon"
        count: 1
```

### 多蓝图需求

```yaml
blueprint_requirements:
  - requirement_mode: "all_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "fire_mastery"
        count: 1
      - selector:
          kind: "tag"
          value: "elemental"
        count: 1
```

## 创建自定义蓝图

### 步骤1：创建文件

在 `blueprints/` 目录下创建新的YAML文件。

### 步骤2：定义基础信息

```yaml
id: "custom_blueprint"
display_name: "<aqua>自定义蓝图</aqua>"
description:
  - "<gray>这是一个自定义蓝图"
item: "ni-custom_blueprint"
```

### 步骤3：配置标签

```yaml
tags:
  - "custom"
  - "special"
```

### 步骤4：关联配方

```yaml
recipes:
  - "custom_weapon_1"
  - "custom_weapon_2"
```

### 步骤5：重启服务器

蓝图配置需要重启服务器才能生效。

## 最佳实践

### 1. 合理设计蓝图层级

```
通用蓝图 → 基础配方
  │
  ├─ 武器蓝图 → 武器配方
  │   ├─ 剑类蓝图 → 剑类配方
  │   └─ 弓类蓝图 → 弓类配方
  │
  └─ 防具蓝图 → 防具配方
      ├─ 头盔蓝图
      └─ 胸甲蓝图
```

### 2. 使用标签组织蓝图

```yaml
tags:
  - "weapon"      # 武器类
  - "armor"       # 防具类
  - "accessory"   # 饰品类
  - "legendary"   # 传说级
```

### 3. 配置清晰的描述

```yaml
description:
  - "<gray>━━━━━━━━━━━━━━━━━━━━</gray>"
  - "<gold>剑类锻造蓝图</gold>"
  - "<gray>━━━━━━━━━━━━━━━━━━━━</gray>"
  - "<gray>可用于锻造:</gray>"
  - "<yellow>  - 烈焰之剑</yellow>"
  - "<yellow>  - 冰霜之剑</yellow>"
  - "<yellow>  - 雷霆之剑</yellow>"
```

## 下一步

- [配方系统](EmakiForge-Recipe-System) - 学习创建锻造配方
- [材料系统](EmakiForge-Material-System) - 了解材料配置
