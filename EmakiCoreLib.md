# EmakiCoreLib

`EmakiCoreLib` 是整个套件的基础设施层。它本身不是玩家功能插件，而是统一提供动作执行、GUI、物品源、物品装配、占位符、异步任务和性能监控能力。

## 模块定位

| 项目          | 当前值                             |
| ------------- | ---------------------------------- |
| 插件名        | `EmakiCoreLib`                     |
| 版本          | `2.0.0`                            |
| `api-version` | `1.21`                             |
| 硬依赖        | 无                                 |
| 软依赖        | Vault、CoinsEngine、PlaceholderAPI |

## 这个模块解决什么问题

- 让业务插件复用统一的动作 DSL
- 让 GUI 模板和会话逻辑不必在每个插件里重写
- 让不同来源的物品可以走同一套识别和创建接口
- 让结果物品可以通过层叠方式稳定组装和重建
- 让异步任务、异步 YAML 和性能采样不必到处复制

## 页面分工

| 主题         | 页面                                                                           |
| ------------ | ------------------------------------------------------------------------------ |
| 安装与启动   | [EmakiCoreLib Installation](EmakiCoreLib-Installation)                         |
| 动作 DSL     | [CoreLib Action System](CoreLib-Action-System)                                 |
| GUI 模板     | [EmakiCoreLib GUI System](EmakiCoreLib-GUI-System)                             |
| 物品源       | [EmakiCoreLib Item Sources](EmakiCoreLib-Item-Sources)                         |
| 物品装配     | [CoreLib Item Assembly](CoreLib-Item-Assembly)                                 |
| 经济与占位符 | [EmakiCoreLib Economy and Placeholders](EmakiCoreLib-Economy-and-Placeholders) |
| 异步与监控   | [EmakiCoreLib Async and Monitoring](EmakiCoreLib-Async-and-Monitoring)         |
| Java 扩展面  | [EmakiCoreLib API](EmakiCoreLib-API)                                           |

## 当前运行时重点

- 动作系统当前实际注册 `22` 个内置动作
- 物品装配服务默认注册 `forge` 和 `strengthen` 两个命名空间
- 预览缓存、异步任务和性能采样都已经接进运行时

## 配置现实情况

当前 `config.yml` 文件里可见的段不少，但真正被 CoreLib 主配置模型明确读入的核心内容是 `action.templates`。因此本模块的配置说明不会伪造成一个“已经完全实现的大配置系统”。

## 推荐阅读顺序

1. [EmakiCoreLib Installation](EmakiCoreLib-Installation)
2. [CoreLib Action System](CoreLib-Action-System)
3. [EmakiCoreLib Item Sources](EmakiCoreLib-Item-Sources)
4. [CoreLib Item Assembly](CoreLib-Item-Assembly)
5. [EmakiCoreLib API](EmakiCoreLib-API)
