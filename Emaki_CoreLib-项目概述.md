# Emaki CoreLib - 项目概述

## 模块定位

`Emaki_CoreLib` 是 Emaki 系列插件的公共运行时与基础能力库，负责向上层插件提供一致的 API、配置模型与运行时抽象。该模块的目标不是承载具体玩法，而是沉淀可以跨插件复用的底层能力。

## 设计目标

- 统一系列插件的基础设施实现，降低重复开发成本。
- 通过稳定的数据结构和接口边界提升模块可维护性。
- 在不引入额外业务耦合的前提下，为上层插件提供可扩展能力。
- 将通用逻辑下沉到 CoreLib，使功能插件聚焦业务实现。

## 能力范围

| 能力域         | 说明                                           |
| -------------- | ---------------------------------------------- |
| GUI            | 模板解析、会话管理、组件渲染与交互处理         |
| 物品源         | 原版物品与第三方物品系统的统一抽象             |
| 表达式         | 基于 exp4j 的数值表达式解析与计算              |
| 条件评估       | 配置驱动的条件判断与逻辑组合                   |
| 动作系统       | 面向配置执行的动作注册、解析与调度             |
| 占位符         | 对 PlaceholderAPI 与内部上下文占位符的统一解析 |
| 经济桥接       | 对 Vault、CoinsEngine 等经济实现的适配         |
| YAML 工具      | 统一配置读写、版本同步与嵌套合并               |
| 数学与文本工具 | 公共数值工具、文本格式化与消息处理             |

## 技术基线

| 项目     | 说明                               |
| -------- | ---------------------------------- |
| 运行环境 | Paper 1.21+                        |
| 开发语言 | Java 21                            |
| 打包方式 | Maven Shade                        |
| 必需依赖 | Paper API                          |
| 主要库   | exp4j                              |
| 可选集成 | Vault、CoinsEngine、PlaceholderAPI |

## 包结构概览

```text
emaki.jiuwu.craft.corelib
├── condition
├── config
├── economy
├── expression
├── gui
├── item
├── math
├── action
├── placeholder
├── text
└── yaml
```

## 依赖关系

```text
Emaki CoreLib
    ├── Paper API
    ├── exp4j
    ├── Vault           (optional)
    ├── CoinsEngine     (optional)
    └── PlaceholderAPI  (optional)
```

## 适用场景

- 为 Emaki 系列插件提供统一的基础框架。
- 为独立业务插件提供 GUI、表达式、条件与动作执行能力。
- 作为 Paper 插件项目的公共组件层，减少同类实现重复建设。
- 作为共享 YAML 基础层，统一默认资源复制、版本同步与目录加载。

## 部署说明

1. 将 `Emaki_CoreLib-<version>.jar` 放入服务器 `plugins/` 目录。
2. 首次启动后检查默认配置与语言文件是否生成。
3. 如需第三方集成，请同时安装对应依赖插件。

## 后续阅读

- [安装指南](Emaki_CoreLib-安装指南)
- [YAML 工具](Emaki_CoreLib-YAML工具)
- [GUI 系统](Emaki_CoreLib-GUI系统)
- [物品源系统](Emaki_CoreLib-物品源系统)
- [动作系统](Emaki_CoreLib-动作系统)
- [API 接口文档](Emaki_CoreLib-API接口文档)

### 作为依赖使用

在 `pom.xml` 中添加依赖：

```xml
<dependency>
    <groupId>emaki.jiuwu.craft</groupId>
    <artifactId>emaki-corelib</artifactId>
    <version>1.5.0</version>
    <scope>provided</scope>
</dependency>
```

在 `plugin.yml` 中声明依赖：

```yaml
depend:
  - Emaki_CoreLib
```

### 获取插件实例

```java
EmakiCoreLibPlugin plugin = EmakiCoreLibPlugin.getInstance();
```

---

## 版本兼容性

| CoreLib 版本 | Paper API | Minecraft 版本 |
| ------------ | --------- | -------------- |
| 1.5.0        | 1.21+     | 1.21+          |

---

## 支持与反馈

- **作者**：JiuWu
- **项目地址**：Emaki Plugin Series
- **问题反馈**：请通过项目 Issue 提交

---

## 下一步

- [安装指南](Emaki_CoreLib-安装指南) - 详细的安装与配置说明
- [GUI系统](Emaki_CoreLib-GUI系统) - 了解强大的GUI框架
- [物品源系统](Emaki_CoreLib-物品源系统) - 统一的物品管理方案
- [表达式引擎](Emaki_CoreLib-表达式引擎) - 灵活的数值计算
- [条件评估器](Emaki_CoreLib-条件评估器) - 条件判断系统
- [数学工具](Emaki_CoreLib-数学工具) - 数值处理与随机数生成
- [动作系统](Emaki_CoreLib-动作系统) - 动作注册、执行与内置动作
- [API文档](Emaki_CoreLib-API接口文档) - 完整的开发者接口
- [常见问题](Emaki_CoreLib-常见问题) - 问题解答与故障排查
- [使用示例](Emaki_CoreLib-使用示例) - 完整代码示例
