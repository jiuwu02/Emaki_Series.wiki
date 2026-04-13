# EmakiCoreLib 安装指南

本页说明 EmakiCoreLib v3.0.0 的安装、配置和升级流程。

## 安装前提

| 项目     | 要求                                  | 说明                             |
| -------- | ------------------------------------- | -------------------------------- |
| Java     | **21**                                | 编译目标 `--release 21`          |
| 服务端   | Paper **1.21.11+**                    | Spigot API 1.21.11-R0.1-SNAPSHOT |
| 必需前置 | 无                                    | CoreLib 是基础库，无其他依赖     |
| 可选前置 | Vault、CoinsEngine、PlaceholderAPI 等 | 见下方可选插件列表               |

## 安装步骤

### 方法一：直接安装（推荐）

1. 下载 `EmakiCoreLib-3.0.0.jar`
2. 将文件放入服务器的 `plugins/` 目录
3. 启动或重启服务器
4. 确认控制台出现 CoreLib 启动成功日志

### 方法二：从源码构建

如果你需要从源码构建：

```bash
# 克隆项目
git clone https://github.com/jiuwu02/Emaki_Series.git
cd Emaki_Series

# 构建（需要 Maven 3.6+ 和 JDK 21）
mvn clean package -pl EmakiCoreLib -am

# 生成的 JAR 文件位置：
# EmakiCoreLib/target/EmakiCoreLib-3.0.0.jar
```

## 首次启动后的文件生成

插件首次启动后会在 `plugins/EmakiCoreLib/` 目录下生成：

```
plugins/EmakiCoreLib/
├── config.yml          # 主配置文件
└── lang/
    └── zh_CN.yml       # 中文语言包（默认）
```

### config.yml 结构说明

```yaml
# 配置文件版本号（自动管理，请勿手动修改）
config_version: "3.0.0"

# 文本显示配置
text:
  # 默认消息前缀（支持 MiniMessage 富文本格式）
  default_prefix: "<gray>[<gold>Emaki CoreLib</gold>]</gray>"

# 物品源系统配置
item_source:
  # 是否允许第三方插件注册自定义物品源
  allow_custom_registry: true

# GUI 系统默认配置
gui:
  default_sound:
    sound: "ui.button.click"    # 默认点击音效
    volume: 1.0                  # 音量
    pitch: 1.0                   # 音调

# 动作系统配置
action:
  debug: false                  # 调试模式开关
  templates:                    # 动作模板定义区域
    # 示例模板（取消注释以启用）
    # forge_success_common:
    #   - 'sendmessage text="<green>成功获得 %forge_result_item_name%</green>"'
    #   - '@delay=10t playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2'
```

## 安装成功的判断标准

✅ **控制台输出**：

```
[EmakiCoreLib] §a====================================
[EmakiCoreLib] §a  ______  __    __  ______  __  __
[EmakiCoreLib] ...
[EmakiCoreLib] §a====================================
[EmakiCoreLib] §a[INFO] CoreLib 插件启动完成
```

✅ **文件检查**：
- `plugins/EmakiCoreLib/config.yml` 存在且可读
- `plugins/EmakiCoreLib/lang/zh_CN.yml` 存在

✅ **依赖检测**：
- 其他 Emaki 插件能正常加载并检测到 CoreLib 服务

## 可选插件的影响与配置

### 💰 经济系统插件

#### Vault（推荐）

- **最低版本**：1.7
- **作用**：为动作系统的经济类动作提供统一后端
- **支持动作**：`givemoney`, `takemoney`, `setmoney`

**无需额外配置**，安装后自动检测。

#### CoinsEngine

- **最低版本**：2.7.0
- **作用**：提供多货币支持（主货币 + 自定义货币）
- **特性**：支持不同货币类型的独立操作

### 📊 占位符插件

#### PlaceholderAPI

- **最低版本**：2.12.2
- **作用**：在动作文本中解析 `%player_name%` 等外部占位符
- **集成方式**：自动注册 CoreLib 内置占位符

### 🎒 物品源扩展插件

以下插件可以扩展 CoreLib 的物品识别能力：

| 插件           | 标识符前缀       | 用途             | 状态   |
| -------------- | ---------------- | ---------------- | ------ |
| MMOItems       | `mmoi:`          | MMOItems 物品    | ✅ 内置 |
| ItemsAdder     | `ia:` / `ia-no:` | ItemsAdder 物品  | ✅ 内置 |
| Nexo           | `nexo:`          | Nexo 物品        | ✅ 内置 |
| NeigeItems     | `ni:`            | NeigeItems 物品  | ✅ 内置 |
| CraftEngine    | `ce:`            | CraftEngine 物品 | ✅ 内置 |

> [!TIP] 提示
> 所有物品源插件均为**可选**。即使不安装任何外部插件，CoreLib 也支持原版 Minecraft 物品（`minecraft:` 前缀）。

## 升级指南

### 从 v2.x 升级到 v3.0.0

#### ⚠️ 重要变更

1. **Spigot API 升级**
   - 旧版：1.21
   - 新版：**1.21.11-R0.1-SNAPSHOT**
   - 影响：需要 Paper 1.21.11+ 服务端

2. **Adventure API 集成**
   - 所有文本渲染改用 Adventure API
   - 配置中的颜色代码需使用 MiniMessage 格式

3. **物品源系统重构**
   - 新增 4 种物品源支持（ItemsAdder, Nexo, NeigeItems, CraftEngine）
   - 移除部分旧版别名兼容层

#### 📋 升级步骤

1. **备份数据**
   ```bash
   # 备份整个 EmakiCoreLib 目录
   cp -r plugins/EmakiCoreLib plugins/EmakiCoreLib_backup_v2
   ```

2. **替换 JAR 文件**
   - 删除旧的 `EmakiCoreLib-*.jar`
   - 放入新的 `EmakiCoreLib-3.0.0.jar`

3. **启动服务器**
   - 观察控制台是否有迁移日志
   - 检查配置文件是否自动更新版本号

4. **验证功能**
   - 测试动作模板是否正常工作
   - 检查 GUI 界面是否正常显示
   - 验证物品源是否正常识别

5. **清理旧数据**（确认无误后）
   ```bash
   rm -rf plugins/EmakiCoreLib_backup_v2
   ```

### 版本兼容性矩阵

| 当前版本 | 可升级至 | 注意事项                     |
| -------- | -------- | ---------------------------- |
| 2.x      | 3.0.0    | 需备份配置，可能有破坏性变更 |
| 3.0.0    | 3.0.x    | 小版本升级通常向后兼容       |

## 常见问题排查

<details>
<summary><b>Q: 启动时报错 "Unsupported class version number 65.0"？</b></summary>

这表示你的 Java 版本低于 21。请升级到 **JDK 21 或更高版本**。

```bash
java -version
# 应该显示：openjdk version "21.x.x"
```

</details>

<details>
<summary><b>Q: 上层插件报错 "Plugin EmakiXXX requires plugin EmakiCoreLib"？</b></summary>

可能原因：
1. CoreLib JAR 文件未放入 `plugins/` 目录
2. CoreLib 加载失败（查看控制台错误日志）
3. 文件名被修改（保持原名 `EmakiCoreLib-3.0.0.jar`）

</details>

<details>
<summary><b>Q: 安装了 Vault 但经济动作不生效？</b></summary>

检查步骤：
1. 确认 Vault 插件已正常启动
2. 确认已有一个经济后端插件（如 EssentialsX）
3. 在 CoreLib 配置中开启调试模式观察日志

```yaml
action:
  debug: true
```

</details>

<details>
<summary><b>Q: 如何添加自定义物品源？</b></summary>

确保 `config.yml` 中已启用自定义注册表：

```yaml
item_source:
  allow_custom_registry: true
```

然后通过 CoreLib API 或其他插件的集成代码注册自定义物品源。

详见 [物品源文档](./EmakiCoreLib-Item-Sources.md)

</details>

---

## 下一步

安装完成后，你可以继续：

- [配置动作系统](./EmakiCoreLib-Action-System.md)
- [设置 GUI 模板](./EmakiCoreLib-GUI-System.md)
- [了解物品源](./EmakiCoreLib-Item-Sources.md)
- [安装其他 Emaki 模块](./Getting-Started.md)
