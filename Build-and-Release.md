# Build and Release

本页聚焦仓库级构建与发布，不讨论模块内部配置细节。

## Maven 结构

| 层级 | 说明 |
| --- | --- |
| 根 `pom.xml` | 父工程、模块聚合、统一依赖版本 |
| `EmakiCoreLib/pom.xml` | CoreLib JAR |
| `EmakiAttribute/pom.xml` | Attribute JAR |
| `EmakiForge/pom.xml` | Forge JAR |

## 常用命令

### 全量构建

```bash
mvn clean package
```

### 构建单模块及依赖

```bash
mvn -pl EmakiCoreLib -am package
mvn -pl EmakiAttribute -am package
mvn -pl EmakiForge -am package
```

### 只编译不打包

```bash
mvn clean compile
```

## 输出产物

- `EmakiCoreLib/target/EmakiCoreLib-2.0.0.jar`
- `EmakiAttribute/target/EmakiAttribute-2.0.0.jar`
- `EmakiForge/target/EmakiForge-2.0.0.jar`

## 推荐发布顺序

1. `EmakiCoreLib`
2. `EmakiAttribute`
3. `EmakiForge`

## 发布前同步清单

- 根 `pom.xml` 与子模块版本是否一致
- `plugin.yml` 中的命令、权限、版本是否一致
- `release-notes.md` 是否已经更新
- Wiki 首页和模块页是否已同步

## Wiki 发布说明

插件发布和 Wiki 发布是两条不同流程：

- 插件发布面向 `target/*.jar`
- Wiki 发布面向 `wiki/*.md`

具体 Wiki 维护规范见 [Wiki Maintenance](Wiki-Maintenance)。
