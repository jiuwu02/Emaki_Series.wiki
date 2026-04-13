# EmakiCoreLib 异步与监控

本页文档涵盖 EmakiCoreLib 的异步任务调度和性能监控两大基础设施能力。

---

## 目录

- [EmakiCoreLib 异步与监控](#emakicorelib-异步与监控)
  - [目录](#目录)
  - [异步任务系统 (AsyncTaskScheduler)](#异步任务系统-asynctaskscheduler)
    - [核心能力](#核心能力)
    - [线程模型](#线程模型)
    - [使用方式](#使用方式)
      - [基本异步执行](#基本异步执行)
      - [带超时的异步执行](#带超时的异步执行)
      - [与 GUI 异步渲染配合](#与-gui-异步渲染配合)
  - [性能监控 (PerformanceMonitor)](#性能监控-performancemonitor)
    - [监控指标类型](#监控指标类型)
    - [使用方式](#使用方式-1)
      - [手动采样](#手动采样)
      - [自动采样（集成在 ActionExecutor 中）](#自动采样集成在-actionexecutor-中)
  - [缓存管理 (CacheManager)](#缓存管理-cachemanager)
    - [核心特性](#核心特性)
    - [应用场景](#应用场景)

---

## 异步任务系统 (AsyncTaskScheduler)

``AsyncTaskScheduler`` 提供统一的异步任务调度能力，支持多种执行模式，避免阻塞 Bukkit 主线程。

### 核心能力

| 能力       | 说明                                              |
| ---------- | ------------------------------------------------- |
| 异步执行   | 在独立线程池中运行耗时任务（文件 IO、网络请求等） |
| 延迟调度   | 支持延迟执行的异步任务                            |
| 主线程回调 | 异步完成后自动切回主线程继续处理                  |
| 超时控制   | 任务超时后自动取消并回调异常                      |
| 异常传播   | 统一的异常处理和日志记录                          |

### 线程模型

```mermaid
flowchart TD
    A["Bukkit 主线程"] -->|"调用 asyncScheduler.runAsync(task)"| B["AsyncTaskScheduler<br/>(内部 ForkJoinPool /<br/>自定义 ThreadPool)"]
    
    B --> C["Task A (IO)"]
    B --> D["Task B (Network)"]
    
    C --> E["runSync(callback)"]
    D --> E
    
    E -->|"回到主线程"| A
    
    style B fill:#e1f5fe
    style C fill:#fff3e0
    style D fill:#fff3e0
    style E fill:#e8f5e9
```

**关键设计原则：**
- 所有涉及 Bukkit API 的操作必须在主线程完成
- 文件读写、网络请求、复杂计算应在异步线程池中完成
- GUI 渲染的预计算阶段适合使用异步模式（见 [GUI System — Async Rendering](./EmakiCoreLib-GUI-System.md#异步渲染)）

### 使用方式

#### 基本异步执行

适合放进异步任务的内容：

- 文件读写
- 数据库查询
- 网络请求
- 大量纯计算

凡是会直接操作 Bukkit 实体、世界、背包或物品的逻辑，都应在结果算完后切回主线程执行。

#### 带超时的异步执行

如果某个异步任务可能被外部服务拖慢，建议给它设置明确的超时边界。这样做的价值是：

- 避免后台任务无限挂起
- 让失败更早暴露
- 防止下游流程一直等待

超时策略的具体接口请查看 [EmakiCoreLib API](./EmakiCoreLib-API.md)。

#### 与 GUI 异步渲染配合

当 GUI 打开前需要先组装大量物品、读取 PDC 或查询外部数据时，可以先在异步阶段准备渲染数据，再回到主线程把结果写入背包。

这种模式特别适合：

- 54 格的大型图鉴
- 带分页的配方书
- 需要按玩家状态动态生成大量槽位的界面

---

## 性能监控 (PerformanceMonitor)

``PerformanceMonitor`` 提供运行时的性能采样和度量收集能力。

### 监控指标类型

| 指标类别             | 说明                       | 典型用途                 |
| -------------------- | -------------------------- | ------------------------ |
| **动作执行时间**     | 单个动作从开始到完成的耗时 | 识别慢动作、优化热点路径 |
| **批量执行时间**     | 整批动作的总执行时长       | 监控整体流程性能         |
| **缓存命中率**       | 缓存查询命中/未命中的比例  | 评估缓存策略有效性       |
| **异步任务队列深度** | 等待执行的异步任务数量     | 检测线程池压力           |
| **GUI 渲染耗时**     | GUI 从打开到完全渲染的时间 | 优化大型 GUI 性能        |

### 使用方式

#### 手动采样

手动采样适合你已经知道要观察哪一段流程时使用，例如：

- 某个奖励链条是否异常慢
- 某个 GUI 的打开耗时是否过高
- 某段重算逻辑是不是瓶颈

先围住目标流程，再记录开始和结束的耗时，会比盲目全局开调试更容易看清问题。

#### 自动采样（集成在 ActionExecutor 中）

ActionExecutor 内置了 PerformanceMonitor 集成：

```yaml
# config.yml 中启用调试模式以查看详细耗时
action:
  debug: true    # 启用后会输出每个动作的执行耗时到日志
```

当 `action.debug: true` 时，每个动作的执行时间会被自动记录并输出：
```
[ACTION] execute sendmessage took 2ms
[ACTION] execute givemoney took 15ms
[BATCH] total execution time: 47ms for 3 actions
```

---

## 缓存管理 (CacheManager)

``CacheManager`` 提供通用的键值缓存能力，支持 TTL 过期和容量限制。

### 核心特性

| 特性     | 说明                                     |
| -------- | ---------------------------------------- |
| TTL 过期 | 条目可设置存活时间，到期自动清除         |
| 容量限制 | 最大条目数限制，超出时按 LRU 淘汰        |
| 线程安全 | 内部使用 ConcurrentHashMap，支持并发访问 |
| 统计信息 | 命中率、未命中率、当前大小等             |

### 应用场景

**物品装配预览缓存：**

装配系统对相同的 `EmakiItemAssemblyRequest` 会缓存预览结果。当大量玩家同时查看同一配方的预览时，缓存可以显著减少重复计算：


**缓存失效时机：**
- 配方/材料/蓝图配置变更时手动调用 `cache.invalidate(pattern)`
- 定期刷新（TTL 到期）
- 插件重载时清空全部缓存

