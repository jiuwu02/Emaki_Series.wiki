# EmakiGem 命令与权限

本页说明 Gem 当前版本的命令、权限和运维入口。

## 主命令

- `/emakigem`

## 子命令一览

| 子命令 | 用法 | 权限 | 说明 |
| ---- | ---- | ---- | ---- |
| `(无)` | `/emakigem` | `emakigem.use` | 打开配置中的默认模式 GUI |
| `help` | `/emakigem help` | `emakigem.use` | 显示帮助信息 |
| `gui` | `/emakigem gui [inlay\|extract\|open\|upgrade]` | `emakigem.use` | 直接打开指定模式 GUI |
| `reload` | `/emakigem reload` | `emakigem.reload` 或 `emakigem.admin` | 重载配置和数据 |
| `give` | `/emakigem give <gem\|opener> <id> [player] [amount]` | `emakigem.admin` | 发放宝石或开孔器 |
| `inspect` | `/emakigem inspect [player]` | `emakigem.use` 或 `emakigem.admin` | 查看主手装备的宝石状态 |
| `open` | `/emakigem open [gui]` | `emakigem.use` 或 `emakigem.admin` | 打开独立开孔 GUI |
| `inlay` | `/emakigem inlay [gui]` | `emakigem.use` 或 `emakigem.admin` | 打开镶嵌 GUI |
| `extract` | `/emakigem extract [gui]` | `emakigem.use` 或 `emakigem.admin` | 打开取出 GUI |
| `upgrade` | `/emakigem upgrade [gui]` | `emakigem.use` 或 `emakigem.admin` | 打开升级 GUI |
| `clearstate` | `/emakigem clearstate` | `emakigem.admin` | 移除主手物品上的宝石层并重建 |

## 权限节点

| 权限 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `emakigem.use` | `true` | 基础使用权限 |
| `emakigem.reload` | `op` | 重载配置 |
| `emakigem.admin` | `op` | 管理员权限，包含发放和状态清理 |

> 当前源码没有单独的 `emakigem.give` 权限。`give` 子命令直接检查 `emakigem.admin`。

## 玩家 / 控制台限制

### 必须由玩家执行

- `(无)` 默认打开 GUI
- `gui`
- `open`
- `inlay`
- `extract`
- `upgrade`
- `clearstate`

这些命令都依赖 GUI 或主手物品，因此控制台不能直接执行。

### 控制台可执行

- `help`
- `reload`
- `give`
- `inspect <player>`

`inspect` 如果不给目标玩家，控制台无法回退到“自己”，因此使用时应显式填写玩家名。

## `reload` 的当前行为

当前 `/emakigem reload` 会：

1. 重新执行插件 bootstrap
2. 重载主配置、语言、宝石定义、装备定义和 GUI 模板
3. 重新加载 `socket_openers`
4. 刷新在线玩家的相关状态缓存
5. 输出当前加载的宝石、装备和 GUI 数量摘要

## `give` 命令

### 基础用法

```bash
/emakigem give gem ruby_attack Player1
/emakigem give gem sapphire_defense Player1 5
/emakigem give opener attack_drill Player1 1
```

当前推荐参数顺序是：

```text
/emakigem give <gem|opener> <id> [player] [amount]
```

为了兼容旧输入习惯，如果第 4 个参数是数字，系统会把它当成 `amount`，并把第 5 个参数当成 `player`。

### 发放结果

- 背包有空间时，物品直接进入背包
- 背包已满时，多余物品会掉落到玩家脚边

## `inspect` 会显示什么

`inspect` 会读取目标玩家主手物品并输出：

- `item_definition` - 命中的装备定义 ID
- `identified_source` - 识别到的物品源
- `opened_slots` - 当前已开启插槽索引
- `socket_assignments` - 当前插槽与宝石 token 的映射

它是排查“为什么不能镶嵌 / 开孔 / 取出”的首选入口。

## `clearstate`

`/emakigem clearstate` 为当前版本新增的重要运维入口。

行为如下：

- 仅玩家可执行
- 仅管理员可执行
- 读取主手物品上的 gem 层
- 若存在 gem 层，则清理该层并重建物品
- 完成后把重建后的物品写回主手

适合：

- 修复历史异常宝石层
- 测试结构化展示迁移后的回退
- 清理测试装备

## GUI 相关命令的当前语义

### `open`

- 打开独立开孔 GUI
- 当前推荐流程是 GUI 开孔，不再是副手右键旧交互
- 如果主手拿着可识别装备，GUI 会尝试预加载该装备

### `upgrade`

- 打开独立升级 GUI
- 当前用户流程要求把目标宝石手动放入升级界面的 `target_gem` 槽
- 不再文档化“手持宝石直接升级”或“从背包自动补材料”

### `inlay` / `extract`

- 打开主宝石 GUI 的镶嵌 / 取出模式
- 由 GUI 槽位中的装备和宝石决定本次操作对象

## OP 特权

```yaml
permission:
  op_bypass: false
```

- `false`：OP 也要正常支付成本、满足条件
- `true`：同时具备管理员权限的 OP 可绕过部分条件和消耗检查

生产环境通常建议保持 `false`。

## Tab 补全

- 第一参数：`help`、`gui`、`reload`、`give`、`inspect`、`open`、`inlay`、`extract`、`upgrade`、`clearstate`
- `gui` 第二参数：`inlay`、`extract`、`open`、`upgrade`
- `give` 第二参数：`gem`、`opener`
- `give` 第三参数：对应类型的已加载 ID
- `give` 第四参数：在线玩家名或常用数量
- `give` 第五参数：当第 4 参数是数量时补全玩家名；否则补全数量
