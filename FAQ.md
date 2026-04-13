# 常见问题汇总

本页收录跨模块的通用问题。各模块的专门问题请查看对应模块的 FAQ 页面。

## 文档相关

**Q: 为什么 Wiki 分成这么多页面？**

A: 把所有内容塞进一个页面会很难查阅。按功能和受众分开后，服主可以只看使用文档，开发者再看 API 文档，各取所需。

**Q: 为什么代码内容只在 API 文档里？**

A: 使用文档面向的是配置和操作，混入代码细节会影响可读性。开发相关的实现细节统一放在 API 文档中。

**Q: 为什么没有独立的配置总表页面？**

A: 配置总是跟具体功能绑在一起的。伤害配置跟着伤害引擎看，品质配置跟着品质系统看，这样更符合实际使用场景。

## 安装与依赖

**Q: 安装顺序搞错了会怎样？**

A: EmakiAttribute、EmakiForge 和 EmakiStrengthen 都依赖 EmakiCoreLib。如果 CoreLib 没装或没启动成功，这些模块都会无法加载并在控制台报错。

**Q: 可以只装其中一两个模块吗？**

A: CoreLib 必须装。Attribute、Forge 和 Strengthen 都可以根据需要选择安装，它们之间没有硬依赖关系。

**Q: 升级时需要注意什么？**

A:
1. 先备份现有配置
2. 先升级 CoreLib，再升级其他模块
3. 重载后检查控制台是否有配置迁移提示
4. 如果改过环境伤害映射或品质池，升级后要重新确认

## 配置与重载

**Q: 修改 YAML 配置后一定要重启吗？**

A: 大部分情况下不需要。当前业务模块都支持热重载：
- `/emakiattribute reload`
- `/emakiforge reload`
- `/emakistrengthen reload`
- CoreLib 的配置修改后会自动生效（动作模板等）

**Q: 重载失败怎么办？**

A:
1. 检查 YAML 语法（缩进、冒号、引号等）
2. 查看控制台报错信息
3. 对比默认配置文件找差异
4. 实在不行就恢复备份

## 模块专属 FAQ

各模块的详细问题解答：

- [EmakiCoreLib 常见问题](./EmakiCoreLib-FAQ.md)
- [EmakiAttribute 常见问题](./EmakiAttribute-FAQ.md)
- [EmakiForge 常见问题](./EmakiForge-FAQ.md)
- [EmakiStrengthen 常见问题](./EmakiStrengthen-FAQ.md)
