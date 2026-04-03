# EmakiAttribute FAQ

## 为什么 `/emakiattribute reload` 看起来没有立刻完成

因为当前版本已经改成异步重载。命令返回后，后台可能还在继续加载注册表和同步实体。

## 为什么 `%emakiattribute_*%` 返回 `0`

常见原因：

- PlaceholderAPI 没装
- 属性 ID 写错
- 玩家快照还没刷新
- 该属性当前确实是零值

## 为什么某个伤害类型没有生效

优先检查：

1. 伤害类型文件是否已加载
2. 事件是否在该类型允许的范围内
3. `default_damage_type` 是否正确
4. 调试日志里各阶段是否执行

## 为什么环境伤害没有进入 Emaki 体系

重点检查 `allowed_damage_causes` 是否包含对应原因，以及 `hard_lock_damage` 的行为是否符合你的预期。

## 为什么 MMOItems 装备没有加上属性

先确认：

- 服务器已启用 MMOItems
- 对应属性定义里已经填写 `mmoitems_stat`
- 该装备对应槽位确实被当前快照采集
