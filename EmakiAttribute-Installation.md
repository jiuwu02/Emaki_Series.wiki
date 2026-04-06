# EmakiAttribute Installation

本页只说明 Attribute 模块的安装、启动和首次检查。

## 安装前提

| 项目 | 要求 |
| --- | --- |
| Java | `21` |
| 服务端 | Paper `1.21.x` |
| 必需前置 | `EmakiCoreLib` |
| 可选前置 | MythicMobs、PlaceholderAPI、MMOItems |

## 安装步骤

1. 确认 `EmakiCoreLib` 已成功启动
2. 将 `EmakiAttribute-2.0.0.jar` 放入 `plugins/`
3. 启动服务器
4. 检查默认配置与资源目录是否已生成

## 首次启动后会生成什么

- `config.yml`
- `attribute_balance.yml`
- `attributes/`
- `damage_types/`
- `profiles/`
- `lore_formats/`
- `lang/`

## 启动成功的判断标准

- 控制台没有提示缺少 `EmakiCoreLib`
- `/emakiattribute help` 有返回
- 玩家登录后属性同步没有报错

## 可选插件的影响

### PlaceholderAPI

会注册 `%emakiattribute_*%` 变量。

### MMOItems

允许从装备中读取映射到 Emaki 属性的数值。

### MythicMobs

允许 Mythic 怪物属性进入 Emaki 系统，并可在 Mythic 技能配置里调用 Emaki 的 mechanic / condition。

## 升级建议

- 升级前保留旧配置备份
- 升级后执行一次 `/emakiattribute reload`
- 如果你改过环境伤害映射，升级后要重新检查 `allowed_damage_causes`
