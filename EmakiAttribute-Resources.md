# EmakiAttribute 资源系统

资源系统（Resource System）管理玩家/实体的**资源池**（如生命值、法力值等），负责资源的初始化、同步、恢复和持久化。

---

## 目录

- [EmakiAttribute 资源系统](#emakiattribute-资源系统)
  - [目录](#目录)
  - [核心概念](#核心概念)
  - [全局默认配置 (global.yml)](#全局默认配置-globalyml)
    - [resources 资源定义](#resources-资源定义)
      - [字段说明](#字段说明)
    - [attributes 默认属性](#attributes-默认属性)
  - [资源生命周期](#资源生命周期)
    - [初始化](#初始化)
    - [恢复（Regen）](#恢复regen)
    - [Bukkit 同步](#bukkit-同步)
    - [持久化](#持久化)

---

## 核心概念

| 概念                 | 说明                                                          |
| -------------------- | ------------------------------------------------------------- |
| **Resource（资源）** | 一个有上限的数值池，如 HP、Mana。有 `current` 和 `max` 两个值 |
| **ResourceSnapshot** | 单个资源的运行时快照，包含当前值、最大值、上次更新时间等      |
| **ResourceRegistry** | 管理所有已注册的资源类型                                      |
| **Profile**          | 属性组/资源组的集合，定义了一组默认值                         |

**与 Attribute 的关系：**
- 资源是特殊的「容器型」属性（`value_kind = RESOURCE`）
- 属性可以修改资源的 `max` 值（如装备增加最大法力）
- 资源的 `current` 值由独立的管理器维护

---

## 全局默认配置 (global.yml)

``global.yml`` 定义了新实体加入时的默认资源和属性。

### resources 资源定义

```yaml
id: global
priority: 0

resources:
  health:                              # ← 生命值资源
    display_name: "生命值"
    default_max: 20.0                  # 新实体的默认最大血量
    min_max: 1.0                       # 允许的最小最大值
    max_max: 2048.0                    # 允许的最大最大值上限
    sync_to_bukkit: true               # ★ 关键：同步到 Bukkit 原生血量
    full_on_init: true                 # 初始化时设为满状态

  mana:                                # ← 法力值资源
    display_name: "法力值"
    default_max: 100.0                 # 新实体的默认最大法力
    min_max: 0.0
    max_max: 99999.0
    sync_to_bukkit: false              # 法力值不对应 Bukkit 原生属性
    full_on_init: true
```

#### 字段说明

| 字段             | 类型    | 说明                                                 |
| ---------------- | ------- | ---------------------------------------------------- |
| `display_name`   | String  | 资源的显示名称                                       |
| `default_max`    | double  | 新实体/玩家的默认最大值                              |
| `min_max`        | double  | 最大值允许的最小下限（防止被减到不合理的小值）       |
| `max_max`        | double  | 最大值允许的上限（防止无限叠加）                     |
| `sync_to_bukkit` | boolean | 是否将此资源同步到 Bukkit 原生属性（仅 health 有效） |
| `full_on_init`   | boolean | 实体首次加载时是否将 current 设为 max                |

### attributes 默认属性

```yaml
attributes:
  physical_attack: 0.0
  physical_defense: 0.0
  physical_damage_bonus: 0.0
  physical_crit_rate: 0.0
  physical_crit_damage: 0.0
  projectile_attack: 0.0
  projectile_damage_bonus: 0.0
  projectile_crit_rate: 0.0
  projectile_crit_damage: 0.0
  projectile_defense: 0.0
  spell_attack: 0.0
  spell_damage_bonus: 0.0
  spell_crit_rate: 0.0
  spell_crit_damage: 0.0
  spell_defense: 0.0
  health_regen: 0.0
  mana_regen: 0.0
```

这些是所有新实体/玩家的**基准属性值**。装备、锻造品、Buff 效果会在这些基础上叠加。

---

## 资源生命周期

### 初始化

当玩家首次加入服务器或首次被系统识别时：

```
1. 加载 global profile
   │
2. 为每个 resource 创建 ResourceSnapshot
   │  ├─ health: current=20, max=20
   │  └─ mana: current=100, max=100
   │
3. 如果 sync_to_bukkit=true (health):
   │  └─ player.setMaxHealth(20)
   │     player.setHealth(20)
   │
4. 存入内存缓存 + 可选持久化到数据库
```

### 恢复（Regen）

具有 `health_regen` 或 `mana_regen` 属性的实体，会按固定间隔自动恢复：

```mermaid
flowchart TD
    A["每 tick（或每秒）检查"] --> B{"health_regen > 0?"}
    
    B -->|"是"| C["currentHealth +=<br/>health_regen / 20<br/>(每 tick 恢复量)"]
    C --> D["clamp(current, 0, maxHealth)"]
    
    B -->|"否"| E{"mana_regen > 0?"}
    
    E -->|"是"| F["currentMana +=<br/>mana_regen / 20"]
    F --> G["clamp(current, 0, maxMana)"]
    
    E -->|"否"| H["更新 Lore 显示<br/>（如果开启了资源 Lore）"]
    
    D --> H
    G --> H
    
    style A fill:#e3f2fd
    style B fill:#fff9c4
    style E fill:#fff9c4
    style C fill:#e8f5e9
    style F fill:#fce4ec
    style H fill:#f3e5f5
```

**注意：** `health_regen` 的 value_kind 通常为 `REGEN`，Lore 格式为 `{displayName}: ±{value}/s`。

### Bukkit 同步

当 `sync_to_bukkit: true` 时（目前仅 health），系统会：


> **重要：** `sync_to_bukkit: false` 的资源（如 mana）完全由 EmakiAttribute 自行管理，Bukkit 不感知其存在。需要通过自定义计分板、ActionBar 或 BossBar 向玩家展示。

### 持久化

资源数据在以下时机保存：
- 玩家退出服务器时
- 服务器关闭时
- 定期自动保存（可配置间隔）
- 手动调用 save 命令时

存储格式通常为 YAML 或数据库，包含每个资源的 `current` 和 `max` 值。

