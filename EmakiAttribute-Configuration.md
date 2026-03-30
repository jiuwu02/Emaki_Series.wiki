# 配置说明

本文档详细介绍 EmakiAttribute 的所有配置项及其用法。

## 配置文件位置

```
plugins/EmakiAttribute/
├── config.yml              # 主配置文件
├── attribute_balance.yml   # 属性平衡配置
├── attributes/             # 属性定义目录
├── damage_types/           # 伤害类型目录
├── lore_formats/           # Lore格式目录
├── profiles/               # 默认属性配置
└── lang/                   # 语言文件
```

## 主配置文件 (config.yml)

### 完整配置示例

```yaml
config_version: "1.2"
debug: false
language: zh_CN
hard_lock_damage: true
default_damage_type: physical
regen_interval_ticks: 20
sync_delay_ticks: 1

synthetic_hit_feedback:
  knockback: true
  knockback_strength: 0.4
  hurt_sound: true

allowed_damage_causes:
  - cause: CONTACT
    damage_type: physical
    damage: 1
  - cause: SUFFOCATION
    damage_type: physical
    damage: 1
  # ... 更多伤害来源
```

### 配置项详解

#### config_version

| 属性   | 值               |
| ------ | ---------------- |
| 类型   | String           |
| 默认值 | "1.2"            |
| 说明   | 配置文件版本标识 |

此值由插件内部使用，**请勿手动修改**。

---

#### debug

| 属性   | 值               |
| ------ | ---------------- |
| 类型   | Boolean          |
| 默认值 | false            |
| 说明   | 是否启用调试模式 |

启用后会输出详细的伤害计算日志。

---

#### language

| 属性   | 值       |
| ------ | -------- |
| 类型   | String   |
| 默认值 | zh_CN    |
| 说明   | 语言设置 |

对应 `lang/` 目录下的语言文件。

---

#### hard_lock_damage

| 属性   | 值                   |
| ------ | -------------------- |
| 类型   | Boolean              |
| 默认值 | true                 |
| 说明   | 是否完全接管伤害系统 |

设为 `true` 时，插件会完全接管原版伤害计算，所有伤害都通过属性系统处理。

---

#### default_damage_type

| 属性   | 值           |
| ------ | ------------ |
| 类型   | String       |
| 默认值 | physical     |
| 说明   | 默认伤害类型 |

当无法确定伤害类型时使用的默认类型。

---

#### regen_interval_ticks

| 属性   | 值                       |
| ------ | ------------------------ |
| 类型   | int                      |
| 默认值 | 20                       |
| 说明   | 资源恢复检查间隔（tick） |

控制生命值、法力值等资源的恢复频率。默认20tick（1秒）。

---

#### sync_delay_ticks

| 属性   | 值                   |
| ------ | -------------------- |
| 类型   | int                  |
| 默认值 | 1                    |
| 说明   | 属性同步延迟（tick） |

属性变化后同步到原版属性的延迟时间。

---

#### synthetic_hit_feedback

| 属性 | 值               |
| ---- | ---------------- |
| 类型 | Section          |
| 说明 | 合成打击反馈配置 |

控制伤害反馈效果。

**子配置项**：

| 配置项               | 类型    | 默认值 | 说明             |
| -------------------- | ------- | ------ | ---------------- |
| `knockback`          | Boolean | true   | 是否启用击退效果 |
| `knockback_strength` | Float   | 0.4    | 击退强度         |
| `hurt_sound`         | Boolean | true   | 是否播放受伤音效 |

---

#### allowed_damage_causes

| 属性 | 值                 |
| ---- | ------------------ |
| 类型 | List               |
| 说明 | 允许的伤害来源配置 |

定义哪些原版伤害来源会被转换为属性伤害。

**配置格式**：

```yaml
allowed_damage_causes:
  - cause: CONTACT        # 伤害原因类型
    damage_type: physical # 转换的伤害类型
    damage: 1             # 基础伤害值
```

**支持的伤害原因**：

| 原因          | 说明                 |
| ------------- | -------------------- |
| CONTACT       | 接触伤害（仙人掌等） |
| SUFFOCATION   | 窒息伤害             |
| FALL          | 摔落伤害             |
| FLY_INTO_WALL | 撞墙伤害             |
| FIRE          | 火焰伤害             |
| FIRE_TICK     | 燃烧伤害             |
| LAVA          | 岩浆伤害             |
| DROWNING      | 溺水伤害             |
| VOID          | 虚空伤害             |
| LIGHTNING     | 闪电伤害             |
| STARVATION    | 饥饿伤害             |
| FREEZE        | 冻结伤害             |

## 属性平衡配置 (attribute_balance.yml)

属性平衡配置用于调整全局属性系数。

```yaml
# 全局属性系数
global_multiplier:
  damage: 1.0
  defense: 1.0
  health: 1.0

# 等级缩放
level_scaling:
  enabled: true
  formula: "base * (1 + level * 0.1)"
```

## 默认属性配置 (profiles/global.yml)

定义玩家/实体的默认属性值。

```yaml
# 玩家默认属性
player:
  health:
    base: 100
    per_level: 10
  physical_attack:
    base: 10
  physical_defense:
    base: 5

# 怪物默认属性
monster:
  health:
    base: 50
  physical_attack:
    base: 5
```

## Lore格式配置 (lore_formats/)

Lore格式定义了如何从物品描述中解析属性值。

### default_flat.yml

```yaml
id: default_flat
patterns:
  - regex: "物理攻击: ([+-]?\\d+\\.?\\d*)"
    attribute: physical_attack
    group: 1
  - regex: "物理防御: ([+-]?\\d+\\.?\\d*)"
    attribute: physical_defense
    group: 1
```

### default_percent.yml

```yaml
id: default_percent
patterns:
  - regex: "伤害加成: ([+-]?\\d+\\.?\\d*)%"
    attribute: physical_damage_bonus
    group: 1
    is_percent: true
```

## 语言文件 (lang/zh_CN.yml)

```yaml
version: "1.0"
messages:
  prefix: "<gray>[<gold>EmakiAttribute</gold>]</gray>"
  reload_success: "<green>配置重载成功!</green>"
  reload_failed: "<red>配置重载失败: {error}</red>"
  no_permission: "<red>你没有权限执行此操作!</red>"
  
  # 伤害消息
  damage_attacker: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
  damage_target: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
  critical_hit: "<gold>[暴击!]</gold>"
```

## 配置重载

使用以下命令重载配置：

```
/eattr reload
```

**注意**：
- 属性定义和伤害类型需要重启服务器才能完全生效
- 主配置和语言文件支持热重载

## 配置最佳实践

### 1. 合理设置伤害锁定

如果您的服务器有其他伤害相关插件，建议先设为 `false` 测试：

```yaml
hard_lock_damage: false
```

确认无冲突后再启用。

### 2. 调整恢复间隔

根据服务器性能调整恢复间隔：

```yaml
regen_interval_ticks: 40  # 2秒检查一次
```

### 3. 过滤不需要的伤害来源

只保留需要的伤害来源配置：

```yaml
allowed_damage_causes:
  - cause: FALL
    damage_type: physical
    damage: 1
  - cause: VOID
    damage_type: physical
    damage: 999
```

## 下一步

- [属性定义](EmakiAttribute-Attribute-Definition) - 学习创建自定义属性
- [伤害类型](EmakiAttribute-Damage-Types) - 了解伤害计算系统
- [API参考](EmakiAttribute-API-Reference) - 开发者集成指南
