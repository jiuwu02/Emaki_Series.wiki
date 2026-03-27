# Emaki Attribute - 常见问题

## 概述

本文档汇总了 Emaki Attribute 插件的常见问题及其解决方案，帮助服主快速定位和解决问题。

***

## 安装与启动

### Q: 插件无法启动，提示找不到 Emaki CoreLib？

**原因**：未安装或未正确加载 Emaki CoreLib。

**解决方案**：

1. 确认 `Emaki_CoreLib-1.3.0.jar` 已放入 `plugins/` 目录
2. 检查启动日志，确认 CoreLib 先于 Attribute 加载
3. 在 `plugin.yml` 中确认依赖声明正确

```
[Emaki_Attribute] Emaki_CoreLib must be enabled before Emaki_Attribute.
```

---

### Q: 插件启动后没有生成配置文件？

**原因**：可能是权限问题或磁盘空间不足。

**解决方案**：

1. 检查服务器控制台是否有写入错误
2. 确认服务器对 `plugins/` 目录有写入权限
3. 手动创建 `plugins/Emaki_Attribute/` 目录后重启

---

### Q: 启动时报错 "UnsupportedClassVersionError"？

**原因**：Java 版本不兼容。

**解决方案**：

1. 确认服务器使用 Java 21 或更高版本
2. 检查启动脚本中的 Java 路径

```
java -version
# 应显示 21 或更高版本
```

***

## 属性系统

### Q: 物品词条无法解析？

**症状**：物品 Lore 中有属性词条，但 `/emakiattribute preview` 显示空快照。

**排查步骤**：

1. **检查正则匹配**

```yaml
# 属性定义中的 lore_patterns
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'
```

确保 Lore 格式与正则匹配：
- ✅ `物理伤害 +50`
- ✅ `物理伤害+50`
- ❌ `物理伤害: +50`（冒号不匹配）

2. **检查颜色代码**

Lore 中的颜色代码会被自动移除，但自定义格式可能影响解析。

3. **使用预览命令调试**

```
/emakiattribute preview hand
```

查看标准化后的 Lore 和解析结果。

---

### Q: 属性值显示不正确？

**症状**：玩家属性值与预期不符。

**排查步骤**：

1. **导出玩家快照**

```
/emakiattribute dump <player>
```

2. **检查属性来源**

快照签名显示了各来源的贡献：
```
签名: defaults:xxx;main_hand:yyy;helmet:zzz
```

3. **验证装备属性**

```
/emakiattribute preview helmet
```

---

### Q: 自定义属性不生效？

**症状**：添加了新的属性配置文件，但游戏中不识别。

**解决方案**：

1. **重载配置**

```
/emakiattribute reload
```

2. **检查配置语法**

```
/emakiattribute lint
```

3. **确认文件位置**

自定义属性应放在：
- `plugins/Emaki_Attribute/attributes/` （推荐）
- 或 `plugins/Emaki_Attribute/defaults/attributes/`

---

### Q: 属性贡献提供者注册后不生效？

**原因**：可能注册时机不对或优先级问题。

**解决方案**：

1. **在插件启用后注册**

```java
@Override
public void onEnable() {
    // 等待 Emaki_Attribute 加载完成
    getServer().getScheduler().runTaskLater(this, () -> {
        EmakiAttributePlugin plugin = (EmakiAttributePlugin) 
            getServer().getPluginManager().getPlugin("Emaki_Attribute");
        if (plugin != null) {
            plugin.attributeService().registerContributionProvider(new MyProvider());
        }
    }, 20L);
}
```

2. **触发重新同步**

```java
plugin.attributeService().resyncAllPlayers();
```

***

## 伤害系统

### Q: 伤害计算不生效，玩家不掉血？

**症状**：攻击后玩家不掉血或伤害异常。

**排查步骤**：

1. **检查硬锁定配置**

```yaml
# config.yml
hard_lock_damage: true
```

2. **检查伤害类型配置**

```
/emakiattribute lint
```

3. **启用调试模式**

```yaml
debug: true
```

查看伤害计算日志。

---

### Q: 暴击不触发？

**症状**：设置了暴击率但从不暴击。

**排查步骤**：

1. **检查暴击率属性值**

```
/emakiattribute dump <player>
```

确认 `physical_crit_rate` 有正值。

2. **检查伤害类型配置**

确保伤害类型有暴击阶段：

```yaml
stages:
  - id: crit
    kind: CUSTOM
    chance_attributes: [physical_crit_rate]
    multiplier_attributes: [physical_crit_damage]
```

3. **检查几率限制**

```yaml
min_chance: 0
max_chance: 100
```

---

### Q: 防御属性不减少伤害？

**症状**：设置了防御值但伤害没有减少。

**排查步骤**：

1. **确认防御阶段配置**

```yaml
- id: defense
  kind: FLAT_PERCENT
  source: TARGET        # 从目标获取属性
  mode: SUBTRACT        # 减法模式
  flat_attributes: [physical_defense]
```

2. **检查目标属性**

```
/emakiattribute dump <target_player>
```

确认目标有 `physical_defense` 值。

---

### Q: 投射物伤害不计算？

**症状**：弓箭伤害不经过属性计算。

**解决方案**：

1. **检查投射物伤害类型**

确保 `projectile` 伤害类型配置正确：

```yaml
id: projectile
allowed_events:
  - PROJECTILE_HIT
```

2. **检查投射物快照**

确保发射时有快照保存。

***

## 资源系统

### Q: 生命值上限不正确？

**症状**：玩家生命值上限与预期不符。

**排查步骤**：

1. **检查资源定义**

```yaml
health:
  default_max: 20.0
  min_max: 1.0
  max_max: 2048.0
```

2. **检查生命值属性**

```
/emakiattribute dump <player>
```

查看 `health` 属性值和资源状态。

3. **检查同步设置**

```yaml
sync_to_bukkit: true
```

---

### Q: 生命值不自动回复？

**症状**：设置了生命回复属性但不生效。

**排查步骤**：

1. **检查回复间隔**

```yaml
# config.yml
regen_interval_ticks: 20  # 1秒
```

2. **检查回复属性**

```
/emakiattribute dump <player>
```

确认 `health_regen` 有正值。

3. **检查资源定义**

```yaml
health:
  regen_per_second: 0.0  # 基础回复
```

---

### Q: 玩家加入时生命值不满？

**症状**：新玩家或重新加入时生命值不是满的。

**解决方案**：

```yaml
health:
  full_on_init: true  # 初始化时填满
```

如果设为 `false`，玩家会以 `default_max` 作为初始值。

---

### Q: 生命值超过 2048 后被限制？

**原因**：`max_max` 配置限制。

**解决方案**：

```yaml
health:
  max_max: 10000.0  # 调整上限
```

***

## 性能问题

### Q: 服务器 TPS 下降？

**可能原因**：

1. 属性同步过于频繁
2. 大量玩家同时装备变更
3. 复杂的伤害计算表达式

**优化建议**：

1. **调整同步延迟**

```yaml
sync_delay_ticks: 5  # 增加延迟
```

2. **减少回复检测频率**

```yaml
regen_interval_ticks: 40  # 2秒检测一次
```

3. **简化伤害表达式**

避免复杂的嵌套表达式。

---

### Q: 内存占用过高？

**可能原因**：快照缓存过多。

**优化建议**：

1. 定期清理离线玩家数据
2. 减少属性定义数量
3. 简化词条格式

***

## 兼容性问题

### Q: 与其他伤害插件冲突？

**症状**：伤害计算重复或异常。

**解决方案**：

1. **调整事件优先级**

确保 Emaki_Attribute 的事件监听器优先级正确。

2. **使用硬锁定**

```yaml
hard_lock_damage: true
```

取消原版伤害事件，完全由插件接管。

3. **配置允许的伤害来源**

```yaml
allowed_damage_causes:
  - ENTITY_ATTACK
  - PROJECTILE
```

---

### Q: 与 MythicMobs 技能伤害不兼容？

**解决方案**：

1. **确保 MythicMobs 先加载**

2. **使用自定义伤害类型**

在 MythicMobs 技能中指定伤害类型：

```yaml
Skills:
  - damage{amount=100;damageType=skill} @target
```

3. **创建对应的伤害类型配置**

```yaml
# damage_types/skill.yml
id: skill
stages:
  - id: base
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [skill_damage_bonus]
```

---

### Q: 与 PlaceholderAPI 占位符冲突？

**解决方案**：

确保占位符格式正确，避免与内部占位符冲突。

***

## 调试技巧

### 使用 lint 命令

```
/emakiattribute lint
```

检查所有配置文件的语法错误。

### 使用 dump 命令

```
/emakiattribute dump <player>
```

导出完整的玩家属性状态。

### 使用 preview 命令

```
/emakiattribute preview hand
```

测试物品词条解析。

### 启用调试模式

```yaml
debug: true
```

查看详细的计算日志。

***

## 获取帮助

如果以上方案无法解决问题：

1. 收集完整的错误日志
2. 收集相关配置文件
3. 描述复现步骤
4. 通过项目 Issue 提交问题

---

## 相关文档

- [项目概述](Emaki_Attribute-项目概述) - 插件功能介绍
- [安装指南](Emaki_Attribute-安装指南) - 安装与配置
- [属性系统](Emaki_Attribute-属性系统) - 属性定义与解析
- [伤害系统](Emaki_Attribute-伤害系统) - 伤害计算流程
- [MythicMobs 集成](Emaki_Attribute-MythicMobs集成) - MythicMobs 技能与条件
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口
