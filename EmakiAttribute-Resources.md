# Attribute 资源管理系统 (Resource Management) v3.2.0

资源管理系统是 EmakiAttribute v3.2.0 的**生命值/法力值管理组件**，负责根据装备属性动态计算玩家的最大生命和法力上限，并处理自然回复、装备变更同步等逻辑。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["资源定义"]
        RDEF["ResourceDefinition<br/>health / mana"]
        CONFIG["config.yml<br/>default_profile.resources"]
    end

    subgraph 服务层["ResourceManagementService"]
        SYNC["同步模块<br/>resyncPlayer / syncResource"]
        REGEN["回复模块<br/>regenerateOnlinePlayers"]
        COOLDOWN["攻击冷却<br/>startAttackCooldown"]
        BUKKIT["Bukkit 同步<br/>syncHealthToBukkit"]
    end

    subgraph 数据层["状态存储"]
        STATE["ResourceState<br/>当前资源状态"]
        REPO["StateRepository<br/>持久化读写"]
    end

    subgraph 属性来源["属性输入"]
        FLAT_ATTRS["FLAT 类型属性<br/>health: +200"]
        PCT_ATTRS["PERCENT 类型属性<br/>生命加成 +15%"]
        REGEN_ATTRS["REGEN 类型属性<br/>health_regen: +5/s"]
    end

    subgraph 输出["Bukkit 集成"]
        MAX_HP["generic.max_health<br/>原版最大生命"]
        SPEED["generic.movement_speed<br/>移动速度"]
        ATK_SPD["generic.attack_speed<br/>攻击速度"]
    end

    RDEF & CONFIG --> SYNC
    FLAT_ATTRS & PCT_ATTRS --> SYNC
    REGEN_ATTRS --> REGEN
    SYNC --> STATE
    STATE --> REPO
    SYNC --> BUKKIT
    BUKKIT --> MAX_HP & SPEED & ATK_SPD
```

### 核心特性

- **动态资源上限** - 根据装备上的 `health`/`mana` 属性实时计算最大 HP/MP
- **FLAT + PERCENT 叠加** - 固定值与百分比加成混合计算
- **Bukkit 原版同步** - 自动将 `max_health` 写入 Bukkit `Attribute.MAX_HEALTH`
- **自然回复** - 基于 `health_regen`/`mana_regen` 属性的定时回复
- **装备变更检测** - 换装后自动重新计算并同步
- **加入/重生安全** - 玩家上线或死亡复活时的特殊同步逻辑
- **攻击冷却** - 基于属性的攻击速度冷却管理

---

## 内置资源类型

EmakiAttribute 默认提供 **2 种资源**：

| 资源 ID | 显示名称 | 对应属性 | Bukkit 同步 |
|--------|---------|---------|-----------|
| `health` | 生命值 | `health` (RESOURCE), `max_health_vanilla` (VANILLA) | ✅ `MAX_HEALTH` |
| `mana` | 法力值 | `mana` (RESOURCE) | ❌ 无原版对应 |

---

## 资源定义模型 (ResourceDefinition)

当前资源定义模型仍然是 `ResourceDefinition`，但默认数据入口已经收敛到：

```yaml
config.yml -> default_profile.resources
```

而不是旧资料中常见的独立 `resources:` 根节点或 `profiles/global.yml`。

每个资源在运行时都会被解析成以下结构：

```java
public record ResourceDefinition(
    String id,              // 资源 ID（如 "health"、"mana"）
    String displayName,     // 显示名称
    double defaultMax,      // 默认最大值（基础值，无装备时）
    double minMax,          // 允许的最小最大值下限
    double maxMax,          // 允许的最大值上限
    boolean syncToBukkit,   // 是否同步到 Bukkit 原版 Attribute
    boolean fullOnInit,     // 初始化时是否满值
    double regenPerSecond   // 每秒自然回复量（基础值）
)
```

### 当前 bundled `config.yml` 的资源配置示例

```yaml
default_profile:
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
  attributes:
    health_regen: 0.1
    mana_regen: 0.1
```

当前需要特别注意：

1. `regen_per_second` 这个字段在 `ResourceDefinition` 模型里仍然存在。
2. 但当前 bundled `config.yml` 没有显式写它，因此默认基础回复值来自 `0.0`，再叠加 `default_profile.attributes` 与装备快照中的 `health_regen` / `mana_regen`。

---

## 资源状态模型 (ResourceState)

系统为每个玩家维护每个资源的当前状态：

```java
public record ResourceState(
    String resourceId,       // 资源 ID ("health" / "mana")
    double defaultMax,       // 基础最大值（来自 ResourceDefinition.defaultMax）
    double bonusMax,         // 装备提供的额外加成量
    double currentMax,       // 当前总最大值 = defaultMax + bonusMax
    double currentValue,     // 当前实际值
    String sourceSignature,  // 来源签名（用于变更检测）
    int schemaVersion        // 数据模式版本（当前为 1）
)
```

### 当前最大值计算规则

`ResourceManagementService.syncResource(...)` 当前会按快照 schema 走两条分支：

```text
若 snapshot.schemaVersion >= 2:
    currentMax = clamp((defaultMax * percentFactor) + flatBonus, minMax, maxMax)

否则:
    currentMax = clamp((defaultMax + flatBonus) * percentFactor, minMax, maxMax)
```

其中：

- `percentFactor = 1 + sum(PERCENT 类型的关联属性值) / 100`
- `flatBonus = sum(FLAT / RESOURCE / VANILLA 映射类的关联属性值)`
- `clamp(value, min, max)` 会把结果限制在资源允许范围内

**以 health 为例：**

假设玩家装备提供了以下属性：
- `health` (FLAT): 200.0 → flatBonus = 200
- 其他 PERCENT 类型的生命加成属性: 15% → percentFactor = 1.15

在当前 fused combat snapshot 语义下，则：
```
currentMax = clamp((20.0 * 1.15) + 200, 1.0, 1000.0)
           = clamp(23.0 + 200, 1.0, 1000.0)
           = clamp(223.0, 1.0, 1000.0)
           = 223.0
```

玩家当前最大生命值为 **223 HP**（约 11.15 心）。

---

## 关联属性映射

每种资源会关联一组属性定义，这些属性会影响该资源的计算：

### Health 关联的属性

| 属性 ID | 类型 | 角色 |
|--------|------|------|
| `health` | RESOURCE | 直接增加最大生命值（固定值） |
| `max_health_vanilla` | VANILLA | 映射到原版 generic.max_health |
| `health_regen` | REGEN | 每秒额外生命回复 |

### Mana 关联的属性

| 属性 ID | 类型 | 角色 |
|--------|------|------|
| `mana` | RESOURCE | 直接增加最大法力值（固定值） |
| `mana_regen` | REGEN | 每秒额外法力回复 |

---

## 同步触发时机

ResourceManagementService 会在以下时机自动触发资源同步：

```mermaid
sequenceDiagram
    participant Player as 玩家
    participant Service as ResourceMgmtService
    participant Bukkit as Bukkit API

    Note over Player: 玩家加入服务器
    Player->>Service: scheduleJoinHealthSync()
    Service->>Service: 延迟 N ticks 后执行
    Service->>Service: 收集装备属性快照
    Service->>Service: 计算各资源 currentMax
    Service->>Bukkit: setBaseValue(MAX_HEALTH, currentMax)
    Service->>Bukkit: setHealth(currentValue)

    Note over Player: 玩家更换装备
    Player->>Service: scheduleEquipmentSync()
    Service->>Service: 延迟后重新计算
    Service->>Bukkit: 更新 MAX_HEALTH

    Note over Player: 定时回复 tick
    Player->>Service: regenerateOnlinePlayers()
    Service->>Service: 遍历在线玩家
    Service->>Service: 计算回复量 = baseRegen + attrRegen
    Service->>Service: currentValue += 回复量 * intervalSeconds
    Service->>Service: clamp 到 [0, currentMax]

    Note over Player: 玩家死亡复活
    Player->>Service: scheduleRespawnHealthSync()
    Service->>Service: 强制满血初始化
    Service->>Bukkit: setHealth(currentMax)
```

| 触发场景 | 方法 | 说明 |
|---------|------|------|
| 玩家加入服务器 | `scheduleJoinHealthSync()` | 延迟后同步，避免与其他插件冲突 |
| 玩家死亡复活 | `scheduleRespawnHealthSync()` | 强制满血初始化 |
| 装备变更 | `scheduleEquipmentSync()` | 换装后重新计算所有资源 |
| 实体属性变更 | `scheduleLivingEntitySync()` | 任何 LivingEntity 的属性变化 |
| 手动全服同步 | `resyncAllPlayers()` | 遍历所有在线玩家执行同步 |
| 单人同步 | `resyncPlayer(player)` | 同步指定玩家 |

---

## 自然回复系统

系统按配置的时间间隔对所有在线玩家执行自然回复：

```java
// regenerateOnlinePlayers() 核心逻辑
int intervalTicks = config.regenIntervalTicks();  // 从 config 读取
double intervalSeconds = intervalTicks / 20D;       // ticks 转秒

for (Player player : onlinePlayers) {
    AttributeSnapshot snapshot = collectCombatSnapshot(player);
    
    for (ResourceDefinition resDef : resourceDefinitions()) {
        // 基础回复量
        double regenPerSecond = resDef.regenPerSecond();
        
        // 加上装备提供的回复属性（REGEN 类型）
        for (AttributeDefinition attrDef : resourceRegenDefinitions(resDef.id())) {
            Double value = snapshot.values().get(attrDef.id());
            if (value != null) regenPerSecond += value;
        }
        
        if (regenPerSecond == 0) continue;  // 无回复则跳过
        
        // 计算新值
        double nextValue = existing.currentValue() + (regenPerSecond * intervalSeconds);
        
        // 同步更新
        syncResource(player, resDef, snapshot, REGEN, nextValue);
    }
}
```

---

## 攻击冷却管理

ResourceManagementService 还负责基于属性管理攻击冷却：

```java
// startAttackCooldown() 核心逻辑
int cooldownTicks = vanillaSynchronizer.resolveAttackCooldownTicks(
    snapshot,           // 玩家属性快照
    genericAttackSpeedDefinitions()  // 攻击速度相关属性列表
);

if (cooldownTicks <= 0) {
    clearAttackCooldown(player);  // 无冷却
    return 0;
}

// 设置 Bukkit 冷却
long until = System.currentTimeMillis() + (cooldownTicks * 50L);
writeAttackCooldownUntil(player, until);

// 同时设置物品冷却（防止连点）
ItemStack held = itemStack == null ? player.getInventory().getItemInMainHand() : itemStack;
if (held != null && !held.getType().isAir()) {
    player.setCooldown(held.getType(), cooldownTicks);
}

return cooldownTicks;
```

涉及的相关属性：

| 属性 ID | 类型 | 角色 |
|--------|------|------|
| `attack_speed` | VANILLA | 影响 Bukkit `generic.attack_speed` |
| `attack_speed_vanilla` | VANILLA | 直接修改原版攻击速度值 |
| `movement_speed` | VANILLA | 影响 Bukkit `generic.movement_speed` |

---

## Vanilla 属性映射

除了 health 之外，系统还会将以下 VANILLA 类型属性同步到 Bukkit 原版 Attribute：

| Emaki 属性 ID | Bukkit Attribute | 说明 |
|--------------|-----------------|------|
| `max_health_vanilla` | `generic.max_health` | 最大生命值 |
| `movement_speed` | `generic.movement_speed` | 移动速度 |
| `attack_speed` | `generic.attack_speed` | 攻击速度 |
| `speed` | （通用） | 移动速度加成（非直接映射） |

---

## 相关文档

- [属性系统](./EmakiAttribute-Attribute-System.md)
- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [API 参考](./EmakiAttribute-API.md)
