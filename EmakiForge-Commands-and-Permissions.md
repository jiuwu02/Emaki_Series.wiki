# EmakiForge Commands and Permissions

本页只讨论 Forge 的命令、权限和运维入口。

## 主命令

- `/emakiforge`
- 别名：`/eforge`、`/ef`

## 子命令一览

| 子命令                | 用法                                   | 权限                                             | 说明               |
| --------------------- | -------------------------------------- | ------------------------------------------------ | ------------------ |
| `help`                | `/emakiforge help`                     | `emakiforge.use`                                 | 查看帮助           |
| `forge`               | `/emakiforge forge`                    | `emakiforge.use`                                 | 打开主锻造台       |
| `book`                | `/emakiforge book`                     | `emakiforge.book` 或 `emakiforge.admin`          | 打开配方图鉴       |
| `reload`              | `/emakiforge reload`                   | `emakiforge.reload` 或 `emakiforge.admin`        | 重载配置和索引     |
| `list recipe`         | `/emakiforge list recipe`              | `emakiforge.admin`                               | 列出配方           |
| `editor`              | `/emakiforge editor`                   | `emakiforge.editor` 或 `emakiforge.admin`        | 打开配方编辑器索引 |
| `edit recipe <id>`    | `/emakiforge edit recipe my_sword`     | `emakiforge.editor` 或 `emakiforge.admin`        | 编辑指定配方       |
| `create recipe <id>`  | `/emakiforge create recipe new_sword`  | `emakiforge.editor` 或 `emakiforge.admin`        | 创建新配方         |
| `delete recipe <id>`  | `/emakiforge delete recipe old_sword`  | `emakiforge.editor.delete` 或 `emakiforge.admin` | 删除指定配方       |
| `input <内容\|cancel>` | `/emakiforge input <内容\|cancel>`     | `emakiforge.editor` 或 `emakiforge.admin`        | 向编辑器提交待输入文本或取消输入 |

## 权限节点

| 权限                       | 默认值 | 说明           |
| -------------------------- | ------ | -------------- |
| `emakiforge.use`           | `true` | 主命令注册权限（定义在 `plugin.yml`） |
| `emakiforge.book`          | `true` | 图鉴访问       |
| `emakiforge.reload`        | `op`   | 重载           |
| `emakiforge.editor`        | `op`   | 配方编辑器访问 |
| `emakiforge.editor.delete` | `op`   | 删除配方       |
| `emakiforge.admin`         | `op`   | 管理员权限     |

> `forge` 子命令本身没有额外的处理器权限分支，但整个 `/emakiforge` 主命令在 `plugin.yml` 中声明了 `emakiforge.use`。

## 配方权限

配方本身还可以单独声明 `permission`。一旦声明：

- 普通玩家必须拥有该权限
- 当 `permission.op_bypass` 为 `true` 时，OP 可绕过

## `reload` 的当前行为

当前 `/emakiforge reload` 会：

1. 关闭相关打开中的 GUI
2. 重新加载主配置与语言
3. 重新加载蓝图、材料、配方、GUI 模板
4. 重新载入玩家数据
5. 刷新物品源和内部索引
6. 刷新在线玩家相关物品状态

## `editor` / `edit` / `create` / `delete` / `input` 用途

这些命令提供了游戏内配方编辑器入口：

- `editor` - 打开配方编辑器索引界面，浏览所有可编辑配方
- `edit recipe <id>` - 直接打开指定配方的编辑界面
- `create recipe <id>` - 创建一个新的空配方并打开编辑界面
- `delete recipe <id>` - 删除指定配方
- `input <内容|cancel>` - 给当前等待文本输入的编辑器字段提交内容，或取消输入

> 当前编辑器与 Tab 补全统一使用 `recipe` 单数形式；解析器兼容 `recipes` 别名。

## `list` 适合什么时候用

- 确认某个配置文件是否被正确加载
- 查当前实例里到底有哪些配方
- 快速验证热重载是否成功

## Tab 补全

- 第一参数：`help`、`forge`、`book`、`reload`、`list`、`editor`、`edit`、`create`、`delete`、`input`
- `input` 第二参数：`cancel`
- `list` / `edit` / `create` / `delete` 第二参数：`recipe`
- `edit` / `delete` 第三参数：已加载的配方 ID
