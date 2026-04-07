# EmakiStrengthen Installation

本页只说明 Strengthen 模块的安装、启动检查与升级提示。

## 安装前提

| 项目     | 要求                                            |
| -------- | ----------------------------------------------- |
| Java     | `21`                                            |
| 服务端   | Paper `1.21.x`                                  |
| 必需前置 | `EmakiCoreLib`                                  |
| 可选前置 | `EmakiAttribute`、`EmakiForge`、PlaceholderAPI |

## 建议安装顺序

如果你只使用 Strengthen：

1. 安装 `EmakiCoreLib`
2. 安装 `EmakiStrengthen`

如果你整套一起使用，建议顺序：

1. `EmakiCoreLib`
2. `EmakiAttribute`
3. `EmakiForge`
4. `EmakiStrengthen`

这样更方便在首次启动时判断是哪一层出了问题。

## 安装步骤

1. 确认 `EmakiCoreLib` 已成功启动
2. 将 `EmakiStrengthen-1.0.0.jar` 放入 `plugins/`
3. 启动服务器
4. 检查默认资源是否已释放

## 首次启动后会生成什么

- `config.yml`
- `lang/zh_CN.yml`
- `gui/strengthen_gui.yml`
- `profiles/`
- `rules/`
- `materials/`

如果 `config.yml` 中的 `release_default_data` 设为 `false`，后续启动不会继续补出示例画像、规则和材料。

## 启动成功的判断标准

- `/emakistrengthen help` 可以正常执行
- 玩家执行 `/estrengthen open` 或 `/es open` 能打开强化界面
- 控制台没有 `strengthen-profile`、`strengthen-rule`、`strengthen-material` 读取失败报错
- 放入已知可识别来源的装备时，GUI 预览区域能正常显示强化结果

## 可选插件的影响

### EmakiAttribute

Strengthen 生成的属性增量通常会与 Attribute 的战斗属性体系配合使用。

如果你改过 Attribute 的属性 ID，需要同步检查 `profiles/` 里的强化画像。

### EmakiForge

Forge 生成的成品如果本身已是 Emaki 装配物品，Strengthen 会继续在其上叠加 `strengthen` 层，而不是覆盖掉锻造层。

### PlaceholderAPI

当前版本没有独立的 Strengthen 占位符扩展。

保留该软依赖主要是为了与套件其他模块共存时维持一致的运行环境，而不是因为 Strengthen 自己有独立的 PAPI 页面。

## 升级建议

- 升级后先执行一次 `/emakistrengthen reload`
- 如果你改过 `profiles/`、`rules/` 或 `materials/`，优先检查控制台加载汇总
- 如果在线玩家已有强化物品，重载后插件会自动刷新在线玩家背包中的强化层
- 如果你的副手画像仍沿用默认 `skill_*` 属性 ID，而 Attribute 侧已删除这些属性，升级后请一并改写该画像
