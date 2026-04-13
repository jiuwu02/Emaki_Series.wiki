# EmakiAttribute

EmakiAttribute 是 Emaki 插件套件中的 **RPG 属性与战斗系统 v3.0.0**。它提供了完整的属性定义、多阶段伤害计算引擎、HP/Mana 资源管理、PDC 属性读写 API 以及与其他插件的无缝集成能力。

## 基本信息

| 项目     | 说明                                                |
| -------- | --------------------------------------------------- |
| 插件名   | EmakiAttribute                                      |
| 主命令   | `/emakiattribute`（别名：`/eattribute`、`/ea`） |
| 版本     | **3.0.0**                                           |
| 必需依赖 | EmakiCoreLib 3.0.0                                  |
| 可选依赖 | MythicMobs、PlaceholderAPI、MMOItems                |
| API      | Spigot 1.21.11 / Adventure 4.26.1                    |

## 系统架构概览

```mermaid
graph TB
    subgraph 输入层["输入层"]
        LORE["Lore 解析器<br/>Lore Parser"]
        PDC["PDC 属性 API<br/>PdcAttributeApi"]
        MMO["MMOItems 桥接<br/>MmoItemsBridge"]
        MYTHIC["MythicMobs 桥接<br/>MythicBridge"]
    end

    subgraph 核心层["核心处理层"]
        REGISTRY["属性注册表<br/>AttributeRegistry"]
        ENGINE["伤害引擎<br/>DamageEngine"]
        STAGE["阶段计算器<br/>StageCalculator"]
        RESOURCE["资源管理器<br/>ResourceManagementService"]
    end

    subgraph 输出层["输出与集成"]
        VANILLA["原版属性同步<br/>VanillaAttributeSynchronizer"]
        LISTENER["事件监听器<br/>AttributeListener"]
        PAPI["PAPI 占位符<br/>PlaceholderExpansion"]
    end

    LORE --> REGISTRY
    PDC --> REGISTRY
    MMO --> REGISTRY
    MYTHIC --> ENGINE

    REGISTRY --> ENGINE
    ENGINE --> STAGE
    STAGE --> RESOURCE

    RESOURCE --> VANILLA
    RESOURCE --> LISTENER
    REGISTRY --> PAPI
```

## 主要功能模块

### 🎯 属性系统 (Attribute System)

完整的 RPG 属性定义与管理框架：

- **43+ 种预定义属性** - 覆盖物理/法术/投射物三大体系
- **属性类型** - 固定值（Flat）、百分比（Percent）、恢复类（Regen）
- **属性平衡** - 全局数值平衡参数配置
- **默认配置文件** - 开箱即用的属性组模板
- **Lore 格式化** - 多种可自定义的显示格式

**主要属性分类：**

| 类别         | 属性示例                                     |
| ------------ | -------------------------------------------- |
| 物理攻击     | physical_attack, physical_damage_bonus       |
| 物理防御     | physical_defense, physical_armor_penetration |
| 物理暴击     | physical_crit_rate, physical_crit_damage     |
| 法术攻击     | spell_attack, spell_damage_bonus             |
| 法术防御     | spell_defense, magic_penetration             |
| 法术暴击     | spell_crit_rate, spell_crit_damage           |
| 投射物攻击   | projectile_attack, projectile_damage_bonus   |
| 投射物防御   | projectile_defense, projectile_penetration   |
| 资源系统     | health, mana, health_regen, mana_regen       |
| 特殊效果     | dodge_chance, lifesteal, real_damage         |

详见 [属性系统文档](./EmakiAttribute-Attribute-System.md)

### ⚔️ 伤害引擎 (Damage Engine)

多阶段伤害计算引擎，特性包括：

- **3 种伤害类型** - Physical（物理）、Projectile（投射物）、Spell（法术）
- **多阶段计算** - 基础伤害 → 加成 → 暴击 → 穿透 → 最终修正
- **硬锁模式** - 可选强制接管所有原版伤害事件
- **白名单机制** - 精确控制哪些 DamageCause 被处理
- **合成反馈** - 击退效果和受伤音效模拟
- **缓存优化** - 伤害计算结果缓存提升性能
- **调试模式** - 详细战斗结算日志输出

**伤害计算流程：**

```mermaid
sequenceDiagram
    participant Event as EntityDamageEvent
    participant Listener as AttributeListener
    participant Engine as DamageEngine
    participant Stage as StageCalculator
    participant Resource as ResourceSystem

    Event->>Listener: 触发伤害事件
    Listener->>Listener: 检查 hard_lock / 白名单
    Listener->>Engine: 构建 DamageRequest
    Engine->>Stage: 阶段 1: 基础伤害计算
    Stage-->>Engine: baseDamage
    Engine->>Stage: 阶段 2: 属性加成
    Stage-->>Engine: attributeBonus
    Engine->>Stage: 阶段 3: 暴击判定
    Stage-->>Engine: critical (bool)
    Engine->>Stage: 阶段 4: 穿透/抗性
    Stage-->>Engine: finalDamage
    Engine->>Resource: 应用伤害到资源系统
    Engine-->>Listener: 返回 DamageResult
    Listener->>Event: 取消原版事件 / 设置最终伤害
```

详见 [伤害引擎文档](./EmakiAttribute-Damage-Engine.md)

### 💊 资源系统 (Resource System)

管理生命值、法力值等资源及其自然恢复：

- **HP/Mana 双资源** - 支持生命值和法力值
- **可配置回复间隔** - 默认每 20 tick（1秒）回复一次
- **最大值同步** - 自动同步到 Bukkit 原版 Max Health 属性
- **死亡重置** - 死亡时资源状态清理
- **PDC 持久化** - 数据持久化存储

详见 [资源系统文档](./EmakiAttribute-Resources.md)

### 🔌 PDC 属性 API (PDC Attribute API)

公开的属性读写接口，供其他插件接入：

- **源注册机制** - 第三方插件可注册自己的属性来源 ID
- **Payload 读写** - 在物品 PDC 中存储属性数据
- **元数据支持** - 除属性值外还可存储额外元信息
- **批量操作** - 支持读取/清除所有来源的数据
- **反射网关** - Forge/Strengthen 通过此接口软依赖接入

详见 [API 文档](./EmakiAttribute-API.md)

### 🔗 外部集成 (Integrations)

- **MythicMobs 桥接** - 怪物属性注入、技能条件检测
- **MMOItems 桥接** - 从 MMOItems 装备读取属性
- **PlaceholderAPI** - 提供丰富的占位符变量
- **原版属性同步** - 将 EA 属性同步到 Bukkit Attribute API

详见 [集成说明](./EmakiAttribute-Integrations.md) 和 [MythicMobs 技能文档](./EmakiAttribute-MythicMobs-Skills.md)

### 📋 条件系统 (Condition System)

基于表达式的条件规则框架：

- **装备等级检查** - 限制物品最低使用等级
- **绑定条件** - 物品绑定状态验证
- **Forge/Strengthen 条件** - 锻造/强化系统的前置条件
- **自定义扩展** - 支持添加新的条件类型

详见 [条件系统文档](./EmakiAttribute-Conditions.md)

## 文档导航

**安装与配置：**
- [安装指南](./EmakiAttribute-Installation.md)
- [命令与权限](./EmakiAttribute-Commands-and-Permissions.md)

**核心功能：**
- [属性系统详解](./EmakiAttribute-Attribute-System.md)
- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [资源系统](./EmakiAttribute-Resources.md)
- [条件系统](./EmakiAttribute-Conditions.md)
- [外部集成](./EmakiAttribute-Integrations.md)

**参考文档：**
- [PAPI 占位符](./EmakiAttribute-Placeholders.md)
- [MythicMobs 技能与条件](./EmakiAttribute-MythicMobs-Skills.md)

**开发相关：**
- [API 文档](./EmakiAttribute-API.md)

**帮助：**
- [常见问题](./EmakiAttribute-FAQ.md)

## 配置文件结构

插件数据目录 `plugins/EmakiAttribute/` 下会生成：

```
EmakiAttribute/
├── config.yml                 # 主配置文件
│   ├── debug                  # 调试模式开关
│   ├── language               # 语言设置
│   ├── hard_lock_damage       # 硬锁模式
│   ├── allowed_damage_causes  # 伤害原因白名单
│   └── synthetic_hit_feedback # 合成伤害反馈配置
├── attribute_balance.yml      # 属性平衡参数
├── attributes/                # 属性定义目录（43+ 个 .yml 文件）
│   ├── physical_attack.yml
│   ├── physical_defense.yml
│   ├── spell_attack.yml
│   └── ...
├── damage_types/              # 伤害类型定义
│   ├── physical.yml
│   ├── projectile.yml
│   └── spell.yml
├── conditions/                # 条件规则
│   ├── default_bind.yml
│   ├── default_equipment_level.yml
│   ├── forge.yml
│   └── strengthen.yml
├── lore_formats/              # Lore 显示格式模板
│   ├── default_flat.yml
│   ├── default_percent.yml
│   └── default_regen.yml
├── profiles/                  # 默认属性组
│   └── global.yml
└── lang/
    └── zh_CN.yml              # 中文语言包
```

## 快速上手

### 1. 安装并启动插件

确保 `EmakiCoreLib-3.0.0.jar` 已安装，然后放入 `EmakiAttribute-3.0.0.jar` 并重启服务器。

### 2. 配置基础属性

编辑 `attributes/physical_attack.yml`：

```yaml
id: physical_attack
name: "物理攻击"
icon: IRON_SWORD
value_kind: FLAT
default_value: 0.0
min_value: 0.0
max_value: 10000.0
lore_format: default_flat
```

### 3. 给物品添加属性 Lore

在物品的 Lore 中添加格式化的属性行：

```
§7物理攻击: §f+15
§7暴击率: §f12.5%
§7物理防御: §f+8
```

### 4. 测试伤害计算

使用调试模式观察伤害计算过程：

```yaml
# config.yml
debug: true
```

然后在控制台查看详细的战斗日志。

### 5. 使用命令管理

```bash
/emakiattribute reload    # 重载配置
/emakiattribute resync    # 强制同步属性
/emakiattribute debug     # 切换调试模式
```

## v3.0.0 更新亮点

### 🆕 新增功能

- **PDC 属性 API 正式公开** - 完整的读写接口和源注册机制
- **Adventure API 集成** - 富文本支持
- **增强的条件系统** - 更灵活的表达式评估
- **性能优化** - 伤害计算缓存、异步处理改进

### 🔧 改进优化

- **Spigot API 升级至 1.21.11**
- **伤害事件处理重构** - 更稳定的事件接管逻辑
- **Lore 解析器增强** - 支持更多格式变体
- **调试日志完善** - 更详细的战斗结算信息

### ⚠️ 架构变更

- **Forge/Strengthen 不再硬依赖 Attribute** - 改为通过 ReflectivePdcAttributeGateway 软依赖接入
- 移除部分旧版内置技能属性（改由外部配置）

---

> 💡 **提示**: EmakiAttribute 是可选模块。如果你只需要锻造或强化功能而不需要复杂的属性战斗系统，可以不安装此插件。EmakiForge 和 EmakiStrengthen 会自动禁用属性相关功能。
