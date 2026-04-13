# EmakiStrengthen 安装指南

本页说明 EmakiStrengthen v3.0.0 的安装、配置和升级流程。

## 安装前提

| 项目     | 要求                                  | 说明                             |
| -------- | ------------------------------------- | -------------------------------- |
| Java     | **21**                                | 编译目标 `--release 21`          |
| 服务端   | Paper **1.21.11+**                    | Spigot API 1.21.11-R0.1-SNAPSHOT |
| 必须前置 | **EmakiCoreLib 3.0.0**               | 硬依赖，必须先安装              |
| 可选前置 | EmakiAttribute, EmakiForge, PAPI 等   | 见下方可选插件列表               |

> [!NOTE] 重要变更
> 从 v3.0.0 开始，EmakiStrengthen **不再硬依赖 EmakiAttribute 和 EmakiForge**。所有属性功能改为通过 ReflectivePdcAttributeGateway 软依赖接入。

### 关于依赖关系的说明

```mermaid
graph LR
    CORE["EmakiCoreLib<br/>3.0.0 (必需)"]
    ATTR["EmakiAttribute<br/>3.0.0 (可选)"]
    FORGE["EmakiForge<br/>3.0.0 (可选)"]
    STRONG["EmakiStrengthen<br/>3.0.0"]

    CORE --> STRONG
    ATTR -.->|"软依赖<br/>(PDC 网关)"| STRONG
    FORGE -.->|"软依赖<br/>(层叠加)"| STRONG
```

#### 最小化安装（仅 CoreLib + Strengthen）

- ✅ Strengthen 完全独立工作
- ✅ 强化系统正常运作（等级、成功率、材料等）
- ❌ 不支持属性读写（无 PDC 集成）
- ❌ 无法读取/写入装备的属性数据

#### 完整安装（CoreLib + Attribute + Forge + Strengthen）

- ✅ 全功能支持
- ✅ 强化时可读写装备属性
- ✅ 与锻造层完美叠加
- ✅ 属性加成自动计算

### 建议安装顺序

如果你只使用 Strengthen：

```bash
1. 安装 EmakiCoreLib-3.0.0.jar
2. 安装 EmakiStrengthen-3.0.0.jar
```

如果整套一起使用，建议按以下顺序：

```bash
1. EmakiCoreLib-3.0.0.jar        # 基础库（最先启动）
2. EmakiAttribute-3.0.0.jar      # 属性系统
3. EmakiForge-3.0.0.jar          # 锻造系统
4. EmakiStrengthen-3.0.0.jar     # 强化系统（最后启动）
```

> [!TIP] 提示
> 按顺序安装有助于在首次启动时快速定位问题来源。

## 安装步骤

### 方法一：直接安装（推荐）

1. ✅ 确保 `EmakiCoreLib-3.0.0.jar` 已安装且能正常启动
2. （可选）如需属性支持，安装 `EmakiAttribute-3.0.0.jar`
3. （可选）如需与锻造系统配合，安装 `EmakiForge-3.0.0.jar`
4. 下载 `EmakiStrengthen-3.0.0.jar`
5. 将文件放入服务器的 `plugins/` 目录
6. 启动或重启服务器
7. 确认控制台出现 Strengthen 启动成功日志

### 方法二：从源码构建

```bash
# 在项目根目录执行（需要 Maven 3.6+ 和 JDK 21）
mvn clean package -pl EmakiStrengthen -am

# 生成的 JAR 文件位置：
# EmakiStrengthen/target/EmakiStrengthen-3.0.0.jar
```

## 首次启动后的文件生成

插件首次启动后会在 `plugins/EmakiStrengthen/` 目录下生成完整的配置体系：

```
plugins/EmakiStrengthen/
├── config.yml                     # 主配置文件
│   ├── language                   # 语言设置
│   ├── release_default_data       # 是否释放默认数据
│   ├── global_max_level          # 全局强化上限
│   ├── default_success_rate      # 默认成功率配置
│   │   ├── base                  # 基础成功率
│   │   ├── decay_per_level       # 每级递减率
│   │   └── minimum              # 最低成功率
│   ├── default_failure_penalty    # 默认失败惩罚配置
│   ├── protection                 # 保护机制配置
│   │   ├── enabled               # 是否启用
│   │   ├── item                  # 保护物品
│   │   ├── cost                  # 消耗数量
│   │   ├── condition             # 触发条件
│   │   └── threshold            # 等级阈值
│   ├── number_format              # 数值格式化设置
│   ├── permission                 # 权限配置
│   └── condition                  # 条件系统配置
│
├── recipes/                       # 强化配方目录
│   ├── weapon_physical.yml       # 物理武器强化配方
│   ├── weapon_spell.yml          # 法术武器强化配方
│   ├── weapon_projectile.yml     # 投射物武器强化配方
│   ├── armor_guard.yml           # 防具强化配方
│   ├── offhand_focus.yml         # 副手物品强化配方
│   └── generic_visual.yml        # 通用视觉类配方
│
├── gui/
│   └── strengthen_gui.yml        # 强化界面模板
│
├── lang/
│   └── zh_CN.yml                 # 中文语言包
│
└── data/                          # 运行时数据
    └── players/                  # 玩家数据存储
```

### config.yml 核心配置项

```yaml
# 配置版本号（自动管理，请勿修改）
config_version: "3.0.0"

# 语言设置
language: zh_CN

# 是否释放默认示例数据（配方、GUI、材料等）
release_default_data: true

# 全局强化等级上限（可被单个配方覆盖）
global_max_level: 20

# 默认成功率公式
default_success_rate:
  base: 100                      # 基础成功率（%）
  decay_per_level: 5             # 每级递减率（%）
  minimum: 5                     # 最低成功率保底（%）

# 默认失败惩罚模式
default_failure_penalty:
  mode: level_downgrade         # 失败模式：降级/销毁/重置
  amount: 1                     # 降级数（降级模式下有效）
  destroy_chance: 0.0           # 销毁概率（0-1，仅销毁模式）

# 保护机制配置
protection:
  enabled: true                 # 是否启用保护机制
  item: "minecraft:nether_star" # 保护物品标识符
  cost: 1                       # 消耗数量
  condition: "above_level"      # 触发条件类型
  threshold: 10                 # 条件阈值（等级 > 10 时触发）

# 数值格式化
number_format:
  decimal_places: 0             # 小数位数（整数显示）
  use_thousands_separator: true  # 使用千分位分隔符

# 权限配置
permission:
  use_command: emakistrengthen.use      # 使用命令权限
  admin_command: emakistrengthen.admin   # 管理员命令权限
  bypass_condition: emakistrengthen.bypass.condition  # 绕过条件检查

# 条件系统配置
condition:
  enabled: true                 # 是否启用条件检查
  debug: false                  # 条件调试模式
```

## 安装成功的判断标准

✅ **控制台输出**：

```
[EmakiStrengthen] ╔══════════════════════════════════════╗
[EmakiStrengthen] ║  ______  __    __  ______  __  __    ║
[EmakiStrengthen] ...
[EmakiStrengthen] ╚══════════════════════════════════════╝
[EmakiStrengthen] §a[INFO] 成功率引擎初始化完成
[EmakiStrengthen] §a[INFO] 配方系统就绪
[EmakiStrengthen] §a[INFO] GUI 模板加载完成
[EmakiStrengthen] §a[INFO] EmakiStrengthen 插件启动完成
```

✅ **命令测试**：

```bash
/emakistrengthen help          # 显示帮助信息
/emakistrengthen open          # 打开强化界面（或 /estrengthen, /es）
```

✅ **功能验证**：

- 玩家能打开强化 GUI 界面
- 放入待强化装备和材料后能看到预览信息
- 预览显示正确的成功率和属性加成
- 点击确认能正常执行强化操作
- 控制台无错误日志

## 可选插件的影响与配置

### 📊 EmakiAttribute（推荐用于属性集成）

- **版本要求**：3.0.0+
- **作用**：
  - 强化结果可写入属性增量到物品 PDC
  - 读取装备现有属性作为基础进行叠加计算
  - 支持属性 ID 映射和数值转换

**软依赖**，未安装时：
- ✅ 强化系统正常工作（等级、材料、成功率等）
- ❌ 不支持属性数据的读写
- ❌ 配方中的属性加成字段将被忽略

详见 [PDC 属性网关文档](./EmakiStrengthen-PDC-Gateway.md)

### 🔨 EmakiForge（推荐用于层叠加）

- **版本要求**：3.0.0+
- **作用**：
  - 锻造后的装备可以继续强化
  - `forge` 层和 `strengthen` 层互不冲突
  - 保持完整的装备成长线

**软依赖**，未安装时：
- ✅ Strengthen 正常工作
- ❌ 无法识别锻造层的特殊处理逻辑

### 📊 PlaceholderAPI

- **最低版本**：2.12.2
- **作用**：
  - 在条件表达式中解析 `%player_name%` 等占位符
  - 在动作文本中使用外部变量

> [!NOTE] 当前状态
> v3.0.0 版本暂未提供独立的 Strengthen 占位符扩展。保留 PAPI 软依赖主要是为了与其他模块保持一致的运行环境，以及为未来可能的占位符支持预留接口。

## 升级指南

### 从 v2.x 升级到 v3.0.0

#### ⚠️ 重要变更

1. **Spigot API 升级**
   - 旧版：1.21
   - 新版：**1.21.11-R0.1-SNAPSHOT**

2. **Adventure API 集成**
   - 所有文本渲染改用 Adventure API
   - 配置中的颜色代码需使用 MiniMessage 格式

3. **依赖关系重大调整**
   - ❌ 移除对 EmakiAttribute 的硬依赖
   - ❌ 移除对 EmakiForge 的硬依赖
   - ✅ 均改为软依赖（ReflectivePdcAttributeGateway）

4. **成功率公式增强**
   - 新增更灵活的配置选项
   - 支持 per-level 自定义衰减曲线
   - 最低保底机制完善

5. **保护机制完善**
   - 新增条件触发模式（如 above_level）
   - 更灵活的保护物品配置
   - 消耗时机优化（判定失败后才消耗）

6. **公开 API 接口**
   - 新增 Bukkit Service 注册的 EmakiStrengthenApi
   - 支持编程式强化操作
   - 提供事件钩子供其他插件监听

7. **移除旧版 skill_* 属性**
   - 统一使用标准属性 ID（physical_attack, spell_attack 等）
   - offhand_focus 配方已更新为新属性

#### 📋 升级步骤

1. **备份数据**
   ```bash
   cp -r plugins/EmakiStrengthen plugins/EmakiStrengthen_backup_v2
   ```

2. **确保 CoreLib 已升级**
   - 先升级 EmakiCoreLib 到 3.0.0
   - （可选）升级 EmakiAttribute 到 3.0.0
   - （可选）升级 EmakiForge 到 3.0.0

3. **替换 JAR 文件**
   - 删除旧的 `EmakiStrengthen-*.jar`
   - 放入新的 `EmakiStrengthen-3.0.0.jar`

4. **启动服务器**
   - 观察迁移日志
   - 检查配置文件是否自动更新
   - 确认默认数据是否重新释放

5. **重载配置**
   ```bash
   /emakistrengthen reload
   ```

6. **验证功能**
   - 测试强化流程是否正常
   - 检查成功率计算是否正确
   - 验证保护机制是否工作
   - 测试 GUI 界面是否正常显示
   - （如安装了 Attribute）验证属性读写是否正常

7. **刷新在线玩家数据**
   ```bash
   /emakistrengthen refresh
   ```
   > 这会自动刷新所有在线玩家背包中装备的强化层数据

8. **清理旧数据**（确认无误后）

#### 🔧 配置迁移注意事项

如果你自定义了以下内容，升级后需要检查或手动迁移：

- **`config.yml`** - 新增 protection.condition、protection.threshold 等字段
- **成功率配置** - 格式可能变化，建议对比新格式
- **配方文件** - 移除了部分旧版字段，新增了属性集成相关字段
- **offhand_focus 配方** - 已更新属性 ID，不再使用 skill_*

#### 🔄 自动迁移说明

插件会尝试自动执行以下迁移：

1. 配置文件版本号更新
2. 默认数据释放（如果 `release_default_data: true`）
3. 旧格式兼容层处理（有限支持）
4. 在线玩家数据刷新（如果检测到旧格式数据）

> [!WARNING] 建议
> 对于生产环境，强烈建议**备份后全新安装**，然后手动将自定义配置移植到新格式。特别是涉及玩家已有强化装备的情况，务必先备份玩家数据。

## 常见问题排查

<details>
<summary><b>Q: 启动时报错 "Plugin EmakiStrengthen requires plugin EmakiCoreLib"？</b></summary>

检查步骤：
1. 确认 `plugins/EmakiCoreLib-3.0.0.jar` 存在
2. 确认 CoreLib 已在控制台显示启动成功
3. 确保两个插件都在 `plugins/` 目录下（不在子目录）

</details>

<details>
<summary><b>Q: 强化不生效，成功率始终是 100%？</b></summary>

可能原因：

1. **成功率配置未加载**
   ```yaml
   # config.yml
   default_success_rate:
     base: 100
     decay_per_level: 5
     minimum: 5
   ```

2. **配方覆盖了全局配置**
   - 检查配方 YAML 文件是否有独立的 success_rate 字段
   - 参考 [配方文档](./EmakiStrengthen-Recipes.md)

3. **调试模式观察**：
   ```bash
   /emakistrengthen debug on
   ```

</details>

<details>
<summary><b>Q: 保护道具不消耗或无效？</b></summary>

排查步骤：

1. **保护机制是否启用**：
   ```yaml
   # config.yml
   protection:
     enabled: true
   ```

2. **条件是否满足**：
   ```yaml
   protection:
     condition: "above_level"   # 仅在等级 > threshold 时才需要
     threshold: 10             # 例如等级 > 10 时才需要保护道具
   ```

3. **物品标识符是否正确**：
   ```yaml
   protection:
     item: "minecraft:nether_star"  # 必须使用完整标识符
   ```

4. **消耗时机**：保护道具只在**判定失败后**才消耗，不是放入时就消耗

</details>

<details>
<summary><b>Q: 安装了 Attribute 但强化不写属性？</b></summary>

排查步骤：

1. 确认 EmakiAttribute 3.0.0+ 已正常启动
2. 检查 Strengthen 控制台日志是否有 PDC 网关初始化信息
3. 开启调试模式观察详细流程：
   ```yaml
   # config.yml
   debug: true
   ```
4. 确认配方中配置了属性写入规则（attribute_additions 字段）
5. 检查属性 ID 是否正确（不要使用已移除的 skill_* 属性）

</details>

<details>
<summary><b>Q: 锻造后的装备无法强化？</b></summary>

可能原因：

1. **Forge 未安装或版本过低**
   - 需要 EmakiForge 3.0.0+ 才能识别锻造层
   - 如果只安装了 Attribute 而没有 Forge，可能无法识别某些特殊标记

2. **配方匹配规则过严**
   - 检查配方的 match_rules 是否排除了锻造过的装备
   - 参考 [配方文档](./EmakiStrengthen-Recipes.md) 的匹配规则章节

3. **物品源识别问题**
   - 确认 Forge 生成的物品源标识符在 Strengthen 中被正确识别

</details>

<details>
<summary><b>Q: 如何添加自定义强化配方？</b></summary>

基本步骤：

1. 在 `recipes/` 目录创建新的 `.yml` 文件
2. 参考默认配方格式定义：
   ```yaml
   id: my_custom_recipe
   name: "我的自定义配方"
   
   match_rules:                    # 匹配规则
     slots:
       - HAND
     sources:
       - minecraft
   
   max_level: 15                   # 最大等级
   
   success_rate:                   # 成功率（可选，覆盖全局配置）
     base: 90
     decay_per_level: 6
     minimum: 10
   
   materials:                      # 材料需求
     - material: "minecraft:diamond"
       amount: 5
   
   attribute_additions:            # 属性加成（需要 Attribute）
     physical_attack:
       per_level: 10
       value_kind: FLAT
   ```
3. 执行 `/emakistrengthen reload`
4. 测试新配方是否正常工作

详见 [配方文档](./EmakiStrengthen-Recipes.md)

</details>

---

## 下一步

安装完成后，你可以继续：

- [了解强化系统](./EmakiStrengthen-Strengthening-System.md)
- [配置强化配方](./EmakiStrengthen-Recipes.md)
- [了解强化流程](./EmakiStrengthen-Workflow.md)
- [查看命令与权限](./EmakiStrengthen-Commands-and-Permissions.md)
- [了解 PDC 属性网关](./EmakiStrengthen-PDC-Gateway.md)
- [查看 API 文档](./EmakiStrengthen-API.md)
