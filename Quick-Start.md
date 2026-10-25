# 快速开始

## 1. 环境与导入

- Unity 2018 及以上，.NET API 4.x（推荐 Unity 2021.3 LTS）；
- 本地导入：把 `Assets/CosmosFramework` 拷到工程 `Packages` 目录；
- Git 导入：`https://github.com/DonnYep/CosmosFramework.git#v1.3_upm`。

## 2. 启动

方式一（推荐）：启动场景里放置 `CosmosConfig` 组件，勾选 `launchAppDomainModules`，运行即启动。

方式二：代码启动（只调用一次）：

```csharp
CosmosEntry.LaunchAppDomainModules();                            // 内置 + 扫描所有程序集
CosmosEntry.LaunchAssemblyModules(typeof(MyModule).Assembly);    // 内置 + 指定程序集
CosmosEntry.LaunchModules(new MyModule(), new OtherModule());    // 完全手动（不含内置、不排序）
CosmosEntry.ReleaseLaunchedModules();                            // 终止全部模块
```

- 启动失败不会静默：异常会被收集，最后统一抛 `AggregateException`；
- 重复启动会被 `Launched` 守卫忽略并告警。

## 3. 取模块

```csharp
var ui = CosmosEntry.UIManager;                                   // 内置模块：强类型属性
var mine = CosmosEntry.GetModule<IInventoryManager>();            // 自定义模块：按契约接口取
if (CosmosEntry.TryGetModule<IOptionalManager>(out var opt)) { }  // 可选模块
```

- `GetModule<T>()` 未注册时抛 `InvalidOperationException`，不会返回 null；
- 自定义模块**必须按接口取**，按类名取会取不到。

## 4. 写一个模块

```csharp
public interface IInventoryManager : IModuleManager { void AddItem(int id, int count); }

[Module(Priority = 150)]                                   // 可省略：默认 10000，排在内置模块之后
public class InventoryManager : Module, IInventoryManager
{
    protected override void OnInitialization() { }         // 只能依赖更早的模块
    protected override void OnPreparatory() { }            // 跨模块依赖在这里取
    protected override void OnUpdate() { }                 // 自动进入每帧轮询
    protected override void OnTermination() { }
    public void AddItem(int id, int count) { }
}
```

要点：类名与接口名建议满足 `XxxManager` / `IXxxManager`；同一契约只能有一个模块。
细节见 [模块系统](Module-System) 与 [常见问题](FAQ)。

## 5. 用实体

```csharp
// 预制体实体（持有 GameObject）
CosmosEntry.EntityManager.RegisterEntityAsync<EnemyEntity>(new EntityAssetInfo("Enemy"));
var enemy = CosmosEntry.EntityManager.ShowEntity<EnemyEntity>("Enemy");
CosmosEntry.EntityManager.HideEntityObject(enemy);

// 逻辑实体（无 GameObject，用于逻辑帧 / 服务器算）
CosmosEntry.EntityManager.RegisterLogicEntity<BattleLogic>("battle", "logic");
var logic = CosmosEntry.EntityManager.ShowEntity<BattleLogic>("battle");

// 组冻结（UI 打开时冻场景）
CosmosEntry.EntityManager.PauseEntityGroup("monsters");
CosmosEntry.EntityManager.UnPauseEntityGroup("monsters");
```

让实体参与刷新：实现 `IEntityTickable`（固定帧 `IEntityFixedTickable`，帧末 `IEntityLateTickable`）：

```csharp
public class BulletEntity : EntityObject, IEntityTickable
{
    public void OnEntityTick(float deltaTime) { /* 推进 / 生命周期判定 */ }
}
```

## 6. 下一步

- [模块系统](Module-System)：优先级、契约、刷新与线程；
- [内置模块](Built-in-Modules)：资源、UI、音频、网络等怎么用；
- 完整示例：仓库 `Assets/Examples/`。
