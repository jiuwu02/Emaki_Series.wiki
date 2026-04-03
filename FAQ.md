# Global FAQ

这个页面只保留跨模块的共性问题。模块内问题请优先看对应模块的 FAQ 页面。

## 为什么这套 Wiki 现在拆成很多页

因为当前需求不是“项目介绍”，而是“可维护、可发布、可按职责查阅的 Wiki”。把安装、配置、实现和 API 混在一起会让不同角色都难读。

## 为什么 Java 代码内容只放到 API 页面

这样可以让服主和策划看功能页时不被实现细节打断，也让开发者知道应该去哪里看扩展点。

## 为什么 YAML 配置不单独放一个总表页面

因为配置总是附着在具体功能上的：

- 伤害相关配置应该跟伤害引擎一起读
- 品质相关配置应该跟品质系统一起读
- GUI 模板配置应该跟 GUI 页面一起读

## 为什么当前仓库里 `git status` 看不到 `wiki/` 变化

因为当前项目的 `.gitignore` 把 `wiki` 目录忽略了。这意味着本地 `wiki/` 更像 Wiki 发布源目录，而不是当前主仓库已纳管目录。

## 模块 FAQ 在哪里

- [EmakiCoreLib FAQ](EmakiCoreLib-FAQ)
- [EmakiAttribute FAQ](EmakiAttribute-FAQ)
- [EmakiForge FAQ](EmakiForge-FAQ)
