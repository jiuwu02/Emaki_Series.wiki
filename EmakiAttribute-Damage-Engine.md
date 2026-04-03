# EmakiAttribute Damage Engine

本页讲伤害类型、阶段、环境伤害映射、投射物快照和当前异步行为。

## 伤害结算主流程

1. 确定伤害类型
2. 收集攻击方和目标快照
3. 构建伤害上下文
4. 按伤害类型定义的阶段逐步计算
5. 生成结算结果
6. 回主线程触发最终事件和掉血

## 当前默认伤害类型

| 类型 | 说明 |
| --- | --- |
| `physical` | 物理伤害 |
| `projectile` | 投射物伤害 |
| `spell` | 法术伤害 |
| `skill` | 技能伤害 |

## `damage_types/*.yml` 负责什么

每个伤害类型文件通常描述：

| 字段 | 说明 |
| --- | --- |
| `id` / `display_name` | 伤害类型标识 |
| `aliases` | 别名 |
| `allowed_events` | 允许接管的事件 |
| `hard_lock` | 是否强锁定 |
| `stages` | 分阶段计算定义 |
| `recovery` | 吸血或恢复规则 |
| `attacker_message` / `target_message` | 双方战斗提示 |

## 当前物理伤害阶段

默认 `physical` 类型会经历：

1. 攻击阶段
2. 暴击阶段
3. 防御阶段

这意味着物理攻击、物理伤害加成、物理暴击、物理防御会按顺序参与结算。

## 主配置里的伤害相关字段

`config.yml` 当前与伤害直接相关的字段包括：

| 字段 | 说明 |
| --- | --- |
| `hard_lock_damage` | 是否强行接管对应伤害 |
| `default_damage_type` | 默认伤害类型 |
| `sync_delay_ticks` | 实体状态同步延迟 |
| `synthetic_hit_feedback.*` | 伪造命中时的击退与音效 |
| `allowed_damage_causes` | 环境伤害映射规则 |

## `allowed_damage_causes` 的作用

它把 Bukkit 的环境伤害原因接进 Emaki 体系。当前默认会把以下伤害统一映射到 `physical`：

- 摔落
- 火焰和燃烧
- 溺水
- 虚空
- 饥饿
- 冻结
- 挤压
- 世界边界

## 投射物伤害

投射物不是命中时才临时算一次攻击，而是会先写入快照，再在命中时读取：

- 记录射手快照
- 记录伤害类型
- 记录签名和有效时间

这让远程伤害能继承发射瞬间的属性状态。

## 当前异步行为

- 伤害计算本身可以异步执行
- 最终事件和实际掉血会回主线程
- 这样既降低主线程压力，也兼容监听器

## 调试入口

- `/emakiattribute dump`
- `/emakiattribute debug`

## 阅读建议

- 属性来源： [EmakiAttribute Attribute System](EmakiAttribute-Attribute-System)
- 资源影响： [EmakiAttribute Resources](EmakiAttribute-Resources)
- Java 事件与调用： [EmakiAttribute API](EmakiAttribute-API)
