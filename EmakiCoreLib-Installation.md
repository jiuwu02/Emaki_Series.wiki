# 安装指南

本章节将指导您完成 EmakiCoreLib 的安装与基础配置。

## 环境要求

### 服务端要求

| 项目       | 要求                                   |
| ---------- | -------------------------------------- |
| 服务端类型 | Paper 或其分支（Purpur, Pufferfish等） |
| 服务端版本 | 1.21 或更高版本                        |
| Java版本   | Java 21 或更高版本                     |

### 依赖插件

| 插件           | 必需性 | 说明                        |
| -------------- | ------ | --------------------------- |
| PlaceholderAPI | 推荐   | 提供变量解析支持            |
| Vault          | 可选   | 经济系统支持                |
| CoinsEngine    | 可选   | 经济系统支持（可替代Vault） |

## 安装步骤

### 第一步：下载插件

将 `EmakiCoreLib-x.x.x.jar` 文件放入服务器的 `plugins` 目录。

### 第二步：安装依赖（可选）

如果您需要使用经济系统相关功能，请安装以下插件之一：

**Vault方案**：
1. 下载 [Vault](https://www.spigotmc.org/resources/vault.34315/)
2. 安装对应的经济插件（如 EssentialsX, CMI 等）
3. 将Vault放入 `plugins` 目录

**CoinsEngine方案**：
1. 下载 [CoinsEngine](https://www.spigotmc.org/resources/coinsengine.103699/)
2. 将CoinsEngine放入 `plugins` 目录

### 第三步：启动服务器

启动服务器后，EmakiCoreLib 将自动生成配置文件。

### 第四步：验证安装

使用以下命令验证插件是否正确加载：

```
/plugins
```

确认列表中显示 `EmakiCoreLib` 且为绿色（表示已启用）。

## 配置文件

首次启动后，插件会在 `plugins/EmakiCoreLib/` 目录下生成以下文件：

```
plugins/EmakiCoreLib/
├── config.yml      # 主配置文件
└── lang/
    └── zh_CN.yml   # 语言文件
```

### 主配置文件 (config.yml)

```yaml
# Emaki CoreLib 默认配置
config_version: "1.3.0"

text:
  default_prefix: "<gray>[<gold>Emaki CoreLib</gold>]</gray>"

item_source:
  allow_custom_registry: true

gui:
  default_sound:
    sound: "ui.button.click"
    volume: 1.0
    pitch: 1.0

action:
  debug: false
  templates:
    # 在此定义可复用的动作模板
    # forge_success_common:
    #   - 'send_message text="<green>成功获得 %forge_result_item_name%</green>"'
```

### 配置项说明

| 配置项                              | 类型    | 默认值  | 说明                       |
| ----------------------------------- | ------- | ------- | -------------------------- |
| `config_version`                    | String  | "1.3.0" | 配置文件版本，请勿修改     |
| `text.default_prefix`               | String  | 见上方  | 默认消息前缀               |
| `item_source.allow_custom_registry` | Boolean | true    | 是否允许自定义物品来源注册 |
| `gui.default_sound`                 | Section | -       | GUI默认点击音效            |
| `action.debug`                      | Boolean | false   | 动作系统调试模式           |
| `action.templates`                  | Section | -       | 动作模板定义               |

## 常见问题

### Q: 提示"Unsupported class file major version"

**原因**：Java版本过低。

**解决方案**：升级到 Java 21 或更高版本。

### Q: 提示"Unknown dependency: EmakiCoreLib"

**原因**：EmakiCoreLib 未正确加载或未安装。

**解决方案**：
1. 确认 `EmakiCoreLib.jar` 在 `plugins` 目录中
2. 检查服务器日志是否有错误信息
3. 确保 EmakiCoreLib 在依赖它的插件之前加载

### Q: 经济功能不工作

**原因**：未安装经济插件或配置错误。

**解决方案**：
1. 确认已安装 Vault 或 CoinsEngine
2. 检查经济插件是否正确配置
3. 查看服务器日志中的错误信息

## 下一步

- [配置说明](EmakiCoreLib-Configuration) - 详细了解各项配置参数
- [动作系统](EmakiCoreLib-Action-System) - 学习动作系统的使用
- [API参考](EmakiCoreLib-API-Reference) - 开发者集成指南
