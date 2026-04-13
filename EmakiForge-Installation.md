# EmakiForge 安装指南

本页说明 EmakiForge v3.0.0 的安装、配置和升级流程。

## 安装前提

| 项目     | 要求                                  | 说明                             |
| -------- | ------------------------------------- | -------------------------------- |
| Java     | **21**                                | 编译目标 `--release 21`          |
| 服务端   | Paper **1.21.11+**                    | Spigot API 1.21.11-R0.1-SNAPSHOT |
| 必须前置 | **EmakiCoreLib 3.0.0**               | 硬依赖，必须先安装              |
| 可选前置 | EmakiAttribute, PlaceholderAPI 等     | 见下方可选插件列表               |

> [!NOTE] 重要变更
> 从 v3.0.0 开始，EmakiForge **不再硬依赖 EmakiAttribute**。属性功能改为通过 ReflectivePdcAttributeGateway 软依赖接入。

### 关于依赖关系的说明

```mermaid
graph LR
    CORE["EmakiCoreLib<br/>3.0.0 (必需)"]
    ATTR["EmakiAttribute<br/>3.0.0 (可选)"]
    FORGE["EmakiForge<br/>3.0.0"]

    CORE --> FORGE
    ATTR -.->|"软依赖<br/>(PDC 网关)"| FORGE
```

- **不安装 Attribute 时**：Forge 正常工作，但不支持属性读写
- **安装 Attribute 时**：自动启用 PDC 属性集成，锻造结果可写入属性数据

## 安装步骤

### 方法一：直接安装（推荐）

1. ✅ 确保 `EmakiCoreLib-3.0.0.jar` 已安装且能正常启动
2. （可选）如需属性支持，安装 `EmakiAttribute-3.0.0.jar`
3. 下载 `EmakiForge-3.0.0.jar`
4. 将文件放入服务器的 `plugins/` 目录
5. 启动或重启服务器
6. 确认控制台出现 Forge 启动成功日志

### 方法二：从源码构建

```bash
# 在项目根目录执行（需要 Maven 3.6+ 和 JDK 21）
mvn clean package -pl EmakiForge -am

# 生成的 JAR 文件位置：
# EmakiForge/target/EmakiForge-3.0.0.jar
```

## 首次启动后的文件生成

插件首次启动后会在 `plugins/EmakiForge/` 目录下生成完整的配置体系：

```
plugins/EmakiForge/
├── config.yml                     # 主配置文件
│   ├── language                   # 语言设置
│   ├── release_default_data       # 是否释放默认数据
│   ├── quality                    # 品质系统配置
│   │   ├── tiers                  # 品质等级定义
│   │   └── guarantee              # 保底机制
│   ├── number_format              # 数值格式化设置
│   ├── permission                 # 权限配置
│   └── condition                  # 条件系统配置
│
├── recipes/                       # 锻造配方目录（Replace 模型）
│   ├── weapon_physical.yml       # 物理武器配方
│   ├── weapon_spell.yml          # 法术武器配方
│   ├── armor_guard.yml           # 防具配方
│   └── ...                       # （共 6 个默认配方）
│
├── materials/                     # 材料定义目录
│   └── default_materials.yml    # 默认材料库
│
├── gui/
│   ├── forge_gui.yml             # 主锻造界面模板
│   ├── recipe_book_gui.yml       # 配方图鉴界面模板
│   └── editor_gui.yml            # 配方编辑器界面模板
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

# 品质系统配置
quality:
  tiers:                          # 6 个品质等级
    - id:粗糙
      display_name: "<white>粗糙</white>"
      color: GRAY
      weight: 30
      attribute_multiplier: 0.7
      lore_prefix: "[粗糙]"
    - id:普通
      display_name: "<gray>普通</gray>"
      color: WHITE
      weight: 25
      attribute_multiplier: 0.85
      lore_prefix: "[普通]"
    - id:优良
      display_name: "<green>优良</green>"
      color: GREEN
      weight: 20
      attribute_multiplier: 1.0
      lore_prefix: "[优良]"
    - id:精良
      display_name: "<aqua>精良</aqua>"
      color: AQUA
      weight: 15
      attribute_multiplier: 1.15
      lore_prefix: "[精良]"
    - id:完美
      display_name: "<light_purple>完美</light_purple>"
      color: LIGHT_PURPLE
      weight: 8
      attribute_multiplier: 1.35
      lore_prefix: "[完美]"
    - id:无暇
      display_name: "<gold>无暇</gold>"
      color: GOLD
      weight: 2
      attribute_multiplier: 1.6
      lore_prefix: "[无瑕]"

  guarantee:                      # 保底机制
    enabled: true                # 是否启用保底
    threshold: 60               # 连续多少次触发
    minimum: 无暇              # 保底最低品质

# 数值格式化
number_format:
  decimal_places: 2            # 小数位数
  use_thousands_separator: true  # 是否使用千分位分隔符

# 权限配置
permission:
  use_command: emakiforge.use    # 使用命令权限
  admin_command: emakiforge.admin  # 管理员命令权限
  bypass_condition: emakiforge.bypass.condition  # 绕过条件检查

# 条件系统配置
condition:
  enabled: true                 # 是否启用条件检查
  debug: false                  # 条件调试模式
```

## 安装成功的判断标准

✅ **控制台输出**：

```
[EmakiForge] ╔══════════════════════════════════════╗
[EmakiForge] ║  ______  __    __  ______  __  __    ║
[EmakiForge] ...
[EmakiForge] ╚══════════════════════════════════════╝
[EmakiForge] §a[INFO] 品质系统初始化完成
[EmakiForge] §a[INFO] GUI 模板加载完成
[EmakiForge] §a[INFO] 配方系统就绪
[EmakiForge] §a[INFO] EmakiForge 插件启动完成
```

✅ **命令测试**：

```bash
/emakiforge help        # 显示帮助信息
/emakiforge open        # 打开锻造界面（或 /eforge, /ef）
```

✅ **功能验证**：

- 玩家能打开锻造 GUI 界面
- 放入材料和基础装备后能看到预览信息
- 配方图鉴能正常打开并显示已解锁的配方
- 控制台无错误日志

## 可选插件的影响与配置

### 📊 EmakiAttribute（推荐）

- **版本要求**：3.0.0+
- **作用**：
  - 锻造结果可写入属性数据到物品 PDC
  - 品质加成可影响属性数值
  - 支持 PDC 属性读取作为锻造前置条件

**软依赖**，未安装时自动禁用属性相关功能。

详见 [PDC 属性网关文档](./EmakiForge-PDC-Gateway.md)

### 📊 PlaceholderAPI

- **最低版本**：2.12.2
- **作用**：
  - 在条件表达式中解析 `%player_name%` 等占位符
  - 在动作文本中使用外部变量

### 🎒 物品源扩展插件

以下插件可以扩展 Forge 的材料识别能力：

| 插件           | 标识符前缀       | 用途             | 状态   |
| -------------- | ---------------- | ---------------- | ------ |
| MMOItems       | `mmoi:`          | MMOItems 物品    | ✅ 内置 |
| ItemsAdder     | `ia:` / `ia-no:` | ItemsAdder 物品  | ✅ 内置 |
| Nexo           | `nexo:`          | Nexo 物品        | ✅ 内置 |
| NeigeItems     | `ni:`            | NeigeItems 物品  | ✅ 内置 |
| CraftEngine    | `ce:`            | CraftEngine 物品 | ✅ 内置 |

所有物品源均通过 CoreLib 的 ItemSourceRegistry 提供。

## 升级指南

### 从 v2.x 升级到 v3.0.0

#### ⚠️ 重要变更

1. **Spigot API 升级**
   - 旧版：1.21
   - 新版：**1.21.11-R0.1-SNAPSHOT**

2. **Adventure API 集成**
   - 所有文本渲染改用 Adventure API
   - 配置中的颜色代码需使用 MiniMessage 格式

3. **依赖关系调整**
   - ❌ 移除对 EmakiAttribute 的硬依赖
   - ✅ 改为软依赖（ReflectivePdcAttributeGateway）

4. **品质系统重构**
   - 新增 6 级品质体系（粗糙 → 普通 → 优良 → 精良 → 完美 → 无暇）
   - 新增保底机制（连续 60 次必出无暇）
   - 新增品质 Lore 显示前缀

5. **配方模型重构**
   - 采用 Replace 模型统一配方定义
   - 移除旧版部分字段格式
   - 新增品质权重配置

6. **GUI 系统增强**
   - 新增配方编辑器 GUI
   - 图鉴系统完善
   - 预览信息增强

#### 📋 升级步骤

1. **备份数据**
   ```bash
   cp -r plugins/EmakiForge plugins/EmakiForge_backup_v2
   ```

2. **确保 CoreLib 已升级**
   - 先升级 EmakiCoreLib 到 3.0.0
   - （可选）升级 EmakiAttribute 到 3.0.0

3. **替换 JAR 文件**
   - 删除旧的 `EmakiForge-*.jar`
   - 放入新的 `EmakiForge-3.0.0.jar`

4. **启动服务器**
   - 观察迁移日志
   - 检查配置文件是否自动更新
   - 确认默认数据是否重新释放

5. **重载配置**
   ```bash
   /emakiforge reload
   ```

6. **验证功能**
   - 测试锻造流程是否正常
   - 检查品质系统是否工作
   - 验证 GUI 界面是否正常显示
   - 测试配方编辑器功能

7. **清理旧数据**（确认无误后）

#### 🔧 配置迁移注意事项

如果你自定义了以下内容，升级后需要检查或手动迁移：

- **`config.yml`** - 新增 quality、guarantee 等字段
- **配方文件** - 格式从旧版转为 Replace 模型
- **GUI 模板** - 可能需要适配新的事件类型
- **品质配置** - 如果自定义过品质，需要对比新格式

#### 🔄 自动迁移说明

插件会尝试自动执行以下迁移：

1. 配置文件版本号更新
2. 默认数据释放（如果 `release_default_data: true`）
3. 旧格式兼容层处理（有限支持）

> [!WARNING] 建议
> 对于生产环境，强烈建议**备份后全新安装**，然后手动将自定义配置移植到新格式。自动迁移可能无法覆盖所有边缘情况。

## 常见问题排查

<details>
<summary><b>Q: 启动时报错 "Plugin EmakiForge requires plugin EmakiCoreLib"？</b></summary>

检查步骤：
1. 确认 `plugins/EmakiCoreLib-3.0.0.jar` 存在
2. 确认 CoreLib 已在控制台显示启动成功
3. 确保两个插件都在 `plugins/` 目录下

</details>

<details>
<summary><b>Q: 锻造时不显示品质？</b></summary>

可能原因：

1. **品质系统未启用**
   ```yaml
   # config.yml
   quality:
     enabled: true
   ```

2. **配方中未配置品质**
   - 检查配方 YAML 文件是否有 `quality` 字段
   - 参考 [配方文档](./EmakiForge-Recipes.md)

3. **预览未刷新**
   - 关闭 GUI 后重新打开

</details>

<details>
<summary><b>Q: 保底机制不生效？</b></summary>

确认配置：

```yaml
quality:
  guarantee:
    enabled: true         # 必须开启
    threshold: 60         # 连续次数阈值
    minimum: 无暇         # 最低品质
```

检查玩家数据中的连续计数器是否正确累积。

</details>

<details>
<summary><b>Q: 安装了 Attribute 但锻造不写属性？</b></summary>

排查步骤：

1. 确认 EmakiAttribute 3.0.0+ 已正常启动
2. 检查 Forge 控制台日志是否有 PDC 网关初始化信息
3. 开启调试模式观察详细流程：
   ```yaml
   # config.yml
   debug: true
   ```
4. 确认配方中配置了属性写入规则

</details>

<details>
<summary><b>Q: 自定义材料无法识别？</b></summary>

检查事项：

1. **物品源标识符格式**：
   ```yaml
   # 正确格式
   material: mmoi:MY_ITEM_ID
   material: minecraft:diamond
   ```

2. **物品源插件是否安装**：
   - 如果使用 MMOItems 物品，需安装 MMOItems 插件
   - 如果使用原版物品，使用 `minecraft:` 前缀

3. **控制台校验日志**：
   - 查看 Forge 启动时的物品源桥接报告

</details>

---

## 下一步

安装完成后，你可以继续：

- [了解品质系统](./EmakiForge-Quality-System.md)
- [配置锻造配方](./EmakiForge-Recipes.md)
- [定制 GUI 界面](./EmakiForge-GUI-System.md)
- [查看命令与权限](./EmakiForge-Commands-and-Permissions.md)
- [了解 PDC 属性网关](./EmakiForge-PDC-Gateway.md)
