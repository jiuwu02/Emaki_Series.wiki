# EmakiAttribute API 文档

> **面向读者：** 插件开发者、需要集成属性系统的人员
>
> 如果你只是想配置属性或调整数值，请查看[使用文档](./EmakiAttribute.md)。本页包含代码接口和技术实现细节。

## 插件入口

```java
EmakiAttributePlugin plugin = EmakiAttributePlugin.getInstance();
```

## 核心服务访问

| Getter                     | 返回类型                | 用途                               |
| -------------------------- | ----------------------- | ---------------------------------- |
| `attributeService()`       | AttributeService        | **最重要的服务入口**               |
| `configModel()`            | AttributeConfig         | 主配置模型                         |
| `attributeRegistry()`      | AttributeRegistry       | 属性注册表（所有已加载的属性定义） |
| `damageTypeRegistry()`     | DamageTypeRegistry      | 伤害类型注册表                     |
| `defaultProfileRegistry()` | DefaultProfileRegistry  | 默认属性组注册表                   |
| `loreFormatRegistry()`     | LoreFormatRegistry      | Lore 格式模板注册表                |
| `presetRegistry()`         | AttributePresetRegistry | 属性预设注册表                     |
| `messageService()`         | MessageService          | 消息服务（多语言支持）             |

## AttributeService - 主要服务接口

这是最常用的服务，提供属性系统的核心功能。

### 快照采集

从实体或物品收集当前生效的属性值：

```java
// 采集物品的属性快照
AttributeSnapshot itemSnapshot = plugin.attributeService().collectItemSnapshot(itemStack);

// 采集战斗快照（包含装备、默认组等所有来源）
AttributeSnapshot combatSnapshot = plugin.attributeService().collectCombatSnapshot(livingEntity);
```

### 伤害计算

```java
// 计算伤害
DamageResult result = plugin.attributeService().calculateDamage(damageRequest);

// 应用伤害到目标
plugin.attributeService().applyDamage(attacker, target, damageType, baseDamage);

// 应用投射物伤害
plugin.attributeService().applyProjectileDamage(projectile, target, damageType, baseDamage);
```

### 资源管理

```java
// 读取资源状态（如生命值、法力值）
ResourceState healthState = plugin.attributeService().readResourceState(player, "health");
double current = healthState.currentValue();
double max = healthState.currentMax();

// 同步玩家属性
plugin.attributeService().resyncPlayer(player);           // 单个玩家
plugin.attributeService().resyncAllPlayers();             // 所有在线玩家
```

### 贡献扩展

注册自定义的属性贡献提供者（用于从外部数据源注入属性）：

```java
plugin.attributeService().registerContributionProvider(new MyContributionProvider());
```

## 属性贡献系统

### 核心类型

- `AttributeContribution` - 单条属性贡献（属性ID + 数值 + 来源标识）
- `AttributeContributionProvider` - 贡献提供者接口

### 实现示例

```java
public final class ExampleProvider implements AttributeContributionProvider {

    @Override
    public String id() {
        return "my_plugin_provider";
    }

    @Override
    public int priority() {
        return 300;  // 优先级（数字越大越后执行）
    }

    @Override
    public Collection<AttributeContribution> collect(LivingEntity entity) {
        // 从你的数据源读取属性并返回
        return List.of(
            new AttributeContribution("physical_attack", 10.0, "my_plugin"),
            new AttributeContribution("physical_defense", 5.0, "my_plugin")
        );
    }
}
```

**典型用途：**
- 从第三方装备系统注入属性
- 从怪物模板注入属性
- 从临时 Buff 系统注入属性

## 事件系统

### EmakiAttributeDamageEvent

当伤害计算完成时触发此事件，可以修改最终伤害或添加额外逻辑。

**可获取的数据：**

| 数据       | 类型         | 说明                         |
| ---------- | ------------ | ---------------------------- |
| 攻击者     | LivingEntity | 发起攻击的实体               |
| 目标       | LivingEntity | 承受伤害的实体               |
| 投射物     | Projectile   | 投射物实例（如果是远程攻击） |
| 伤害类型ID | String       | 如 "physical"、"spell"       |
| 基础伤害   | double       | 原始伤害值                   |
| 最终伤害   | double       | **可修改**                   |
| 是否暴击   | boolean      | 是否触发了暴击               |
| 随机值     | double       | 用于判定的随机数             |
| 伤害结果   | DamageResult | 详细结算信息                 |

**典型用法：**

```java
@EventHandler
public void onAttributeDamage(EmakiAttributeDamageEvent event) {
    // 在结算完成后做额外修正
    if (event.getFinalDamage() > 100) {
        event.setFinalDamage(100);  // 伤害上限
    }

    // 记录战斗日志
    logDamage(event);

    // 拦截特定类型的伤害
    if (event.getDamageTypeId().equals("custom_type")) {
        event.setCancelled(true);
    }
}
```

## 数据模型

### AttributeSnapshot

表示某一时刻某个实体的完整属性状态：

```java
Map<String, Double> values = snapshot.values();           // 所有属性值
String signature = snapshot.sourceSignature();             // 数据来源签名
```

典型用途：
- 调试输出
- 外部 HUD 显示
- 二次开发中的中间态读取

### ResourceState

表示资源（如生命值、法力值）的当前状态：

```java
double defaultMax = state.defaultMax();     // 默认最大值
double bonusMax = state.bonusMax();         // 加成后的最大值
double currentMax = state.currentMax();     // 当前实际最大值
double current = state.currentValue();      // 当前值
```

## 开发建议

1. **优先使用 AttributeServiceFacade** - 这是稳定的高级接口，内部实现可能会变化
2. **使用贡献提供者而非直接修改快照** - 这样更安全且兼容性更好
3. **监听事件而非 hook 内部方法** - 事件是稳定的公共 API，内部方法可能随时变动
4. **测试跨版本兼容性** - 升级 Attribute 后测试你的集成代码是否正常
