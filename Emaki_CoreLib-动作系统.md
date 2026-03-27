# Emaki CoreLib - 动作系统

## 概述

动作系统（Action System）是 Emaki CoreLib 的核心模块之一，提供了一套统一的动作定义、注册和执行机制。该系统支持声明式配置、条件执行、延迟调度、模板复用等高级特性，让插件能够通过简单的配置文件实现复杂的业务逻辑。

***

## 核心概念

### 架构概览

```
ActionRegistry (动作注册表)
    │
    ├── Action (动作接口)
    │       ├── id: 动作标识
    │       ├── category: 动作分类
    │       ├── parameters: 参数定义
    │       └── execute(): 执行逻辑
    │
    ├── ActionExecutor (执行器)
    │       ├── execute(): 单动作执行
    │       ├── executeAll(): 批量执行
    │       └── 模板展开
    │
    └── ActionLineParser (行解析器)
            └── 解析动作行文本
```

### 动作生命周期

```
解析配置 → 验证参数 → 解析占位符 → 条件检查 → 概率判断 → 延迟调度 → 执行动作 → 返回结果
```

***

## 动作行语法

### 基本格式

```
动作ID 参数名=参数值 参数名=参数值 ...
```

### 示例

```
send_message text="<green>欢迎来到服务器！</green>"
give_money amount=1000
play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2
```

### 引号规则

当参数值包含空格时，需要使用引号包裹：

```
send_message text="这是一条包含空格的消息"
send_title title="<gold>标题" subtitle="<gray>副标题"
```

支持的引号类型：

- 双引号：`"value"`
- 单引号：`'value'`

### 转义字符

在引号内可使用转义字符：

| 转义序列 | 说明   |
| -------- | ------ |
| `\\`     | 反斜杠 |
| `\"`     | 双引号 |
| `\'`     | 单引号 |
| `\n`     | 换行符 |
| `\t`     | 制表符 |

***

## 控制指令

控制指令以 `@` 开头，用于控制动作的执行行为。

### @if - 条件执行

只有当条件为真时才执行动作。

```
send_message text="<green>恭喜升级！</green>" @if="%player_level% >= 10"
```

条件语法参考 [条件评估器](Emaki_CoreLib-条件评估器)。

### @chance - 概率执行

按指定概率执行动作（0.0 - 1.0）。

```
give_money amount=1000 @chance=0.5
```

### @delay - 延迟执行

延迟指定时间后执行动作。

```
send_message text="<yellow>3秒后传送...</yellow>"
teleport world=world x=100 y=64 z=200 @delay=60t
```

时间格式：

- `t`：游戏刻（1秒 = 20刻）
- `s`：秒
- 无单位：默认为游戏刻

### @ignore\_failure - 忽略失败

即使动作失败也继续执行后续动作。

```
give_money amount=1000 @ignore_failure
send_message text="奖励已发放"
```

### 组合使用

多个控制指令可以组合使用：

```
give_money amount=500 @if="%player_level% >= 5" @chance=0.3 @delay=20t
```

***

## ActionRegistry - 动作注册表

### 功能说明

`ActionRegistry` 是动作的中心注册表，负责：

- 管理所有已注册的动作
- 按ID或分类查询动作
- 支持动态注册和注销

### API 接口

#### register() - 注册动作

```java
public ActionResult register(Action action)
```

**参数**：

| 参数名   | 类型   | 说明     |
| -------- | ------ | -------- |
| `action` | Action | 动作实例 |

**返回值**：`ActionResult` 注册结果

**示例**：

```java
ActionRegistry registry = new ActionRegistry();
ActionResult result = registry.register(new SendMessageAction());

if (!result.success()) {
    plugin.getLogger().warning("注册失败: " + result.errorMessage());
}
```

***

#### get() - 获取动作

```java
public Action get(String actionId)
```

**参数**：

| 参数名     | 类型   | 说明                   |
| ---------- | ------ | ---------------------- |
| `actionId` | String | 动作ID（不区分大小写） |

**返回值**：`Action` 或 `null`

***

#### byCategory() - 按分类获取

```java
public List<Action> byCategory(String category)
```

**参数**：

| 参数名     | 类型   | 说明     |
| ---------- | ------ | -------- |
| `category` | String | 分类名称 |

**返回值**：`List<Action>`

***

#### unregister() - 注销动作

```java
public void unregister(String actionId)
```

***

## ActionExecutor - 动作执行器

### 功能说明

`ActionExecutor` 是动作执行的核心组件，负责：

- 解析和执行动作行
- 处理控制指令（条件、概率、延迟）
- 管理模板展开
- 提供异步执行支持

### 构造方法

```java
public ActionExecutor(
    Plugin plugin,
    ActionRegistry registry,
    ActionLineParser lineParser,
    PlaceholderRegistry placeholderRegistry,
    ActionTemplateRegistry templateRegistry
)
```

***

### execute() - 执行单个动作

```java
public CompletableFuture<ActionResult> execute(
    ActionContext context,
    String actionId,
    Map<String, String> arguments
)
```

**参数**：

| 参数名      | 类型                 | 说明       |
| ----------- | -------------------- | ---------- |
| `context`   | ActionContext        | 执行上下文 |
| `actionId`  | String               | 动作ID     |
| `arguments` | Map\<String, String> | 参数映射   |

**返回值**：`CompletableFuture<ActionResult>`

**示例**：

```java
ActionExecutor executor = new ActionExecutor(plugin, registry, lineParser, placeholderRegistry, templateRegistry);

ActionContext context = ActionContext.create(plugin, player, "reward", false, false);

CompletableFuture<ActionResult> future = executor.execute(
    context,
    "give_money",
    Map.of("amount", "1000")
);

future.thenAccept(result -> {
    if (result.success()) {
        plugin.getLogger().info("动作执行成功");
    } else {
        plugin.getLogger().warning("动作执行失败: " + result.errorMessage());
    }
});
```

***

### executeAll() - 批量执行动作

```java
public CompletableFuture<ActionBatchResult> executeAll(
    ActionContext context,
    List<String> lines,
    boolean stopOnFailure
)
```

**参数**：

| 参数名          | 类型          | 说明           |
| --------------- | ------------- | -------------- |
| `context`       | ActionContext | 执行上下文     |
| `lines`         | List\<String> | 动作行列表     |
| `stopOnFailure` | boolean       | 失败时是否停止 |

**返回值**：`CompletableFuture<ActionBatchResult>`

**示例**：

```java
List<String> actions = List.of(
    "send_message text=\"<green>奖励发放中...</green>\"",
    "give_money amount=1000",
    "play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2",
    "give_exp amount=100"
);

CompletableFuture<ActionBatchResult> future = executor.executeAll(context, actions, true);

future.thenAccept(batch -> {
    if (batch.success()) {
        plugin.getLogger().info("所有动作执行成功，共 " + batch.steps().size() + " 个");
    } else {
        ActionStepResult failure = batch.firstFailure();
        plugin.getLogger().warning("动作失败于第 " + failure.lineNumber() + " 行: " + failure.result().errorMessage());
    }
});
```

***

## ActionContext - 执行上下文

### 功能说明

`ActionContext` 封装了动作执行所需的所有上下文信息，包括：

- 源插件实例
- 目标玩家
- 执行阶段标识
- 占位符变量
- 自定义属性

### 创建上下文

```java
ActionContext context = ActionContext.create(
    plugin,     // 源插件
    player,     // 目标玩家
    "reward",   // 阶段标识
    false,      // 是否静默模式
    false       // 是否调试模式
);
```

### 链式构建

```java
ActionContext context = ActionContext.create(plugin, player, "forge", false, false)
    .withPlaceholder("item_name", "烈焰之剑")
    .withPlaceholder("quality", "传说")
    .withAttribute("custom_data", someObject);
```

### 访问器方法

| 方法               | 返回类型             | 说明         |
| ------------------ | -------------------- | ------------ |
| `sourcePlugin()`   | Plugin               | 源插件实例   |
| `player()`         | Player               | 目标玩家     |
| `phase()`          | String               | 执行阶段     |
| `silent()`         | boolean              | 是否静默模式 |
| `debug()`          | boolean              | 是否调试模式 |
| `placeholders()`   | Map\<String, String> | 占位符映射   |
| `attributes()`     | Map\<String, Object> | 属性映射     |
| `placeholder(key)` | String               | 获取占位符值 |
| `attribute(key)`   | Object               | 获取属性值   |

***

## 内置动作

### 消息类动作

#### send\_message - 发送聊天消息

发送 MiniMessage 格式的聊天消息。

```
send_message text="<green>欢迎来到服务器！</green>"
```

| 参数   | 类型   | 必填 | 说明                         |
| ------ | ------ | ---- | ---------------------------- |
| `text` | String | 是   | 消息内容（支持 MiniMessage） |

***

#### send\_title - 发送标题

发送大标题和副标题。

```
send_title title="<gold>恭喜！" subtitle="<gray>你获得了奖励"
```

| 参数       | 类型   | 必填 | 默认值 | 说明           |
| ---------- | ------ | ---- | ------ | -------------- |
| `title`    | String | 是   | -      | 大标题         |
| `subtitle` | String | 否   | ""     | 副标题         |
| `fade_in`  | int    | 否   | 10     | 淡入时间（刻） |
| `stay`     | int    | 否   | 70     | 停留时间（刻） |
| `fade_out` | int    | 否   | 20     | 淡出时间（刻） |

***

#### send\_action\_bar - 发送动作栏

发送动作栏消息。

```
send_action_bar text="<yellow>正在锻造..."
```

| 参数   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| `text` | String | 是   | 消息内容 |

***

#### broadcast\_message - 广播消息

向全服广播消息。

```
broadcast_message text="<gold>%player_name% 获得了传说装备！"
```

| 参数   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| `text` | String | 是   | 消息内容 |

***

### 经济类动作

#### give\_money - 给予金钱

给予玩家金钱。

```
give_money amount=1000
give_money amount=500 provider=vault
give_money amount=100 provider=coinsengine currency=coins
```

| 参数       | 类型   | 必填 | 默认值 | 说明                                 |
| ---------- | ------ | ---- | ------ | ------------------------------------ |
| `amount`   | Double | 是   | -      | 金额                                 |
| `provider` | String | 否   | auto   | 经济提供者（auto/vault/coinsengine） |
| `currency` | String | 否   | ""     | 货币类型（CoinsEngine专用）          |

***

#### take\_money - 扣除金钱

扣除玩家金钱。

```
take_money amount=500
```

参数同 `give_money`。

***

#### set\_money - 设置金钱

设置玩家金钱余额。

```
set_money amount=10000
```

参数同 `give_money`。

***

### 经验类操作

#### give\_exp - 给予经验

给予玩家经验值。

```
give_exp amount=100
give_exp amount=50 type=levels
```

| 参数     | 类型   | 必填 | 默认值 | 说明                  |
| -------- | ------ | ---- | ------ | --------------------- |
| `amount` | int    | 是   | -      | 经验数量              |
| `type`   | String | 否   | points | 类型（points/levels） |

***

#### take\_exp - 扣除经验

扣除玩家经验值。

```
take_exp amount=50
```

参数同 `give_exp`。

***

#### set\_exp - 设置经验

设置玩家经验等级。

```
set_exp amount=30 type=levels
```

参数同 `give_exp`。

***

### 生命值类操作

#### heal - 治疗

恢复玩家生命值。

```
heal amount=10
heal amount=100%
```

| 参数     | 类型   | 必填 | 默认值 | 说明                   |
| -------- | ------ | ---- | ------ | ---------------------- |
| `amount` | String | 否   | 100%   | 恢复量（数值或百分比） |

***

#### damage - 造成伤害

对玩家造成伤害。

```
damage amount=5
damage amount=10% type=percent
```

| 参数     | 类型   | 必填 | 默认值   | 说明                     |
| -------- | ------ | ---- | -------- | ------------------------ |
| `amount` | double | 是   | -        | 伤害量                   |
| `type`   | String | 否   | absolute | 类型（absolute/percent） |

***

#### set\_health - 设置生命值

设置玩家生命值。

```
set_health amount=20
```

| 参数     | 类型   | 必填 | 说明   |
| -------- | ------ | ---- | ------ |
| `amount` | double | 是   | 生命值 |

***

### 药水效果类动作

#### give\_potion\_effect - 给予药水效果

给予玩家药水效果。

```
give_potion_effect type=strength duration=200 amplifier=1
give_potion_effect type=speed duration=600 amplifier=2 ambient=true
```

| 参数        | 类型    | 必填 | 默认值 | 说明           |
| ----------- | ------- | ---- | ------ | -------------- |
| `type`      | String  | 是   | -      | 药水效果类型   |
| `duration`  | int     | 是   | -      | 持续时间（刻） |
| `amplifier` | int     | 否   | 0      | 效果等级       |
| `ambient`   | boolean | 否   | false  | 是否为环境效果 |
| `particles` | boolean | 否   | true   | 是否显示粒子   |

***

#### remove\_potion\_effect - 移除药水效果

移除玩家的药水效果。

```
remove_potion_effect type=speed
```

| 参数   | 类型   | 必填 | 说明         |
| ------ | ------ | ---- | ------------ |
| `type` | String | 是   | 药水效果类型 |

***

#### clear\_potion\_effects - 清除所有药水效果

清除玩家的所有药水效果。

```
clear_potion_effects
```

***

### 传送类操作

#### teleport - 传送玩家

传送玩家到指定位置。

```
teleport world=world x=100 y=64 z=200
teleport world=spawn x=0.5 y=64 z=0.5 yaw=90 pitch=0
```

| 参数    | 类型   | 必填 | 默认值 | 说明     |
| ------- | ------ | ---- | ------ | -------- |
| `world` | String | 是   | -      | 世界名称 |
| `x`     | double | 是   | -      | X坐标    |
| `y`     | double | 是   | -      | Y坐标    |
| `z`     | double | 是   | -      | Z坐标    |
| `yaw`   | float  | 否   | 0      | 偏航角   |
| `pitch` | float  | 否   | 0      | 俯仰角   |

***

### 音效与粒子类动作

#### play\_sound - 播放音效

播放音效给玩家。

```
play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2
```

| 参数     | 类型   | 必填 | 默认值 | 说明     |
| -------- | ------ | ---- | ------ | -------- |
| `sound`  | String | 是   | -      | 音效名称 |
| `volume` | float  | 否   | 1.0    | 音量     |
| `pitch`  | float  | 否   | 1.0    | 音调     |

***

#### spawn\_particle - 生成粒子

在玩家位置生成粒子效果。

```
spawn_particle type=flame count=10
spawn_particle type=heart count=5 offset=1.0
```

| 参数     | 类型   | 必填 | 默认值 | 说明     |
| -------- | ------ | ---- | ------ | -------- |
| `type`   | String | 是   | -      | 粒子类型 |
| `count`  | int    | 否   | 1      | 粒子数量 |
| `offset` | double | 否   | 0.5    | 偏移范围 |

***

### 命令类动作

#### run\_command\_as\_player - 以玩家身份执行命令

以玩家身份执行命令。

```
run_command_as_player command=spawn
run_command_as_player command="home home_name"
```

| 参数      | 类型   | 必填 | 说明             |
| --------- | ------ | ---- | ---------------- |
| `command` | String | 是   | 命令（不含斜杠） |

***

#### run\_command\_as\_op - 以OP权限执行命令

以OP权限执行命令。

```
run_command_as_op command=gamemode creative
```

| 参数      | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| `command` | String | 是   | 命令 |

***

#### run\_command\_as\_console - 以控制台身份执行命令

以控制台身份执行命令。

```
run_command_as_console command="give %player_name% diamond 10"
```

| 参数      | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| `command` | String | 是   | 命令 |

***

### 模板类动作

#### use\_template - 使用模板

执行预定义的动作模板。

```
use_template name=forge_success with.item_name="烈焰之剑" with.quality="传说"
```

| 参数     | 类型   | 必填 | 说明                   |
| -------- | ------ | ---- | ---------------------- |
| `name`   | String | 是   | 模板名称               |
| `with.*` | String | 否   | 模板变量（前缀 with.） |

***

## 动作模板

### 配置模板

在 `config.yml` 中定义动作模板：

```yaml
action:
  debug: false
  templates:
    forge_success_common:
      - 'send_message text="<green>锻造成功！获得了 %forge_result_item_name%</green>"'
      - 'play_sound sound=entity.experience_orb.pickup volume=0.8 pitch=1.2'
      - 'give_exp amount=50'
    
    forge_success_legendary:
      - 'send_title title="<gold>传说品质！" subtitle="<gray>恭喜获得传说装备"'
      - 'broadcast_message text="<gold>%player_name% 锻造出了传说品质的 %forge_result_item_name%！"'
      - 'play_sound sound=ui.toast.challenge_complete volume=1.0 pitch=1.0'
      - 'spawn_particle type=totem_of_undying count=50 offset=2.0'
      - '@delay=20t give_exp amount=200'
```

### 使用模板

```java
List<String> actions = List.of(
    "use_template name=forge_success_legendary with.item_name=\"烈焰之剑\""
);

executor.executeAll(context, actions, true);
```

### 模板变量

模板变量通过 `with.` 前缀传递：

```
use_template name=my_template with.variable1="值1" with.variable2="值2"
```

在模板内部，变量以 `template_` 为前缀访问：

```yaml
templates:
  my_template:
    - 'send_message text="变量1: {template_variable1}, 变量2: {template_variable2}"'
```

***

## 自定义动作

### 实现动作接口

```java
public class CustomAction implements Action {
    
    @Override
    public String id() {
        return "custom_action";
    }
    
    @Override
    public String category() {
        return "custom";
    }
    
    @Override
    public String description() {
        return "自定义动作描述";
    }
    
    @Override
    public List<ActionParameter> parameters() {
        return List.of(
            ActionParameter.required("value", ActionParameterType.STRING, "参数说明"),
            ActionParameter.optional("option", ActionParameterType.INTEGER, "10", "可选参数")
        );
    }
    
    @Override
    public ActionResult execute(ActionContext context, Map<String, String> arguments) {
        String value = arguments.get("value");
        int option = ActionParsers.parseInt(arguments.get("option"), 10);
        
        if (context.player() == null) {
            return ActionResult.failure(ActionErrorType.INVALID_STATE, "需要玩家上下文");
        }
        
        // 执行自定义逻辑
        doSomething(context.player(), value, option);
        
        return ActionResult.ok();
    }
}
```

### 继承 BaseAction

```java
public class SimpleAction extends BaseAction {
    
    public SimpleAction() {
        super(
            "simple_action",
            "utility",
            "简单动作示例",
            ActionParameter.required("input", ActionParameterType.STRING, "输入值")
        );
    }
    
    @Override
    public ActionResult execute(ActionContext context, Map<String, String> arguments) {
        ActionResult playerCheck = requirePlayerResult(context);
        if (!playerCheck.success()) {
            return playerCheck;
        }
        
        String input = stringArg(arguments, "input");
        // 执行逻辑...
        
        return ActionResult.ok();
    }
}
```

### 注册自定义动作

```java
ActionRegistry registry = new ActionRegistry();
registry.register(new CustomAction());
registry.register(new SimpleAction());
```

***

## YAML 配置示例

### 完整配置示例

```yaml
action:
  debug: false
  
  templates:
    daily_reward:
      - 'send_message text="<gold>=== 每日奖励 ===</gold>"'
      - 'give_money amount=1000'
      - 'give_exp amount=100'
      - 'play_sound sound=block.note_block.pling volume=0.8 pitch=1.5'
      - 'send_message text="<green>已获得 1000 金币和 100 经验！</green>"'
    
    level_up:
      - 'send_title title="<gold>升级了！" subtitle="<gray>当前等级: %player_level%"'
      - 'broadcast_message text="<yellow>%player_name% 升级到了 %player_level% 级！"'
      - 'play_sound sound=entity.player.levelup volume=1.0 pitch=1.0'
      - 'spawn_particle type=firework count=20 offset=1.5'
      - '@delay=30t heal amount=100%'
```

### 配合配方使用

```yaml
recipes:
  flame_sword:
    id: flame_sword
    display_name: "<gold>烈焰之剑</gold>"
    
    action:
      pre_forge:
        - 'send_message text="<yellow>开始锻造烈焰之剑...</yellow>"'
        - 'play_sound sound=block.anvil.use volume=1.0 pitch=0.8'
      
      post_forge:
        - 'use_template name=forge_success_common with.item_name="烈焰之剑"'
        - '@if="%forge_quality% == legendary" use_template name=forge_success_legendary with.item_name="烈焰之剑"'
```

***

## 最佳实践

### 1. 使用模板复用逻辑

将重复的动作序列定义为模板：

```yaml
templates:
  notify_admin:
    - 'run_command_as_console command="say [通知] %message%"'
```

### 2. 合理使用控制指令

```yaml
action:
  - 'give_money amount=1000 @if="%player_level% >= 10"'
  - 'send_message text="<red>金币不足</red>" @if="%player_balance% < 100" @ignore_failure'
```

### 3. 异步执行耗时动作

```java
executor.executeAll(context, actions, true)
    .thenAccept(batch -> {
        // 异步回调处理
    });
```

### 4. 调试模式

启用调试模式查看执行日志：

```yaml
action:
  debug: true
```

***

## 下一步

- [条件评估器](Emaki_CoreLib-条件评估器) - 学习条件判断语法
- [API文档](Emaki_CoreLib-API接口文档) - 查看完整 API 参考
- [使用示例](Emaki_CoreLib-使用示例) - 查看完整示例代码

