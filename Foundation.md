# 基础底座

## 数据结构（`Base/DataStructure`）

| 分类 | 内容 |
| --- | --- |
| 池 | `Pool<T>`（队列式）、`ConcurrentPool<T>` |
| 字典 / 队列 | `BiDictionary` / `ConcurrentBiDictionary`、`LruDictionary`、`LimitedQueue`、`TinyLinkedList`、`LinkedNodeList` |
| 树 / 跳表 | `BinaryTree`、`SkipList`、`SkipNodeList`、`AOISkipList` |
| 空间 | `QuadTree` / `QuadTreeFix64`、`RectangleGrid` / `SquareGrid`、`AOIZone` / `AOIZoneFix64` |
| 寻路 | `AStar` 及 `Diagonal` / `Manhattan` / `Euclidean` 变体，均含 Fix64 版本 |
| 定点数 | `Fix64`（含 sin/cos LUT），用于确定性逻辑 |
| 几何 | `Rectangle` / `Square` / `Circle` / `Point2D` / `Vector2D`（含 Fix64 版） |
| 轻量 FSM | `BasicFsm` / `SimpleFsm`（不依赖模块，可单测） |
| 并发 | `AsyncLock` |

> Fix64 版本用于帧同步 / 服务器等需要确定性的场景，API 与浮点版本对称。

## 异步（`Base/Async`）

```csharp
await Async.NextFrame();
await Async.WaitForSeconds(1f);
await Async.WaitUntil(() => loaded);
await Async.WaitForTask(task);
```

- `OperationBase`：可驱动、可 abort、带优先级；
- `OperationSystem`：按优先级调度；
- `WaitOperations`：`WaitUntil` / `WaitWhile` / `WaitForSeconds` 等；
- 协程可 `await`（`AwaitableExtensions`），例如 `await someCoroutine`。

## 池

- `Pool<T>`：`Spawn` / `Despawn` / `Clear`；
- `ReferencePool`：`Acquire<T>()` / `Release(IReference)`，`IReference.Release()` 负责清空状态。

## 单例

| 类型 | 说明 |
| --- | --- |
| `Singleton<T>` | 纯 C# 单例 |
| `ConcurrentSingleton<T>` | 线程安全单例 |
| `MonoSingleton<T>` | MonoBehaviour 单例；首次访问自动创建并 `DontDestroyOnLoad` |

## 生命周期与其它

- `ILifecycle`：`OnInitialization / OnPreparatory / OnActive / OnPause / OnUnPause / OnRefresh / OnElapseRefresh / OnDeactive / OnRecycle / OnRenewal / OnTermination`；
- `EventCore`：事件内核（`EventManager` 的底座）；
- `DatasetBase`：数据集基类（配套编辑器面板）；
- `Constants`：全局常量；
- `TickTimer`：轻量定时器，需手动 `TickRefresh()`。
