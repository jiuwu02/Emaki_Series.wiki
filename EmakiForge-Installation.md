# EmakiForge Installation

本页只说明 Forge 模块的安装和启动检查。

## 安装前提

| 项目     | 要求                                              |
| -------- | ------------------------------------------------- |
| Java     | `21`                                              |
| 服务端   | Paper `1.21.x`                                    |
| 必需前置 | `EmakiCoreLib`                                    |
| 可选前置 | PlaceholderAPI、MMOItems、NeigeItems、CraftEngine |

## 安装步骤

1. 确认 `EmakiCoreLib` 已成功启动
2. 将 `EmakiForge-2.0.0.jar` 放入 `plugins/`
3. 启动服务器
4. 检查默认示例资源是否已释放

## 首次启动后会生成什么

- `config.yml`
- `blueprints/`
- `materials/`
- `recipes/`
- `gui/`
- `lang/`
- 玩家数据目录

## 启动成功的判断标准

- `/emakiforge help` 可以使用
- 玩家执行 `/eforge` 或 `/ef` 能打开锻造界面
- 配方图鉴能正常打开
- 控制台没有外部物品源桥接异常

## 可选插件的影响

### PlaceholderAPI

用于条件判断中的占位符替换。

### MMOItems

可作为物品来源之一。

### NeigeItems

可作为物品来源之一。

### CraftEngine

可作为物品来源之一。

## 升级建议

- 升级后先执行一次 `/emakiforge reload`
- 如果你依赖外部物品源，升级后优先检查控制台校验结果
- 如果你自定义过 GUI，升级后应检查结果预览与目标槽位交互是否仍符合预期
