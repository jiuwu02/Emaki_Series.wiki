# CoreLib Action System

动作系统是一套 DSL 执行层，用于把消息、经济、指令、状态变化、声音、粒子等流程写进 YAML，而不是全部写死在代码里。

## 一行动作的结构

```text
@if="条件" @chance=50% @delay=10t actionId key=value key="quoted value"
```

## 当前支持的控制前缀

| 控制前缀 | 作用 |
| --- | --- |
| `@if=` | 只有条件成立才执行 |
| `@chance=` | 以概率执行 |
| `@delay=` | 延迟执行，支持 `ms`、`s`、`t` |
| `@ignore_failure` | 当前行动失败时不阻断整批流程 |

## 内置动作分类

### 消息类

- `sendmessage`
- `broadcastmessage`
- `sendtitle`
- `sendactionbar`

### 表现类

- `playsound`
- `spawnparticle`

### 经济类

- `givemoney`
- `takemoney`
- `setmoney`
- `givecoins`

### 状态类

- `heal`
- `damage`
- `sethealth`
- `giveexp`
- `takeexp`
- `setexp`
- `givepotioneffect`
- `removepotioneffect`
- `clearpotioneffects`

### 指令类

- `runcommandasplayer`
- `runcommandasop`
- `runcommandasconsole`

### 模板类

- `usetemplate`

## 执行模型

| 模式 | 说明 |
| --- | --- |
| 同步执行 | 适合主线程交互和 Bukkit API 操作 |
| 异步 IO | 适合文件、网络、数据库等耗时任务 |

动作本身还可以声明超时，避免某个动作把整批流程长期卡住。

## 模板配置

当前 CoreLib 主配置模型明确读取的是 `action.templates`。这是本模块当前最稳定、最值得文档化的配置入口。

示例：

```yaml
action:
  templates:
    forge_success_common:
      - 'sendmessage text="<green>成功获得 %forge_result_item_name%</green>"'
      - '@delay=10t playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2'
```

## 参数和文本解析

动作参数在执行前会先做三件事：

1. 解析上下文占位符
2. 解析行内变量
3. 如果安装了 PlaceholderAPI，再解析外部占位符

## 适合放进动作系统的内容

- 可配置的成功反馈
- 失败提示
- 阶段性音效和粒子
- 与权限或条件轻度耦合的流程
- 可以被服主直接改 YAML 调整的逻辑

## 不适合强行塞进动作系统的内容

- 强一致性要求很高的复杂业务
- 大量跨对象状态协作
- 需要复杂调试的长事务流程

## 典型使用场景

- Forge 的前置、成功、失败动作
- 品质命中后的广播反馈
- 通用模板化奖励流程
