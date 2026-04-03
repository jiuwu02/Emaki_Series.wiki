# EmakiCoreLib Async and Monitoring

CoreLib 当前已经承担了整个套件的异步任务调度、异步 YAML 文件处理和性能采样。

## 为什么要集中在 CoreLib

如果每个业务插件都自己写一套异步调度和监控：

- 行为会不一致
- 超时和优先级难统一
- 问题定位会更碎

## 当前提供的能力

| 能力 | 作用 |
| --- | --- |
| 异步任务调度 | 承载耗时逻辑 |
| 异步文件服务 | 处理文件读写 |
| 异步 YAML | 处理 YAML 持久化 |
| 性能监控 | 记录操作耗时与成功率 |
| 通用缓存 | 给预览、快照等热点结果降压 |

## 当前已经接入这些能力的模块

### EmakiAttribute

- 异步重载
- 异步伤害解析

### EmakiForge

- 玩家历史异步保存
- 结果准备异步化
- 依赖装配预览缓存

## 使用原则

- 计算重但不直接触碰 Bukkit 主线程对象的逻辑，优先考虑异步
- 最终需要修改玩家、实体或物品状态时，回主线程收尾
- 监控指标应尽量围绕“一个业务动作”而不是零散工具函数

## 阅读建议

- 看 Attribute 的异步伤害链： [EmakiAttribute Damage Engine](EmakiAttribute-Damage-Engine)
- 看 Forge 的异步执行链： [EmakiForge Workflow](EmakiForge-Workflow)
