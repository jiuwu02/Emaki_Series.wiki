# Emaki CoreLib - YAML 工具

## 概述

CoreLib 现在提供了一套统一的 YAML 读写与版本同步工具，供 Emaki 系列插件共享使用。它的目标不是取代 Bukkit 的 `YamlConfiguration`，而是在其之上补齐“默认资源复制、版本升级、缺失键补全、目录扫描加载”这些重复工作。

***

## 设计目标

- 让所有插件复用同一套 YAML 加载逻辑。
- 统一嵌套 YAML 的读取与写回格式。
- 在版本变化时只补齐默认文件中新增加、当前文件缺失的键。
- 尽量保留玩家或服主手动调整过的配置值。

***

## 核心能力

### 1. 普通读写

`YamlFiles` 提供基础的文件与资源读写能力：

- `load(File file)`
- `load(InputStream inputStream)`
- `loadResource(JavaPlugin plugin, String resourcePath)`
- `save(File file, YamlConfiguration configuration)`
- `save(File file, Map<String, ?> values)`
- `write(YamlConfiguration configuration, Map<String, ?> values)`

### 2. 默认资源复制

当目标文件不存在时，CoreLib 会从插件资源包中复制默认文件到数据目录。

### 3. 版本同步

`syncVersionedResource(...)` 会先读取默认资源中的版本键，再对比运行时文件中的版本键：

- 版本一致：不做额外处理
- 版本不同：把默认资源中新增加但当前文件缺失的键补进去
- 最后写回新版本号

这套逻辑适用于：

- `config_version`
- `lang_version`
- `schema_version`

***

## 嵌套 YAML 合并规则

CoreLib 的合并逻辑按路径递归处理嵌套节点：

- 只补缺失项，不覆盖已有值
- 叶子节点和子节点都能正确识别
- `ConfigurationSection` 会按完整路径写回

示例：

```yaml
command:
  reload:
    success: "重载成功"
```

如果新版本只新增了 `command.reload.failed`，升级时只会补这一项，而不会改动 `command.reload.success`。

***

## 目录加载

`YamlDirectoryLoader` 负责把一个目录里的多个 YAML 文件统一加载成注册表数据。插件只需要实现业务层的解析逻辑，不需要再重复写目录遍历和默认文件同步。

***

## 推荐用法

- 新增配置文件时，优先使用嵌套 YAML。
- 需要升级文件结构时，先提高版本键，再让 `syncVersionedResource(...)` 自动补缺项。
- 不要把版本同步逻辑散落到每个插件自己的 loader 中。

***

## 相关模块

- [Emaki CoreLib / 项目概述](Emaki_CoreLib-项目概述)
- [Emaki CoreLib / 安装指南](Emaki_CoreLib-安装指南)
- [Emaki Forge / 项目概述](Emaki_Forge-项目概述)
- [Emaki Attribute / 项目概述](Emaki_Attribute-项目概述)
