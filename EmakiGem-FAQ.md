# EmakiGem 常见问题

本页收集 EmakiGem 使用过程中的常见问题和解决方案。

## 安装与启动

<details>
<summary><b>Q: 启动报错 "Required plugin EmakiCoreLib not found"？</b></summary>

**原因**: 未安装 EmakiCoreLib 或版本过低。

**解决步骤**:
1. 确认 `EmakiCoreLib` JAR 存在
2. 确认 CoreLib 控制台显示启动成功
3. 确保加载顺序正确（先 CoreLib 后 Gem）

</details>

<details>
<summary><b>Q: 启动报错 "Cannot find class XXX" / NoClassDefFoundError？</b></summary>

**原因**: JAR 文件损坏或不兼容。

**解决步骤**:
1. 重新下载官方发布的 JAR
2. 清除旧版本缓存
3. 确认 Java 版本 ≥ 21

</details>

<details>
<summary><b>Q: 配置文件未自动生成？</b></summary>

**检查项**:
1. `plugins/EmakiGem/` 目录是否存在
2. 目录权限是否正确（服务器有读写权限）
3. 查看 `release_default_data: true` 是否设置
4. 手动创建目录后重载：`/emakigem reload`

</details>

## 功能使用

<details>
<summary><b>Q: 打开 GUI 提示 "无效装备"？</b></summary>

**可能原因及排查**:

1. **放入 GUI 的物品未被识别**
   ```bash
   # 检查 items/ 下是否有匹配的定义
   # 确认 item_sources 或 lore_contains 匹配规则
   ```

2. **装备定义加载失败**
   - 查看 `/emakigem reload` 后的控制台输出
   - 检查 YAML 语法错误（缩进、冒号后空格等）

3. **物品源插件未安装**
   - 如使用 MMOItems 物品，确认 MMOItems 已安装且正常工作

</details>

<details>
<summary><b>Q: 镶嵌按钮灰色无法点击？</b></summary>

**逐一检查以下条件**:

- [ ] GUI 目标装备槽中已放入有效的可镶嵌装备
- [ ] 已从背包拖起有效的宝石物品并点击目标宝石槽
- [ ] 选中的插槽已开启且空闲
- [ ] 宝石类型与插槽类型兼容
- [ ] 同 ID 宝石数量未达上限
- [ ] 同类型宝石数量未达上限
- [ ] 经济余额充足（如启用经济）
- [ ] 所需 GUI 材料槽中的材料充足（如需要材料）

**调试方法**: 开启详细日志查看具体哪个验证失败

</details>

<details>
<summary><b>Q: 镶嵌成功但属性不生效？</b></summary>

**分两种情况**:

**情况 A：Lore 上没显示属性**
- 检查宝石定义的 `stats` 字段是否配置
- 检查宝石定义或升级等级上的 `structured_presentation` 是否正确补充了需要展示的说明区块
- 重载后重新镶嵌测试

**情况 B：战斗中无加成效果**
- 确认 **EmakiAttribute** 已安装且正常启动
- 检查 `ea_attributes` 字段中的属性 ID 是否在 Attribute 中定义
- 确认 Attribute 的伤害引擎正在计算该属性

**注意**: 未安装 Attribute 时只显示 Lore，不参与战斗计算。这是正常行为。

</details>

<details>
<summary><b>Q: 经济扣除不生效？</b></summary>

**排查清单**:

1. **Vault 是否正常**
   - 测试 Vault 连接：`/eco` 命令可用？
   - 确认经济后端插件运行正常

2. **provider 配置**
   ```yaml
   currencies:
     - provider: "vault"    # 必须是小写
       base_cost: 1000
   ```

3. **公式结果为 0 或负数**
   - 检查 `cost_formula` 计算结果
   - `{base_cost}` 变量是否正确传递

4. **OP 绕过**
   - 检查 `op_bypass: false`
   - OP 玩家也可能被绕过扣费

</details>

<details>
<summary><b>Q: 开孔器使用无反应？</b></summary>

**检查顺序**:

1. 是否通过 `/emakigem open` 或 `/emakigem gui open` 打开了**独立开孔 GUI**
2. 是否已把**已定义的装备**放入开孔 GUI 的目标装备槽
3. 是否已把**有效的开孔器物品**放入开孔 GUI 的开孔器槽
4. 装备上是否有**预留插槽**（default_open_slots < slots.size）
5. 开孔器的 `opens_gem_types` 与预留插槽的 `type` 是否匹配
6. 开孔器的 `enabled: true` 是否设置

**快速测试**:
```bash
/emakigem give <你> ruby_attack          # 给一颗宝石
# 手动获取开孔器后，执行 /emakigem open 打开独立开孔 GUI 进行测试
```

</details>

<details>
<summary><b>Q: 升级后属性数值没变？</b></summary>

**可能原因**:

1. **等级定义缺失 stats/eaAttributes**
   - 检查 `levels.<N>` 下是否配置了属性覆盖
   - 如果未配置，会使用基础定义的值（看起来像没变）

2. **属性值确实相同**
   - 可能该等级故意设计为相同数值（仅改变外观）
   - 检查原始定义文件确认

3. **PDC 写入失败**
   - 查看控制台是否有 PDC 相关错误
   - 确认 EmakiAttribute 正常工作

</details>

## 配置与定制

<details>
<summary><b>Q: 如何添加自定义宝石？</b></summary>

1. 在 `plugins/EmakiGem/gems/` 创建新 `.yml` 文件：
   ```yaml
   # plugins/EmakiGem/gems/my_gem.yml
   id: "my_gem"
   display_name: "<gold>我的宝石</gold>"
   gem_type: "attack"
   tier: 1
   item_source: "minecraft:diamond"
   custom_model_data: 1001
   
   stats:
     physical_attack: 10
   ea_attributes:
     physical_attack: 10.0
   ```

2. 执行 `/emakigem reload`
3. 用 `/emakigem give gem my_gem <玩家>` 测试

</details>

<details>
<summary><b>Q: 如何让现有物品支持宝石镶嵌？</b></summary>

1. 在 `plugins/EmakiGem/items/` 创建定义：
   ```yaml
   # plugins/EmakiGem/items/my_sword.yml
   id: "custom_sword"
   match:
     item_sources:
       - "minecraft:diamond_sword"
   slots:
     - index: 0
       type: "attack"
       display_name: "攻击插槽"
   default_open_slots: 1
   allowed_gem_types:
     - "attack"
     - "universal"
   max_same_id: 1
   ```

2. 重载后，所有钻石剑都支持镶嵌

**提示**: 如果只想让特定钻石剑支持（而非全部），使用 `lore_contains` 匹配特殊标记。

</details>

<details>
<summary><b>Q: 如何调整成功率曲线？</b></summary>

编辑 `config.yml` 中的 `inlay_success` 或宝石的升级配置：

```yaml
# 全局镶嵌成功率
inlay_success:
  enabled: true
  default_chance: 100
  rate_formula: "{default_chance} - ({tier} - 1) * 10"

# 升级成功率
upgrade:
  global_success_rates:
    2: 100
    3: 85
    4: 65
    5: 45
    6: 25
```

或在单个宝石定义中覆盖：
```yaml
upgrade:
  success_rates:
    2: 100
    3: 90
    4: 75
```

</details>

<details>
<summary><b>Q: 如何禁用某个功能？</b></summary>

| 功能 | 禁用方法 |
|------|----------|
| **镶嵌成功率** | `inlay_success.enabled: false` |
| **宝石升级** | 在宝石定义中设 `upgrade.enabled: false` |
| **开孔器** | 设对应开孔器的 `enabled: false` |
| **经济系统** | 不安装 Vault 即可（自动跳过货币成本） |
| **属性写入** | 不安装 EmakiAttribute 即可 |
| **GUI** | 无法完全禁用（核心依赖），但可通过模板简化 |

</details>

## 性能与优化

<details>
<summary><b>Q: 大量装备时性能如何？</b></summary>

**EmakiGem 的性能特点**:

- ✅ **轻量级 PDC 读写** - 只在操作时进行
- ✅ **缓存机制** - 定义文件加载一次后缓存
- ✅ **按需渲染** - GUI 只在打开时计算
- ⚠️ **批量操作需注意** - 循环处理大量物品时应分批

**建议**:
- 避免在热代码路径（如 tick 事件）中调用 StateService
- 批量给予物品时使用异步 + 主线程调度
- 定期清理无效的装备定义缓存

</details>

<details>
<summary><b>Q: 内存占用大吗？</b></summary>

**典型内存占用**（估算）：

| 内容 | 占用 |
|------|------|
| 核心服务实例 | ~几 MB |
| 所有宝石定义（~50个） | ~1-2 MB |
| 所有装备定义（~100个） | ~2-3 MB |
| GUI 模板（~5个） | ~500 KB |
| 在线玩家状态缓存 | ~每玩家几十 KB |

**总计**: 通常不超过 **20-30 MB**（不含 JVM 堆开销）

</details>

## 兼容性

<details>
<summary><b>Q: 支持哪些 Minecraft 版本？</b></summary>

**官方支持**: Spigot **1.21.11+**

编译目标为 Java 21 (`--release 21`)，API 基于 Spigot 1.21.11-R0.1-SNAPSHOT。

理论上可在更高版本且继续兼容 Spigot API 的服务端分支上运行，但不保证向下兼容。

</details>

<details>
<summary><b>Q: 能和其他 RPG 插件共存吗？</b></summary>

**已知兼容情况**:

| 插件 | 兼容性 | 说明 |
|------|--------|------|
| MMOItems | ✅ | 作为物品源使用 |
| ItemsAdder | ✅ | 作为物品源使用 |
| NeigeItems | ✅ | 作为物品源使用 |
| CraftEngine | ✅ | 作为物品源使用 |
| Nexo | ✅ | 作为物品源使用 |
| Vault | ✅ | 经济系统集成 |
| PlaceholderAPI | ✅ | 动作文本解析 |
| EmakiAttribute | ✅ | 属性写入集成 |
| 其他 RPG 插件 | ⚠️ | 需测试 PDC 冲突 |

**潜在冲突点**:
- 同样使用 PDC 的插件（需确保 NamespaceKey 不同）
- 修改物品 Meta 的插件（可能与外观操作冲突）

</details>

<details>
<summary><b>Q: 数据迁移怎么办？</b></summary>

**Gem 数据存储方式**: 宝石状态存储在**物品本身的 PDC** 中。

这意味着：
- ✅ 无需数据库迁移
- ✅ 换服只需带走物品
- ✅ 备份存档即备份了所有宝石数据
- ⚠️ 如果更换 NamespaceKey 格式，需要编写迁移脚本

**版本升级时的数据兼容**:
- v1.0.0 的 PDC 格式应保持向后兼容
- 如有不兼容变更会在更新日志中明确说明并提供迁移工具

</details>

## 故障排除速查表

| 症状 | 最可能原因 | 快速修复 |
|------|-----------|----------|
| 启动崩溃 | 缺少 CoreLib | 安装 EmakiCoreLib 3.0.0+ |
| GUI 空白 | 模板文件缺失/损坏 | 重装或重载 |
| 无效装备 | 物品未定义 | 添加 items/*.yml 定义 |
| 镶嵌失败 | 验证未通过 | 检查控制台错误消息 |
| 属性不生效 | Attribute 未安装 | 安装 EmakiAttribute |
| 经济不扣费 | Vault 问题 | 检查 Vault 连接 |
| 开孔器无效 | 类型不匹配 | 检查 opens_gem_types |
| 配置不生效 | 未重载 | `/emakigem reload` |

## 获取帮助

如果以上内容未能解决你的问题：

1. **查看控制台日志** - 通常会有详细的错误堆栈
2. **开启调试模式** - 如有 debug 选项可开启更详细的日志
3. **检查 GitHub Issues** - 搜索是否为已知问题
4. **提交 Issue** - 附上完整的错误日志、配置文件和复现步骤

---

## 返回

- [返回 EmakiGem 首页](./EmakiGem.md)
- [返回项目首页](./Home.md)
