# 常见问题

## 启动阶段

### 启动抛 `AggregateException`

启动时收集了模块异常（初始化 / 激活 / 准备阶段）。看内部异常的堆栈定位到具体模块；
常见原因是该模块 `OnPreparatory` 里取的依赖模块没启动，或资源方案未配置。

### `Module contract : IXxxManager is not registered.`

`GetModule<T>()` 找不到对应模块。检查：

1. 是否已启动（`CosmosEntry.LaunchAppDomainModules()` 或 `CosmosConfig`）；
2. 模块所在程序集是否**直接引用**了框架程序集；
3. 类上是否有 `[Module]`；
4. 是否用了 `LaunchModules(...)` 但没把内置模块传进去；
5. 契约是否被别的模块占用（重复契约会启动报错，不会被覆盖）。

### `does not implement a contract derived from IModuleManager, skipped.`

模块没有实现任何 `IModuleManager` 派生接口（只实现了 `IModuleManager` 本身也不算），
或接口定义在别的程序集且未正确引用。

### `implements multiple module contracts (...) and none of them can be chosen unambiguously`

一个模块实现了多个 `IModuleManager` 派生接口，且命名都对不上。把目标契约改名为 `I{类名}`，或只保留一个契约。

### `the contract IXxxManager is already provided by YyyManager`

两个模块提供同一契约。删掉其中一个；若确实要替换内置实现，从 `BuiltinModuleRegistry` 移除内置项，
或用 `CosmosEntry.LaunchModules` 自行组织集合。

### `Built-in module : Xxx must declare a priority lower than 10000`

内置模块漏了 `[Module(Priority = ...)]`，或优先级与他人重复。到 `ModuleConstant` 分配一个未占用的值。

## 运行阶段

### 界面打开后没有父节点 / 不显示

`SetUIFormAssetHelper` 必须在**任何** `OpenUIFormAsync` 之前调用：

```csharp
var canvas = await CosmosEntry.ResourceManager.LoadPrefabAsync("UICanvas", true);
CosmosEntry.UIManager.SetUIFormAssetHelper(new UGUIAssetHelper(canvas.transform));
```

### 网络 `await` 一直等到超时

通道没有被驱动：`OnConnected / OnDataReceived / OnDisconnected` 只在 `TickRefresh()` 中产生。

```csharp
CosmosEntry.NetworkManager.AddChannel(channel);   // 或自己在 Update 里 channel.TickRefresh()
```

### 实体实现了 `IEntityTickable` 却不刷新

1. 接口是否实现完整（`OnEntityTick(float)`）；
2. 实体是否 **已显示**（`ShowEntity<T>` 之后才进入刷新列表）；
3. 是否被组冻结或个体暂停（`Paused`）；
4. 是否误写了 `MonoBehaviour.Update`（两者不要混用）。

### 后台线程调用 Unity API 报错

把回调切回主线程：

```csharp
UnityMainThread.Post(() => { /* 安全 */ });
UnityMainThread.Send(() => { /* 需要等待结果时 */ });
```

网络通道的等待器已内置该兜底。

### `ObjectPool` 找不到 `Spawn()`

`Spawn()` 在具体类 `ObjectPool` 上，`IObjectPool` 接口未暴露：

```csharp
var pool = CosmosEntry.ObjectPoolManager.RegisterObjectPool("bullet", prefab) as ObjectPool;
```

### 模块的 `OnInitialization` 里取不到其它模块

注册是逐个进行的，此时只有优先级更小的模块可用。把依赖解析移到 `OnPreparatory`。

### 切换场景后框架不工作

`MonoGameManager` 应常驻（`DontDestroyOnLoad`）。确认没有手动 `Destroy` 它，
也没有在场景里重复放置；框架启动后不要再次调用 `Launch*`。
