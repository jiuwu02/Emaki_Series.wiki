# Wiki Maintenance

本页面向维护者，说明这套 `wiki/` 文件为什么适合 GitHub Wiki 发布，以及后续如何持续维护。

## 当前采用的页面约定

| 文件 | 作用 |
| --- | --- |
| `Home.md` | Wiki 首页 |
| `_Sidebar.md` | 侧边栏导航 |
| `_Footer.md` | 页脚 |
| 其余页面 | 单一主题的功能页、API 页或 FAQ 页 |

## 当前内容规范

- Wiki 内部链接统一使用页面名
- 需要引用主仓库内容时统一使用完整 GitHub URL
- Java 扩展内容只写进 API 页面
- YAML 配置说明只放到对应功能页
- 不使用会在 Wiki 仓库中失效的 `../Project/...` 相对源码链接

## 建议维护规则

以下任一内容变化时，都应检查对应 Wiki 页面：

- 根 `pom.xml`
- 子模块 `pom.xml`
- `plugin.yml`
- 默认配置文件
- 示例资源目录
- `release-notes.md`

## 发布到 GitHub Wiki 的建议流程

1. 克隆 Wiki 仓库
2. 用当前 `wiki/` 目录覆盖 Wiki 仓库根目录
3. 检查 `Home.md`、`_Sidebar.md`、`_Footer.md`
4. 提交并推送

```bash
git clone https://github.com/jiuwu02/Emaki_Series.wiki.git
```

## 提交前检查清单

- 首页和侧边栏是否指向真实页面
- 模块首页是否链接到了所有功能页
- 新增配置字段是否写进了正确的功能页
- 新增扩展点是否写进了对应 API 页
- 版本号、Java、Paper 基线是否已同步
