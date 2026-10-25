# 模块系统

## 分层

| 层 | 职责 | 入口 |
| --- | --- | --- |
| 应用层 | 启动、取模块、全局轮询 | `CosmosEntry` / `CosmosConfig` |
| 模块层 | 业务能力（资源、UI、音频、实体…），统一生命周期 | `I*Manager` 契约 |
| 底座 | 数据结构、工具、异步、池、扩展 | 静态调用 |

## 生命周期

```
注册(OnInitialization) → 激活(OnActive) → 准备(OnPreparatory)
  → 每帧(OnUpdate / OnFixedUpdate / OnLateUpdate / OnElapseUpdate)
  → 失活(OnDeactive) → 终止(OnTermination)
```

- 注册阶段逐个调用 `OnInitialization`：**此时只能拿到优先级更小的模块**；
- 所有模块注册完毕后统一 `OnActive`、`OnPreparatory`；
- 跨模块依赖请放 `OnPreparatory`；
- 重写 `OnUpdate` 即自动进入每帧轮询，由 `MonoGameManager`（`[DefaultExecutionOrder(-20000)]`）统一驱动；
- `Module.Pause` 可暂停该模块轮询。

## 优先级

`[Module(Priority = n)]`，**数值越小越先**。

| 范围 | 用途 |
| --- | --- |
| `100 ~ 1300`（步长 100） | 内置模块，见 `ModuleConstant` |
| `10000`（默认） | 自定义模块，排在全部内置模块之后 |
| 自定义值 | 可插到任意位置，例如 `150` 表示在 Event(100) 与 Resource(200) 之间 |

- 排序是稳定的：同优先级保持传入顺序（内置模块先放入 → 内置优先）；
- 内置模块的优先级必须显式、唯一且小于 10000，否则**启动即报错**。

## 契约解析

模块对外契约是 `IModuleManager` 派生接口，解析顺序：

1. 精确名 `I{类名}`（`UIManager` → `IUIManager`，推荐）；
2. 接口名以类名结尾（`AudioManager` → `ICoreAudioManager`）；
3. 只有一个候选时直接采用；
4. 仍歧义 → **报错**，列出候选，不会随便挑一个。

同一契约只能由一个模块提供，重复注册会抛 `ArgumentException` 并进入启动异常集合。
要替换内置实现：从 `BuiltinModuleRegistry` 移除该项，或用 `CosmosEntry.LaunchModules` 自行组织集合。

## 取模块

```csharp
var ui = CosmosEntry.UIManager;                                   // 内置：一行糖，等价 GetModule<IUIManager>()
var mine = CosmosEntry.GetModule<IInventoryManager>();            // 自定义
if (CosmosEntry.TryGetModule<IOptionalManager>(out var opt)) { }  // 可选（不抛异常）
```

- `GetModule<T>()` 未注册时抛 `InvalidOperationException`；
- 只能按契约接口取，按具体类名取会失败。

## 模块挂载点

需要 Transform 当父节点的模块通过挂载点获取：

```csharp
var root = CosmosEntry.UIManager.InstanceObject();   // 惰性创建，挂在 CosmosRoot 下，跨场景保留
```

按模块类型缓存；节点被外部销毁会自动重建；模块表清空时一并销毁。

## 刷新体系

| 方式 | 适用 |
| --- | --- |
| `MonoBehaviour.Update` | 普通表现脚本 |
| Entity 集中刷新 | 实体实现 `IEntityTickable` 等，由 Entity 模块统一派发，支持组冻结与个体暂停 |
| 全局事件 | `CosmosEntry.TickRefreshHandler` / `FixedRefreshHandler` / `LateRefreshHandler` / `ElapseRefreshHandler` |
| `TickTimer` | 需要独立计时器的逻辑 |

实体刷新链：

```
MonoGameManager.Update
 └→ GameManager.OnRefresh
     └→ EntityManager.OnUpdate
         └→ Entity.Refresh
             └→ IEntityTickable.OnEntityTick    // 一次接口调用，无反射
```

## 线程

- 框架轮询全部在主线程；
- 后台线程回调统一走 `UnityMainThread`：

```csharp
UnityMainThread.Post(() => { /* 主线程执行 */ });
UnityMainThread.Send(() => { /* 主线程执行并等待，超时抛异常 */ });
UnityMainThread.IsMainThread;
```

`MonoGameManager.Update` 每帧 `Drain()` 队列；无 `MonoGameManager` 的宿主需自行调用。

## 常见时序问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `OnInitialization` 里取不到某模块 | 该模块优先级更大，尚未注册 | 移到 `OnPreparatory` |
| 自定义模块没被启动 | 程序集未引用框架 / 未标注 `[Module]` / 已用 `LaunchModules` | 检查启动方式 |
| 启动抛 `AggregateException` | 某个模块初始化失败 | 看内部异常与堆栈 |
| 模块覆盖了内置实现却没生效 | 重复契约已报错 | 删掉重复模块或用 `LaunchModules` |
