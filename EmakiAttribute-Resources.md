# EmakiAttribute Resources

本页只讲资源系统，包括生命、法力、默认上限、回复、同步和 Placeholder 显示。

## 什么是资源系统

资源系统不是单纯把属性名换成“蓝条”，而是独立维护：

- 默认上限
- 属性加成后的当前上限
- 当前值
- 初始化和回复行为
- 是否同步到 Bukkit 原生生命值

## 当前默认资源

默认 `profiles/global.yml` 中定义了两种资源：

| 资源 | 说明 |
| --- | --- |
| `health` | 生命值 |
| `mana` | 法力值 |

## 资源定义通常包含什么

| 字段 | 说明 |
| --- | --- |
| `display_name` | 资源显示名 |
| `default_max` | 默认上限 |
| `min_max` / `max_max` | 上限范围 |
| `sync_to_bukkit` | 是否同步到原版系统 |
| `full_on_init` | 初始时是否回满 |

## 主配置里的资源相关字段

| 字段 | 说明 |
| --- | --- |
| `regen_interval_ticks` | 在线玩家自动回复周期 |
| `sync_delay_ticks` | 同步任务的延迟 |

## 当前默认行为

- `health` 会同步到 Bukkit 原生生命系统
- `mana` 不同步到原生生命系统
- 在线玩家按固定周期回复资源
- 玩家加入、重生、换装后都可能触发同步

## 常见 Placeholder 写法

| 示例 | 含义 |
| --- | --- |
| `%emakiattribute_resource_health_current%` | 当前生命值 |
| `%emakiattribute_resource_health_max%` | 当前生命上限 |
| `%emakiattribute_resource_health_percent%` | 当前生命百分比 |
| `%emakiattribute_resource_mana_current%` | 当前法力值 |

## 资源系统和伤害系统的关系

- 伤害系统决定是否扣生命
- 资源系统决定生命上限和生命同步
- 吸血、回复等效果最终也会落到资源状态上

## 适合什么时候重点看这页

- 你在做血蓝条 HUD
- 你在调生命上限和法力成长
- 你在查重生或换装后资源不同步的问题
