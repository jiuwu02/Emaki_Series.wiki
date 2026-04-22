# Attribute 属性系统 (Attribute System) v3.2.0

属性系统是 EmakiAttribute v3.2.0 的**基础数据层**，负责定义、存储和管理所有 RPG 属性。它基于 Minecraft 的 PersistentDataContainer (PDC) API 实现了高效、可靠的属性持久化方案。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["属性注册表"]
        REGISTRY["AttributeRegistry<br/>43 个内置属性"]
        DEFS["YAML 定义<br/>attributes/*.yml"]
        CUSTOM["自定义扩展"]
    end

    subgraph 存储层["数据存储"]
        PDC["ItemStack PDC<br/>物品属性载荷"]
        PAYLOAD["PdcAttributePayload<br/>sourceId + attributes + meta"]
    end

    subgraph 访问层["API 接口"]
        API["PdcAttributeApi<br/>公开接口"]
        READ["read / readAll"]
        WRITE["write / clear"]
        SOURCE["registerSource / unregisterSource"]
    end

    subgraph 值类型["AttributeValueKind"]
        FLAT["FLAT 固定值"]
        PERCENT["PERCENT 百分比"]
        CHANCE["CHANCE 概率"]
        REGEN["REGEN 回复"]
        RESOURCE["RESOURCE 资源上限"]
        DERIVED["DERIVED 派生"]
    end

    subgraph 目标类型["AttributeTargetType"]
        DAMAGE["DAMAGE 伤害类"]
        RESOURCE_T["RESOURCE 资源类"]
        GENERIC["GENERIC 通用"]
        VANILLA["VANILLA 原版映射"]
    end

    DEFS --> REGISTRY
    REGISTRY --> FLAT & PERCENT & CHANCE & REGEN & RESOURCE & DERIVED
    FLAT & PERCENT & CHANCE & REGEN & RESOURCE & DERIVED --> DAMAGE & RESOURCE_T & GENERIC & VANILLA
    DAMAGE & RESOURCE_T & GENERIC & VANILLA --> PDC
    PDC --> PAYLOAD
    PAYLOAD --> API
```

### 核心特性

- **PDC 原生存储** - 使用 Bukkit PDC API，无外部数据库依赖
- **Source 隔离** - 通过 `sourceId` 区分不同来源（forge、strengthen、gem 等）
- **YAML 驱动定义** - 每个属性一个 YAML 文件，支持热加载
- **6 种值类型** - FLAT / PERCENT / CHANCE / REGEN / RESOURCE / DERIVED
- **4 种目标类型** - DAMAGE / RESOURCE / GENERIC / VANILLA
- **Lore 自动格式化** - 根据值类型自动选择显示模板

---

## 内置属性列表（43 个）

所有属性定义位于 `attributes/` 目录下，每个 `.yml` 文件对应一个属性。以下按功能分类列出：

### 🔴 物理攻击系（Physical Attack）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `physical_attack` | 物理伤害 | FLAT | DAMAGE | 固定物理伤害加成 |
| `physical_defense` | 物理防御 | FLAT | DAMAGE | 固定物理防御减伤 |
| `physical_crit_rate` | 暴击率 | CHANCE | DAMAGE | 物理暴击概率（0-100） |
| `physical_crit_damage` | 暴击伤害 | FLAT | DAMAGE | 物理暴击伤害倍率加成 |
| `physical_crit_evasion` | 抗暴击 | CHANCE | DAMAGE | 抵抗物理暴击的概率 |
| `physical_crit_multiplier_resistance` | 暴击倍率抵抗 | PERCENT | DAMAGE | 降低敌方暴击倍率效果 |
| `physical_damage_bonus` | 物理增伤 | PERCENT | DAMAGE | 物理伤害百分比加成 |
| `physical_armor_penetration` | 护甲穿透 | FLAT | DAMAGE | 忽略目标部分物理防御 |

### 🔵 法术攻击系（Spell Attack）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `spell_attack` | 法术伤害 | FLAT | DAMAGE | 固定法术伤害加成 |
| `spell_defense` | 法术防御 | FLAT | DAMAGE | 固定法术防御减伤 |
| `spell_crit_rate` | 法术暴击率 | CHANCE | DAMAGE | 法术暴击概率（0-100） |
| `spell_crit_damage` | 法术暴伤 | FLAT | DAMAGE | 法术暴击伤害倍率加成 |
| `spell_damage_bonus` | 法术增伤 | PERCENT | DAMAGE | 法术伤害百分比加成 |
| `magic_penetration` | 法术穿透 | FLAT | DAMAGE | 忽略目标部分法术防御 |
| `magic_crit_evasion` | 法术抗暴 | CHANCE | DAMAGE | 抵抗法术暴击的概率 |
| `magic_crit_multiplier_resistance` | 法术暴伤抵抗 | PERCENT | DAMAGE | 降低敌方法术暴击倍率效果 |

### 🟢 投射物攻击系（Projectile Attack）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `projectile_attack` | 投射物伤害 | FLAT | DAMAGE | 固定投射物伤害加成 |
| `projectile_defense` | 投射物防御 | FLAT | DAMAGE | 固定投射物防御减伤 |
| `projectile_crit_rate` | 投射物暴击率 | CHANCE | DAMAGE | 投射物暴击概率（0-100） |
| `projectile_crit_damage` | 投射物暴伤 | FLAT | DAMAGE | 投射物暴击伤害倍率加成 |
| `projectile_damage_bonus` | 投射物增伤 | PERCENT | DAMAGE | 投射物伤害百分比加成 |
| `projectile_penetration` | 投射物穿透 | FLAT | DAMAGE | 忽略目标部分投射物防御 |
| `projectile_crit_evasion` | 投射物抗暴 | CHANCE | DAMAGE | 抵抗投射物暴击的概率 |
| `projectile_crit_multiplier_resistance` | 投射物暴伤抵抗 | PERCENT | DAMAGE | 降低敌方投射物暴击倍率效果 |

### ❤️ 资源与生存系（Resource & Survival）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `health` | 生命值 | RESOURCE | RESOURCE | 最大生命值加成 |
| `mana` | 法力值 | RESOURCE | RESOURCE | 最大法力值加成 |
| `health_regen` | 生命回复 | REGEN | RESOURCE | 每秒生命恢复量 |
| `mana_regen` | 法力回复 | REGEN | RESOURCE | 每秒法力恢复量 |
| `dodge_chance` | 闪避率 | CHANCE | GENERIC | 完全躲避攻击的概率（0-100） |
| `lifesteal` | 吸血 | FLAT | GENERIC | 固定数值吸血回复 |
| `lifesteal_resistance` | 吸血抗性 | FLAT | GENERIC | 降低敌方吸血效果 |
| `percentage_lifesteal` | 百分比吸血 | PERCENT | GENERIC | 按造成伤害百分比吸血 |
| `real_damage` | 真实伤害 | FLAT | GENERIC | 无视防御的直接伤害 |

### ⚡ 移动与速度系（Movement & Speed）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `speed` | 移动速度 | FLAT | GENERIC | 移动速度加成 |
| `movement_speed` | 行走速度 | FLAT | VANILLA | 映射到原版 generic.movement_speed |
| `attack_speed` | 攻击速度 | FLAT | VANILLA | 映射到原版 generic.attack_speed |
| `attack_speed_vanilla` | 攻速(原版) | FLAT | VANILLA | 直接修改原版攻击速度属性 |

### 📐 其他通用系（Generic）

| 属性 ID | 显示名称 | 值类型 | 目标类型 | 说明 |
|---------|---------|--------|---------|------|
| `max_health_vanilla` | 最大生命(原版) | FLAT | VANILLA | 映射到原版 generic.max_health |
| `attribute_power` | 战斗力系数 | FLAT | GENERIC | 综合战力评分权重 |
| `entity_scale` | 实体缩放 | FLAT | GENERIC | 实体模型缩放比例 |
| `entity_interaction_range` | 交互距离 | FLAT | GENERIC | 实体交互范围 |
| `block_interaction_range` | 方块交互距离 | FLAT | GENERIC | 方块交互范围 |

---

## 属性定义结构

每个属性由一个独立的 YAML 文件定义：

```yaml
# ========================================
# EmakiAttribute 属性定义 - physical_attack
# ========================================

# 属性 ID（必须与文件名一致，全局唯一）
id: physical_attack

# 显示名称（用于 Lore、GUI、调试信息）
display_name: "物理伤害"

# 值类型：FLAT / PERCENT / CHANCE / REGEN / RESOURCE / DERIVED
value_kind: FLAT

# 目标类型：DAMAGE / RESOURCE / GENERIC / VANILLA
target_type: DAMAGE

# 目标 ID：
#   DAMAGE 类型 → 对应 damage_types/ 下的伤害类型 ID
#   RESOURCE 类型 → 对应资源名称（health/mana）
#   GENERIC/VANILLA → 自定义标识符
target_id: physical

# 默认值（属性未被任何来源提供时的初始值）
default_value: 0.0

# 数值范围限制
min_value: -999999.0
max_value: 999999.0

# 是否允许负值（false 时负值被钳制为 0）
allow_negative: true

# 优先级（多个来源提供同一属性时，优先级高的优先读取）
priority: 100

# Lore 格式 ID（对应 lore_formats/ 下的模板文件）
lore_format_id: default_flat

# 战斗力评分权重（1.0 = 标准权重，0.0 = 不计入评分）
attribute_power: 1.0

# 描述文本
description: "Adds flat physical damage."
```

### AttributeValueKind（值类型）

| 枚举值 | 含义 | 典型示例 | Lore 显示样式 |
|-------|------|---------|-------------|
| `FLAT` | 固定数值加成 | `physical_attack: 50` | `+50 物理伤害` |
| `PERCENT` | 百分比加成 | `physical_damage_bonus: 15.0` | `+15% 物理增伤` |
| `CHANCE` | 概率值（0-100） | `dodge_chance: 15.0` | `闪避率 +15%` |
| `REGEN` | 每秒回复量 | `health_regen: 5.0` | `+5.0 生命回复/s` |
| `RESOURCE` | 资源上限加成 | `health: 200.0` | `生命值 +200` |
| `DERIVED` | 派生计算值 | — | 由公式动态计算 |

### AttributeTargetType（目标类型）

| 枚举值 | 含义 | 参与伤害结算 |
|-------|------|------------|
| `DAMAGE` | 伤害类属性，参与伤害流水线计算 | ✅ 是 |
| `RESOURCE` | 资源类属性，影响 HP/Mana 上限 | ❌ 否 |
| `GENERIC` | 通用属性，不直接参与伤害结算 | ❌ 否 |
| `VANILLA` | 映射到 Bukkit 原版 Attribute | ❌ 否 |

---

## 公开 API：PdcAttributeApi

```java
public interface PdcAttributeApi {

    // === Source 管理（来源注册）===
    boolean registerSource(String sourceId);       // 注册写入来源
    void unregisterSource(String sourceId);         // 注销来源
    boolean isRegisteredSource(String sourceId);    // 检查来源是否已注册
    Set<String> registeredSources();                // 获取所有已注册来源

    // === 写入操作 ===
    boolean write(ItemStack itemStack, PdcAttributePayload payload);           // 写入完整载荷
    boolean write(ItemStack itemStack, String sourceId,                       // 使用原始值快速写入
                 Map<String, Double> attributes, Map<String, String> meta);

    // === 读取操作 ===
    PdcAttributePayload read(ItemStack itemStack, String sourceId);            // 读取指定来源的载荷
    Map<String, PdcAttributePayload> readAll(ItemStack itemStack);             // 读取所有来源的载荷

    // === 清除操作 ===
    boolean clear(ItemStack itemStack, String sourceId);     // 清除指定来源
    void clearAll(ItemStack itemStack);                      // 清除所有来源
}
```

### PdcAttributePayload 数据模型

```java
public record PdcAttributePayload(
    String sourceId,              // 来源标识（如 "forge"、"strengthen"、"gem"）
    Map<String, Double> attributes,  // 属性键值对（如 {"physical_attack": 50.0}）
    Map<String, String> meta,         // 元数据（如 {"star": "5", "quality": "legendary"}）
    int schemaVersion,            // 数据模式版本（当前为 1）
    long updatedAt               // 最后更新时间戳
)
```

### API 使用示例

```java
// 获取 PdcAttributeApi（通过 Bukkit Service 注册）
PdcAttributeApi api = Bukkit.getServicesManager()
    .getRegistration(PdcAttributeApi.class)
    .getProvider();

// === 注册你的插件作为属性来源 ===
api.registerSource("my_plugin");

// === 写入属性到物品 ===
Map<String, Double> attrs = new LinkedHashMap<>();
attrs.put("physical_attack", 50.0);
attrs.put("physical_crit_rate", 10.0);
attrs.put("health", 100.0);

Map<String, String> meta = new LinkedHashMap<>();
meta.put("rarity", "epic");
meta.put("level", "15");

boolean success = api.write(itemStack, "my_plugin", attrs, meta);

// === 读取属性 ===
PdcAttributePayload payload = api.read(itemStack, "forge");
if (payload != null) {
    double attack = payload.attributes().getOrDefault("physical_attack", 0.0);
    String quality = payload.meta().getOrDefault("quality", "common");
}

// === 读取所有来源的属性 ===
Map<String, PdcAttributePayload> allPayloads = api.readAll(itemStack);
allPayloads.forEach((sourceId, payload) -> {
    System.out.println(sourceId + ": " + payload.attributes());
});

// === 清除特定来源 ===
api.clear(itemStack, "my_plugin");

// === 清除全部 ===
api.clearAll(itemStack);
```

---

## Source 来源隔离机制

EmakiAttribute 使用 **sourceId** 来区分不同模块写入的属性数据，避免冲突：

```mermaid
graph LR
    FORGE["EmakiForge<br/>sourceId: forge"]
    STR["EmakiStrengthen<br/>sourceId: strengthen"]
    GEM["EmakiGem<br/>sourceId: gem"]
    PLUGIN["第三方插件<br/>sourceId: custom"]

    FORGE --> ITEM["ItemStack PDC"]
    STR --> ITEM
    GEM --> ITEM
    PLUGIN --> ITEM

    ITEM --> PAYLOAD1["Payload[forge]<br/>physical_attack: 50"]
    ITEM --> PAYLOAD2["Payload[strengthen]<br/>physical_attack: 20"]
    ITEM --> PAYLOAD3["Payload[gem]<br/>health: 100"]
```

**各模块默认使用的 sourceId：**

| 模块 | sourceId | 用途 |
|-----|----------|------|
| EmakiForge | `forge` | 锻造时写入的属性 |
| EmakiStrengthen | `strengthen` | 强化时追加的属性 |
| EmakiGem | `gem` | 宝石镶嵌提供的属性 |
| 第三方插件 | 自定义 | 通过 `registerSource()` 注册 |

---

## 属性在伤害结算中的角色

属性通过 **DamageTypeDefinition** 中定义的伤害流水线参与结算。以物理伤害为例：

```yaml
# damage_types/physical.yml
stages:
  # 阶段 1：攻击力计算
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    flat_attributes: [physical_attack]          # 固定攻击力直接叠加
    percent_attributes: [physical_damage_bonus]  # 百分比增伤

  # 阶段 2：暴击判定
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [physical_crit_rate]      # 暴击率
    multiplier_attributes: [physical_crit_damage] # 暴击倍率
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"

  # 阶段 3：防御减伤
  - id: defense
    kind: CUSTOM
    source: TARGET
    flat_attributes: [physical_defense]          # 防御值扣除
    expression: "max(0, {input} - {flat})"
```

详见 [伤害引擎文档](./EmakiAttribute-Damage-Engine.md)。

---

## 相关文档

- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [资源管理](./EmakiAttribute-Resources.md)
- [API 参考](./EmakiAttribute-API.md)
- [条件系统](./EmakiAttribute-Conditions.md)
