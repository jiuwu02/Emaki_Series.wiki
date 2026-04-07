# CoreLib Lore 字段标准化迁移指南

> **适用版本：** EmakiCoreLib 2026-04-08 及以后
>
> **重要提示：** 本次更新采用了**硬切换策略**，所有旧版字段名和兼容方法已被完全移除。请务必在升级前完成配置文件和代码的迁移。

***

## 变更概述

### 为什么需要这次变更？

为了统一代码风格、提高可读性并符合行业最佳实践，我们对 Lore 操作系统的字段命名进行了全面标准化：

- **统一命名规范**：采用 snake_case 风格的 YAML 配置键名
- **语义更加清晰**：字段名称更能表达其真实含义
- **消除歧义**：避免 `content`（内容 vs 内容行）、`target`（目标 vs 搜索模式）等模糊用词

### 变更范围

本次变更涉及以下核心类：

1. **SearchInsertConfig** - 搜索插入配置（9 个字段）
2. **LoreSearchInsertResult** - 操作结果（4 个字段）
3. **EmakiPresentationEntry** - 展示条目（5 个字段）

**总计：** 18 个字段重命名 + 移除所有向后兼容层

***

## 完整字段映射表

### SearchInsertConfig 字段映射

| 旧字段名（已废弃）                 | 新字段名                                   | 说明           |
| ---------------------------------- | ------------------------------------------ | -------------- |
| `action` / `type`                  | `actionType` / `action_type`               | 动作类型       |
| `mode`                             | `searchMode` / `search_mode`               | 搜索模式       |
| `position`                         | `insertPosition` / `insert_position`       | 插入位置       |
| （无变化）                         | `matchIndex` / `match_index`               | 匹配索引       |
| `targetPattern` / `target_pattern` | `searchPattern` / `search_pattern`         | 搜索模式文本   |
| `ignoreCase` / `ignore_case`       | `caseInsensitive` / `case_insensitive`     | 是否忽略大小写 |
| `content` / `content_lines`        | `contentLines` / `content_lines`           | 内容行列表     |
| `inheritStyle` / `inherit_style`   | `styleInheritance` / `style_inheritance`   | 样式继承       |
| `onNotFound` / `on_not_found`      | `onNotFoundPolicy` / `on_not_found_policy` | 未找到策略     |

### LoreSearchInsertResult 字段映射

| 旧字段名/方法（已废弃） | 新字段名               | 说明               |
| ----------------------- | ---------------------- | ------------------ |
| `loreLines()`           | `modifiedLore()`       | 修改后的 Lore 列表 |
| `status()`              | `executionStatus()`    | 执行状态枚举       |
| `detail()`              | `statusMessage()`      | 状态消息文本       |
| `mutated()` 方法        | `mutationApplied` 字段 | 是否应用了修改     |

### EmakiPresentationEntry 字段映射

| 旧字段名（已废弃）       | 新字段名                               | 说明         |
| ------------------------ | -------------------------------------- | ------------ |
| `type`                   | `entryType` / `entry_type`             | 条目类型     |
| `anchor`                 | `searchPattern` / `search_pattern`     | 搜索锚点     |
| `template`               | `contentTemplate` / `content_template` | 内容模板     |
| `sequence`               | `sequenceOrder` / `sequence_order`     | 序列顺序     |
| `sourceId` / `source_id` | `sourceNamespace` / `source_namespace` | 来源命名空间 |

***

## 配置文件迁移

### YAML 配置示例对比

#### 示例 1：搜索插入操作

**❌ 旧版配置（不再支持）：**

```yaml
lore_actions:
  - action: "exact_search_insert_below"
    target_pattern: "<gray>基础属性</gray>"
    content:
      - "<white>攻击力: +12</white>"
    ignore_case: false
    inherit_style: true
    on_not_found: "append_to_end"
```

**✅ 新版配置：**

```yaml
lore_actions:
  - action: "exact_search_insert_below"
    search_pattern: "<gray>基础属性</gray>"
    content_lines:
      - "<white>攻击力: +12</white>"
    case_insensitive: false
    style_inheritance: true
    on_not_found_policy: "append_to_end"
```

#### 示例 2：正则搜索操作

**❌ 旧版配置：**

```yaml
lore_actions:
  - action: "regex_search_insert_above[2]"
    target_pattern: ".*属性.*"
    ignore_case: true
    content:
      - "<gold>稀有词条</gold>"
```

**✅ 新版配置：**

```yaml
lore_actions:
  - action: "regex_search_insert_above[2]"
    search_pattern: ".*属性.*"
    case_insensitive: true
    content_lines:
      - "<gold>稀有词条</gold>"
```

#### 示例 3：固定位置操作

**❌ 旧版配置：**

```yaml
lore_actions:
  - action: "append"
    content:
      - "<gray>由锻造获得</gray>"
  - action: "insert_below"
    target_pattern: "锻造属性:"
    content:
      - "<red>火焰伤害: +10</red>"
```

**✅ 新版配置：**

```yaml
lore_actions:
  - action: "append"
    content_lines:
      - "<gray>由锻造获得</gray>"
  - action: "insert_below"
    target_pattern: "锻造属性:"
    content_lines:
      - "<red>火焰伤害: +10</red>"
```

#### 示例 4：展示条目（EmakiPresentationEntry）

**❌ 旧版 Map 数据：**

```java
Map<String, Object> oldMap = Map.of(
    "type", "lore_append",
    "anchor", "属性:",
    "template", "{damage} 伤害",
    "sequence", 5,
    "source_id", "attribute"
);
```

**✅ 新版 Map 数据：**

```java
Map<String, Object> newMap = Map.of(
    "entry_type", "lore_append",
    "search_pattern", "属性:",
    "content_template", "{damage} 伤害",
    "sequence_order", 5,
    "source_namespace", "attribute"
);
```

***

## 代码迁移指南

### Java 代码示例对比

#### 创建 SearchInsertConfig

**❌ 旧版代码（已无法编译）：**

```java
// 旧的构造函数或工厂方法（已移除）
SearchInsertConfig config = SearchInsertConfig.builder()
    .action("search_insert_below")
    .mode(SearchMode.EXACT)
    .targetPattern("锻造属性:")
    .ignoreCase(false)
    .content(List.of("火焰伤害"))
    .build();

// 或使用旧字段访问
String pattern = config.targetPattern();     // ❌ 不存在
List<String> lines = config.content();        // ❌ 不存在
boolean ignore = config.ignoreCase();         // ❌ 不存在
```

**✅ 新版代码：**

```java
// 使用新的 Record 构造器
SearchInsertConfig config = new SearchInsertConfig(
    "search_insert_below",                    // actionType
    SearchMode.EXACT,                         // searchMode
    InsertPosition.BELOW,                     // insertPosition
    1,                                        // matchIndex
    "锻造属性:",                               // searchPattern
    false,                                    // caseInsensitive
    List.of("火焰伤害"),                      // contentLines
    true,                                     // styleInheritance
    OnNotFoundPolicy.APPEND_TO_END            // onNotFoundPolicy
);

// 使用新的 getter 方法
String pattern = config.searchPattern();       // ✅ 正确
List<String> lines = config.contentLines();     // ✅ 正确
boolean ignore = config.caseInsensitive();     // ✅ 正确
```

#### 处理操作结果

**❌ 旧版代码：**

```java
LoreSearchInsertResult result = processor.apply(config, lore);

List<String> newLore = result.loreLines();   // ❌ 已移除
StatusEnum status = result.status();          // ❌ 已移除
String msg = result.detail();                 // ❌ 已移除
boolean changed = result.mutated();           // ❌ 已移除
```

**✅ 新版代码：**

```java
LoreSearchInsertResult result = processor.apply(config, lore);

List<String> newLore = result.modifiedLore();          // ✅ 正确
LoreSearchInsertStatus status = result.executionStatus(); // ✅ 正确
String msg = result.statusMessage();                    // ✅ 正确
boolean changed = result.mutationApplied();             // ✅ 正确
```

#### 反序列化展示条目

**❌ 旧版代码：**

```java
// 旧版 fromMap 支持旧字段名（已移除此功能）
Map<String, Object> map = getMapFromSomewhere();
EmakiPresentationEntry entry = EmakiPresentationEntry.fromMap(map);
// 旧版会自动将 "type" 映射到 entryType 等（已移除）
```

**✅ 新版代码：**

```java
// 必须使用新的标准化字段名
Map<String, Object> map = Map.of(
    "entry_type", "lore_insert",           // ✅ 必须
    "search_pattern", "属性:",              // ✅ 必须
    "content_template", "{damage}",          // ✅ 必须
    "sequence_order", 5,                    // ✅ 必须
    "source_namespace", "attribute"         // ✅ 必须
);

EmakiPresentationEntry entry = EmakiPresentationEntry.fromMap(map); // ✅ 正确
```

***

## 迁移步骤清单

### 步骤 1：备份现有配置

在开始迁移之前，务必备份所有相关文件：

```bash
# 备份配置文件夹
cp -r ./config ./config_backup_20260408

# 或者使用 Git
git add .
git commit -m "备份：升级前的配置快照"
```

### 步骤 2：全局搜索旧字段名

在你的项目中搜索以下关键字，找出所有需要更新的位置：

**YAML 配置文件中搜索：**
- `target_pattern:` → 替换为 `search_pattern:`
- `ignore_case:` → 替换为 `case_insensitive:`
- `inherit_style:` → 替换为 `style_inheritance:`
- `on_not_found:` → 替换为 `on_not_found_policy:`
- `content:` (在 lore_actions 下) → 替换为 `content_lines:`

**Java 代码中搜索：**
- `.targetPattern()` → `.searchPattern()`
- `.ignoreCase()` → `.caseInsensitive()`
- `.content(` → `.contentLines(`
- `.inheritStyle()` → `.styleInheritance()`
- `.onNotFound(` → `.onNotFoundPolicy(`
- `.loreLines()` → `.modifiedLore()`
- `.status()` → `.executionStatus()`
- `.detail()` → `.statusMessage()`
- `.mutated()` → `.mutationApplied()`
- `.type(` → `.entryType(`
- `.anchor(` → `.searchPattern(`
- `.template(` → `.contentTemplate(`
- `.sequence(` → `.sequenceOrder(`
- `.sourceId(` → `.sourceNamespace(`

### 步骤 3：批量替换

使用 IDE 的"查找和替换"功能或脚本进行批量替换：

**VS Code / IntelliJ IDEA：**
1. 打开"全局替换"对话框（Ctrl+Shift+H）
2. 勾选"正则表达式"选项（如需要）
3. 输入旧字段名和新字段名
4. 预览替换结果
5. 确认替换

**PowerShell 脚本示例（Windows）：**

```powershell
# 替换 YAML 文件中的旧字段名
Get-ChildItem -Path ".\config" -Filter "*.yml" -Recurse | ForEach-Object {
    $content = Get-Content $_.FullName -Raw
    $content = $content -replace 'target_pattern:', 'search_pattern:'
    $content = $content -replace 'ignore_case:', 'case_insensitive:'
    $content = $content -replace 'inherit_style:', 'style_inheritance:'
    $content = $content -replace 'on_not_found:', 'on_not_found_policy:'
    Set-Content -Path $_.FullName -Value $content
}
```

### 步骤 4：编译验证

完成替换后，执行编译以验证更改：

```bash
mvn clean compile
# 或
gradle build
```

**常见编译错误及解决方案：**

| 错误信息                                     | 原因                 | 解决方案                   |
| -------------------------------------------- | -------------------- | -------------------------- |
| `cannot find symbol: method targetPattern()` | 使用了旧 API         | 更新为 `searchPattern()`   |
| `cannot find symbol: method ignoreCase()`    | 使用了旧 API         | 更新为 `caseInsensitive()` |
| `cannot find symbol: variable content`       | 使用了旧字段名       | 更新为 `contentLines`      |
| `constructor not found`                      | 使用了旧构造参数顺序 | 更新为新 Record 参数顺序   |

### 步骤 5：运行时测试

编译通过后，进行实际运行测试：

1. **启动服务器**并加载插件
2. **检查日志**是否有配置解析错误
3. **测试物品生成**确保 Lore 显示正确
4. **验证搜索插入**功能是否正常工作
5. **检查错误处理**未找到目标时的行为是否符合预期

### 步骤 6：清理与文档更新

- 删除备份文件（确认一切正常后）
- 更新项目内部文档
- 通知团队成员关于 API 变更
- 在 CHANGELOG 中记录此次升级

***

## 常见问题解答

### Q1：为什么选择硬切换而不是渐进式迁移？

**A：** 我们评估了两种方案的利弊：

**渐进式迁移（兼容层）的优点：**
- 平滑过渡，不破坏现有配置
- 给用户更多时间适应

**渐进式迁移的缺点：**
- 维护双倍代码量（新旧两套 API）
- 增加运行时开销（需要判断和转换）
- 长期保留"技术债务"
- 可能导致用户永远不迁移

**硬切换的优点：**
- 一次性彻底解决问题
- 代码库更简洁
- 强制用户快速适配新标准
- 减少未来维护成本

**最终决定：** 采用硬切换策略，配合详细的迁移文档，帮助用户一次性完成升级。

### Q2：我的配置文件很多，有没有自动化工具？

**A：** 你可以使用以下方式：

1. **IDE 全局替换**：大多数现代 IDE 都支持跨文件搜索替换
2. **脚本批量处理**：参考本文档"步骤 3"中的 PowerShell 脚本示例
3. **正则表达式匹配**：对于复杂场景，使用正则可以精确匹配

如果你有大量复杂的自定义配置，建议先在一小部分文件上手动测试，验证无误后再批量处理。

### Q3：如果遗漏了某些旧字段名会发生什么？

**A：** 取决于具体情况：

**YAML 配置文件：**
- 如果使用了未识别的字段名，CoreLib 会记录警告日志
- 该字段将被忽略，可能导致行为不符合预期
- 建议仔细检查启动日志中的警告信息

**Java 代码：**
- 编译时会直接报错（找不到符号）
- 无法启动直到修复所有编译错误

### Q4：第三方插件如何适配？

**A：** 如果你依赖 CoreLib 并使用了 Lore 相关 API：

1. **立即更新你的依赖**到最新版本的 CoreLib
2. **按照本指南迁移**所有字段名和方法调用
3. **重新发布你的插件**并通知用户需要同时升级 CoreLib
4. **在插件的 README 或更新日志中说明**此兼容性要求

建议在插件的 `plugin.yml` 或 `pom.xml` 中明确声明对 CoreLib 版本的最低要求。

### Q5：未来还会有类似的字段重命名吗？

**A：** 我们希望这是最后一次大规模的字段重命名。当前的命名规范已经遵循了：

- **Java 规范**：Record 类使用 camelCase 字段名
- **YAML 惯例**：配置文件使用 snake_case 键名
- **语义清晰**：每个字段名都能准确表达其用途

除非发现严重的命名问题或需要与外部标准对齐，否则我们计划保持当前 API 的稳定性。

***

## 迁移检查清单

在宣布迁移完成前，请逐项确认：

- [ ] 所有 YAML 配置文件已更新为新字段名
- [ ] 所有 Java 源代码已更新为新 API
- [ ] 项目成功编译，无错误
- [ ] 服务器启动时无配置解析警告
- [ ] 物品 Lore 显示正确
- [ ] 搜索插入功能正常工作
- [ ] 错误处理逻辑符合预期
- [ ] 单元测试全部通过
- [ ] 已更新项目文档
- [ ] 已通知相关人员/团队成员
- [ ] 已创建 Git 提交记录此次变更
- [ ] 已备份并在测试环境验证

***

## 需要帮助？

如果在迁移过程中遇到问题：

1. **查阅本文档**的详细示例和 FAQ
2. **查看 API 参考** [EmakiCoreLib-API](EmakiCoreLib-API)
3. **检查配置示例** [CoreLib-Item-Assembly](CoreLib-Item-Assembly)
4. **提交 Issue** 到项目仓库（附上具体的错误信息和配置片段）

***

## 相关链接

- [物品装配系统](CoreLib-Item-Assembly) - 配置格式详细说明
- [API 参考文档](EmakiCoreLib-API) - 完整的接口定义
- [EmakiCoreLib 安装](EmakiCoreLib-Installation) - 安装和升级指南
- [常见问题汇总](FAQ) - 其他常见问题解答

---

**最后更新时间：** 2026-04-08  
**适用版本：** EmakiCoreLib v2026.04+  
**维护团队：** Emaki 开发组
