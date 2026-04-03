# EmakiAttribute Commands and Permissions

本页只讨论命令、权限和运维用法。

## 主命令

- `/emakiattribute`
- 别名：`/eattr`、`/ea`、`/attr`

## 子命令一览

| 子命令 | 用法 | 权限 | 说明 |
| --- | --- | --- | --- |
| `help` | `/emakiattribute help` | `emakiattribute.use` | 查看帮助 |
| `reload` | `/emakiattribute reload` | `emakiattribute.reload` 或 `emakiattribute.admin` | 异步重载 |
| `resync` | `/emakiattribute resync [player\|all]` | `emakiattribute.resync` 或 `emakiattribute.admin` | 重同步玩家属性 |
| `dump` | `/emakiattribute dump [player]` | `emakiattribute.debug` 或 `emakiattribute.admin` | 查看快照和资源状态 |
| `debug` | `/emakiattribute debug [player] [on\|off\|toggle]` | `emakiattribute.debug` 或 `emakiattribute.admin` | 开关战斗调试 |

## 权限节点

| 权限 | 默认值 | 说明 |
| --- | --- | --- |
| `emakiattribute.use` | `true` | 基础使用 |
| `emakiattribute.reload` | `op` | 重载配置 |
| `emakiattribute.resync` | `op` | 重同步属性 |
| `emakiattribute.debug` | `op` | 调试和导出 |
| `emakiattribute.admin` | `op` | 管理员权限 |

## `reload` 的当前行为

当前版本的 `/emakiattribute reload` 不是同步瞬时命令，而是异步流程。它会分阶段完成：

1. 读取语言与主配置
2. 加载 Lore 格式
3. 加载属性定义
4. 加载默认组
5. 加载预设和权重
6. 加载伤害类型
7. 刷新缓存和在线实体同步

因此命令返回并不等于所有阶段已经完全结束。

## `resync` 适合什么时候用

- 玩家换装后数值异常
- 调试 MMOItems 或 MythicMobs 桥接
- Placeholder 显示值不更新
- 修改配置后需要让在线玩家重新同步

## `dump` 能看到什么

- 当前快照签名
- 当前非零属性值
- 资源状态，包括默认上限、加成上限、当前上限、当前值

## `debug` 适合什么时候开

- 排查某个伤害类型没有生效
- 排查暴击、减伤或吸血结果不对
- 排查投射物快照是否写入

调试日志量会比较大，用完建议及时关闭。

## Tab 补全

- 第一参数补全：`help`、`reload`、`resync`、`dump`、`debug`
- `resync` 第二参数补全：在线玩家和 `all`
- `dump` 第二参数补全：在线玩家
- `debug` 第二参数补全：在线玩家或 `toggle/on/off`
