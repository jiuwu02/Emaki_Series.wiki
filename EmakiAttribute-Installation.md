# EmakiAttribute 安装指南

本页说明 EmakiAttribute v3.0.0 的安装、配置和升级流程。

## 安装前提

| 项目     | 要求                                  | 说明                             |
| -------- | ------------------------------------- | -------------------------------- |
| Java     | **21**                                | 编译目标 `--release 21`          |
| 服务端   | Paper **1.21.11+**                    | Spigot API 1.21.11-R0.1-SNAPSHOT |
| 必须前置 | **EmakiCoreLib 3.0.0**               | 硬依赖，必须先安装              |
| 可选前置 | MythicMobs, PlaceholderAPI, MMOItems  | 见下方可选插件列表               |

> [!WARNING] 重要
> EmakiAttribute **必须**在 EmakiCoreLib 之后安装。若 CoreLib 未加载，此插件将无法启动。

## 安装步骤

### 方法一：直接安装（推荐）

1. ✅ 确保 `EmakiCoreLib-3.0.0.jar` 已安装且能正常启动
2. 下载 `EmakiAttribute-3.0.0.jar`
3. 将文件放入服务器的 `plugins/` 目录
4. 启动或重启服务器
5. 确认控制台出现 Attribute 启动成功日志

### 方法二：从源码构建

```bash
# 在项目根目录执行（需要 Maven 3.6+ 和 JDK 21）
mvn clean package -pl EmakiAttribute -am

# 生成的 JAR 文件位置：
# EmakiAttribute/target/EmakiAttribute-3.0.0.jar
```

## 首次启动后的文件生成

插件首次启动后会在 `plugins/EmakiAttribute/` 目录下生成完整的配置体系：

```
plugins/EmakiAttribute/
├── config.yml                     # 主配置文件（伤害引擎、调试模式等）
├── attribute_balance.yml          # 属性平衡参数
│
├── attributes/                    # 属性定义目录（43+ 个 YAML 文件）
│   ├── physical_attack.yml       # 物理攻击
│   ├── physical_defense.yml      # 物理防御
│   ├── physical_crit_rate.yml    # 暴击率
│   ├── spell_attack.yml          # 法术攻击
│   ├── spell_defense.yml         # 法术防御
│   ├── health.yml                # 生命值
│   ├── mana.yml                  # 法力值
│   └── ...                       # （共 43+ 个属性定义）
│
├── damage_types/                  # 伤害类型定义
│   ├── physical.yml             # 物理伤害类型
│   ├── projectile.yml           # 投射物伤害类型
│   └── spell.yml                # 法术伤害类型
│
├── conditions/                    # 条件规则配置
│   ├── default_bind.yml         # 绑定条件
│   ├── default_equipment_level.yml  # 装备等级条件
│   ├── forge.yml                # 锻造前置条件
│   └── strengthen.yml           # 强化前置条件
│
├── lore_formats/                  # Lore 显示格式模板
│   ├── default_flat.yml         # 固定值格式
│   ├── default_percent.yml      # 百分比格式
│   └── default_regen.yml        # 恢复类格式
│
├── profiles/                      # 默认属性组
│   └── global.yml               # 全局默认配置
│
└── lang/
    └── zh_CN.yml                 # 中文语言包
```

### config.yml 核心配置项

```yaml
# 配置版本号（自动管理，请勿修改）
config_version: "3.0.0"

# 调试模式：输出详细战斗结算日志
debug: false

# 语言设置
language: zh_CN

# 硬锁模式：强制接管所有原版伤害事件
hard_lock_damage: true

# 默认伤害类型：无法确定时使用的回退类型
default_damage_type: physical

# 资源回复间隔（tick），20 tick = 1秒
regen_interval_ticks: 20

# 属性同步延迟（tick）
sync_delay_ticks: 1

# 合成伤害反馈（击退 + 音效）
synthetic_hit_feedback:
  knockback: true
  knockback_strength: 0.4
  hurt_sound: true

# 伤害原因白名单（控制哪些 DamageCause 被处理）
allowed_damage_causes:
  - cause: CONTACT
    damage_type: physical
    damage: 1
  - cause: ENTITY_ATTACK
    damage_type: physical
    damage: 1
  - ...  # （完整列表见实际配置文件）
```

## 安装成功的判断标准

✅ **控制台输出**：

```
[EmakiAttribute] ╔══════════════════════════════════════╗
[EmakiAttribute] ║  ______  __    __  ______  __  __   ║
[EmakiAttribute] ...
[EmakiAttribute] ╚══════════════════════════════════════╝
[EmakiAttribute] §a[INFO] 属性系统初始化完成
[EmakiAttribute] §a[INFO] 伤害引擎就绪
[EmakiAttribute] §a[INFO] EmakiAttribute 插件启动完成
```

✅ **命令测试**：

```bash
/emakiattribute help
# 应该显示命令帮助信息
```

✅ **功能验证**：

- 给物品添加属性 Lore 后，玩家装备能看到效果
- `/emakiattribute debug` 能切换调试模式
- 控制台无错误日志

## 可选插件的影响与配置

### 🎮 MythicMobs 集成

- **最低版本**：5.11.2
- **作用**：
  - 怪物属性注入到 EA 系统
  - 技能中可调用 EA 的 mechanic / condition
  - 支持 MythicMobs 伤害计算桥接

**自动集成**，无需额外配置。详见 [MythicMobs 技能文档](./EmakiAttribute-MythicMobs-Skills.md)

### 📊 PlaceholderAPI 集成

- **最低版本**：2.12.2
- **作用**：注册 `%emakiattribute_*%` 占位符变量
- **示例占位符**：
  - `%emakiattribute_physical_attack%` - 物理攻击力
  - `%emakiattribute_health%` - 当前生命值
  - `%emakiattribute_mana%` - 当前法力值

详见 [PAPI 占位符文档](./EmakiAttribute-Placeholders.md)

### 🎒 MMOItems 集成

- **最低版本**：6.10.1-SNAPSHOT
- **作用**：从 MMOItems 装备读取属性数值并映射到 EA 系统
- **特性**：支持 MMOItems 的 Stat 系统 → EA 属性的自动转换

**自动集成**，MMOItems 装备的属性会自动被识别。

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
   - Forge/Strengthen 不再硬依赖 Attribute
   - 改为通过 ReflectivePdcAttributeGateway 软依赖接入

4. **属性系统增强**
   - PDC 属性 API 正式公开
   - 新增更多预定义属性（现共 43+ 个）
   - 移除部分旧版内置技能属性

5. **伤害引擎优化**
   - 性能优化（缓存机制）
   - 调试日志完善

#### 📋 升级步骤

1. **备份数据**
   ```bash
   cp -r plugins/EmakiAttribute plugins/EmakiAttribute_backup_v2
   ```

2. **确保 CoreLib 已升级**
   - 先升级 EmakiCoreLib 到 3.0.0
   - 确认 CoreLib 正常启动

3. **替换 JAR 文件**
   - 删除旧的 `EmakiAttribute-*.jar`
   - 放入新的 `EmakiAttribute-3.0.0.jar`

4. **启动服务器**
   - 观察迁移日志
   - 检查配置文件是否自动更新

5. **重载配置**
   ```bash
   /emakiattribute reload
   ```

6. **验证功能**
   - 测试伤害计算是否正常
   - 检查属性同步是否工作
   - 验证 PDC 属性读写

7. **清理旧数据**（确认无误后）

#### 🔧 配置迁移注意事项

如果你自定义了以下内容，升级后需要检查：

- **`allowed_damage_causes`** - 格式可能有变化
- **属性定义文件** - 新增了字段，建议对比默认配置
- **Lore 格式模板** - 可能需要适配新格式
- **条件规则** - 表达式语法可能调整

## 常见问题排查

<details>
<summary><b>Q: 启动时报错 "Plugin EmakiAttribute requires plugin EmakiCoreLib"？</b></summary>

检查步骤：
1. 确认 `plugins/EmakiCoreLib-3.0.0.jar` 存在
2. 确认 CoreLib 已在控制台显示启动成功
3. 确保两个插件都在 `plugins/` 目录下（不在子目录）

</details>

<details>
<summary><b>Q: 伤害计算不生效，原版伤害仍然生效？</b></summary>

可能原因及解决方案：

1. **硬锁模式未开启**
   ```yaml
   # config.yml
   hard_lock_damage: true
   ```

2. **DamageCause 未加入白名单**
   - 检查 `allowed_damage_causes` 是否包含对应的伤害原因

3. **事件被其他插件优先处理**
   - 检查插件加载顺序
   - 尝试将 EmakiAttribute 的优先级调高

</details>

<details>
<summary><b>Q: 属性不同步到原版 Max Health？</b></summary>

检查步骤：
1. 确认 `health` 属性已正确配置
2. 查看调试日志是否有同步错误
3. 尝试手动执行：
   ```bash
   /emakiattribute resync
   ```

</details>

<details>
<summary><b>Q: 如何添加自定义属性？</b></summary>

1. 在 `attributes/` 目录下创建新的 `.yml` 文件
2. 参考现有属性定义格式：
   ```yaml
   id: my_custom_attribute
   name: "我的自定义属性"
   icon: DIAMOND
   value_kind: FLAT
   default_value: 0.0
   min_value: 0.0
   max_value: 1000.0
   lore_format: default_flat
   ```
3. 执行 `/emakiattribute reload`
4. 在 Lore 中使用该属性

</details>

<details>
<summary><b>Q: 安装了 MythicMobs 但怪物没有属性？</b></summary>

确认步骤：
1. MythicMobs 版本 ≥ 5.11.2
2. 怪物配置中是否设置了属性字段
3. 检查控制台是否有桥接错误日志
4. 开启调试模式观察详细流程：
   ```yaml
   # config.yml
   debug: true
   ```

</details>

---

## 下一步

安装完成后，你可以继续：

- [了解属性系统](./EmakiAttribute-Attribute-System.md)
- [配置伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [管理资源系统](./EmakiAttribute-Resources.md)
- [查看命令与权限](./EmakiAttribute-Commands-and-Permissions.md)
- [集成外部插件](./EmakiAttribute-Integrations.md)
