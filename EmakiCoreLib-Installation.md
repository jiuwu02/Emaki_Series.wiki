# EmakiCoreLib Installation

本页只说明 CoreLib 自己的安装与启动，不讨论上层业务模块。

## 安装前提

| 项目     | 要求                               |
| -------- | ---------------------------------- |
| Java     | `21`                               |
| 服务端   | Paper `1.21.x`                     |
| 必需前置 | 无                                 |
| 可选前置 | Vault、CoinsEngine、PlaceholderAPI |

## 安装步骤

1. 将 `EmakiCoreLib-2.0.0.jar` 放入 `plugins/`
2. 启动服务器
3. 确认插件成功生成数据目录和 `config.yml`

## 首次启动后会生成什么

- `config.yml`
- 语言资源目录

## 安装成功的判断标准

- 控制台出现 CoreLib 启动完成日志
- 没有依赖缺失报错
- 上层插件能够正常检测到 `EmakiCoreLib`

## 可选插件的影响

### Vault

如果安装了 Vault，动作系统的经济动作可以走 Vault 后端。

### CoinsEngine

如果安装了 CoinsEngine，可以提供多货币动作支持。

### PlaceholderAPI

如果安装了 PlaceholderAPI，动作系统中的文本可以解析外部占位符。

## 升级建议

- 先升级 CoreLib，再升级依赖它的业务插件
- 如果你维护的是自研插件，升级后优先检查动作模板与装配扩展是否仍然匹配当前行为
