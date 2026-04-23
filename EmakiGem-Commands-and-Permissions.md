# EmakiGem 命令与权限

本页说明 Gem 当前版本已经实现的命令、权限和运维入口。

## 主命令

- `/emakigem`
- 别名：`/egem`、`/eg`

## 根命令当前行为

- 直接输入 `/emakigem`
- 或输入 `/emakigem help`

两者当前都会显示帮助，不会直接打开任何 GUI。

## 子命令一览

| 子命令 | 用法 | 权限 | 说明 |
| ---- | ---- | ---- | ---- |
| `help` | `/emakigem help` | `emakigem.use` | 显示帮助信息 |
| `gui` | `/emakigem gui [inlay\|extract\|open\|upgrade]` | `emakigem.use` 或 `emakigem.admin` | 打开对应模式 GUI |
| `reload` | `/emakigem reload` | `emakigem.reload` 或 `emakigem.admin` | 重载配置与资源 |
| `inspect` | `/emakigem inspect [player]` | `emakigem.use` 或 `emakigem.admin` | 查看主手装备的宝石状态 |
| `clearstate` | `/emakigem clearstate` | `emakigem.admin` | 移除主手物品上的宝石层并重建 |

## 旧别名入口

当前命令路由仍接受以下旧入口：

- `/emakigem open`
- `/emakigem inlay`
- `/emakigem extract`
- `/emakigem upgrade`

但它们不会直接打开 GUI，而是统一提示玩家改用：

```text
/emakigem gui [inlay|extract|open|upgrade]
```

因此这四个旧入口只应视为迁移提示，不应继续作为正式玩家路径写进 Wiki 主流程。

## 权限节点

| 权限 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `emakigem.use` | `true` | 基础使用权限 |
| `emakigem.reload` | `op` | 重载配置 |
| `emakigem.admin` | `op` | 管理员权限，包含状态清理 |

## 玩家 / 控制台限制

### 必须由玩家执行

- `gui`
- `clearstate`

这些命令依赖 GUI 或执行者主手物品，因此控制台不能直接执行。

### 玩家 / 控制台都可执行

- `help`
- `reload`
- `inspect [player]`

`inspect` 如果不给目标玩家，控制台无法回退到“自己”，因此控制台使用时应显式填写玩家名。

旧别名入口 `open / inlay / extract / upgrade` 目前只返回迁移提示，不建议继续使用。

## `reload` 的当前行为

当前 `/emakigem reload` 会：

1. 重新执行插件 bootstrap。
2. 重载主配置、语言、宝石定义、装备定义和 GUI 模板。
3. 输出当前加载的宝石、装备和 GUI 数量摘要。

## `inspect` 会显示什么

`inspect` 会读取目标玩家主手物品并输出：

- `item_definition` - 命中的装备定义 ID
- `identified_source` - 识别到的物品源
- `opened_slots` - 当前已开启插槽索引
- `socket_assignments` - 当前插槽与宝石 token 的映射

它是排查“为什么不能镶嵌 / 开孔 / 取出”的首选入口。

## `clearstate`

`/emakigem clearstate` 的行为如下：

- 仅玩家可执行
- 仅管理员可执行
- 读取主手物品上的 gem 层
- 若存在 gem 层，则清理该层并重建物品
- 完成后把重建后的物品写回主手

适合：

- 修复历史异常宝石层
- 测试结构化展示迁移后的回退
- 清理测试装备

## GUI 命令的当前语义

### `/emakigem gui inlay`

- 打开主宝石 GUI 的镶嵌模式
- 由 GUI 槽位中的装备和宝石决定本次操作对象

### `/emakigem gui extract`

- 打开主宝石 GUI 的取出模式
- 由 GUI 槽位中的装备和宝石决定本次操作对象

### `/emakigem gui open`

- 打开独立开孔 GUI
- 当前推荐流程是 GUI 开孔，不再把旧交互写成主路径
- 如果主手拿着可识别装备，GUI 会尝试预加载该装备

### `/emakigem gui upgrade`

- 打开独立升级 GUI
- 当前用户流程要求把目标宝石手动放入升级界面的 `target_gem` 槽
- 不再文档化“手持宝石直接升级”或“从背包自动补材料”

## OP 特权

```yaml
permission:
  op_bypass: false
```

- `false`：OP 也要正常支付成本、满足条件
- `true`：同时具备管理员权限的 OP 可绕过部分条件和消耗检查

生产环境通常建议保持 `false`。

## Tab 补全

- 第一参数：`help`、`gui`、`reload`、`inspect`、`clearstate`
- `gui` 第二参数：`inlay`、`extract`、`open`、`upgrade`
