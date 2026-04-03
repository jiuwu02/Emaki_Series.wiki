# EmakiAttribute API

本页只讨论当前代码层面的扩展面，不讨论功能介绍和配置结构。

## 插件入口

```java
EmakiAttributePlugin plugin = EmakiAttributePlugin.getInstance();
```

## 常用访问点

| Getter | 作用 |
| --- | --- |
| `attributeService()` | 当前最重要的运行时服务入口 |
| `configModel()` | 主配置模型 |
| `attributeRegistry()` | 属性注册表 |
| `damageTypeRegistry()` | 伤害类型注册表 |
| `defaultProfileRegistry()` | 默认组注册表 |
| `loreFormatRegistry()` | Lore 格式注册表 |
| `presetRegistry()` | 属性预设注册表 |

## 核心服务接口

当前最值得依赖的是 `AttributeServiceFacade` 暴露出来的能力。

### 常见能力

| 方法方向 | 说明 |
| --- | --- |
| 快照采集 | `collectItemSnapshot`、`collectCombatSnapshot` |
| 伤害计算 | `calculateDamage` |
| 伤害落地 | `applyDamage`、`applyProjectileDamage` |
| 资源读取 | `readResourceState` |
| 实体同步 | `resyncPlayer`、`resyncAllPlayers`、`scheduleEquipmentSync` |
| 贡献扩展 | `registerContributionProvider` |

## 属性贡献扩展

### 核心类型

- `AttributeContribution`
- `AttributeContributionProvider`

### 典型用途

- 从第三方装备系统注入属性
- 从怪物模板注入属性
- 从临时 Buff 系统注入属性

### 最小示例

```java
public final class ExampleContributionProvider implements AttributeContributionProvider {

    @Override
    public String id() {
        return "example_provider";
    }

    @Override
    public int priority() {
        return 300;
    }

    @Override
    public Collection<AttributeContribution> collect(LivingEntity entity) {
        return List.of(new AttributeContribution("physical_attack", 10.0, "example"));
    }
}
```

注册：

```java
plugin.attributeService().registerContributionProvider(new ExampleContributionProvider());
```

## 伤害事件

当前最关键的事件类型是 `EmakiAttributeDamageEvent`。

### 你可以从事件里拿到什么

| 数据 | 说明 |
| --- | --- |
| 攻击者、目标、投射物 | 当前结算对象 |
| `damageTypeId` | 伤害类型 |
| `baseDamage` | 基础伤害 |
| `finalDamage` | 最终伤害，可修改 |
| `critical` / `roll` | 暴击与随机信息 |
| `context` / `variables` | 上下文变量 |
| `damageResult` | 详细结算结果 |

### 常见用法

- 在结算完成后再做额外修正
- 拦截某类伤害
- 记录战斗日志

## 快照与资源模型

### 常见类型

- `AttributeSnapshot`
- `ResourceState`

它们适合用于：

- 调试输出
- 外部 HUD
- 二次开发中的中间态读取

## 使用建议

- 如果你是外部插件开发者，优先围绕 `AttributeServiceFacade` 和事件工作
- 不要直接依赖过深的内部服务拆分类
- 新扩展优先走贡献提供者而不是硬改快照结果
