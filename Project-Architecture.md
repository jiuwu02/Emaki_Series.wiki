# Project Architecture

这个页面只讲模块边界、职责和依赖，不承担配置说明或 API 说明。

## 模块关系

```text
emaki-parent
├── EmakiCoreLib
├── EmakiAttribute -> depend on EmakiCoreLib
└── EmakiForge     -> depend on EmakiCoreLib
```

## 仓库结构

```text
Project/
├── EmakiCoreLib/
├── EmakiAttribute/
├── EmakiForge/
├── wiki/
├── README.md
├── release-notes.md
└── pom.xml
```

## 模块职责

### EmakiCoreLib

- 提供动作系统、GUI 框架、物品源、物品装配、占位符、异步任务和性能监控
- 作为上层插件共享的运行时基础设施

### EmakiAttribute

- 提供属性定义、Lore 解析、资源系统、自定义伤害类型、多阶段伤害结算和战斗反馈
- 负责 PlaceholderAPI、MMOItems、MythicMobs 等战斗相关桥接

### EmakiForge

- 提供蓝图、材料、配方、品质系统、锻造 GUI、玩家历史和结果发放
- 依赖 CoreLib 的物品装配系统生成成品

## 当前版本的设计重点

- 基础设施统一收口到 `EmakiCoreLib`
- Attribute 采用“异步计算，主线程收尾”的伤害模型
- Forge 已把结果生成和元数据修改收口到装配系统

## 继续阅读

- 基础设施： [EmakiCoreLib](EmakiCoreLib)
- 属性系统： [EmakiAttribute](EmakiAttribute)
- 锻造系统： [EmakiForge](EmakiForge)
