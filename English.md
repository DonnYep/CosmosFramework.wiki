# CosmosFramework Wiki (English)

CosmosFramework is a medium-lightweight Unity framework: a unified module lifecycle, pluggable resource providers, centralized entity ticking, async/await support and multiple network channels — plus utilities, data structures and editor tools.

> This wiki is a **navigation and quick reference**. Full details live in the repository:
> [Manual (EN)](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/MANUAL_EN.md) ·
> [README (EN)](https://github.com/DonnYep/CosmosFramework/blob/dev/README_EN.md) ·
> [中文首页](Home)

## ⚠️ Breaking update

This release is **not backward compatible**:

- **Controller module removed**: entity ticking moved into Entity; `[TickRefresh]` / `[LateRefresh]` / `[FixedRefresh]` and `CosmosEntry.ControllerManager` are gone;
- **Entity contract**: `ShowEntity<T>(entityName)`; new `RegisterLogicEntity<T>` and `PauseEntityGroup`;
- **Module system**: `[Module]` defaults to priority `10000`, built-ins occupy `100~1300`, duplicate contracts fail at startup;
- **Module access**: `GetModule<T>()` throws when missing; use `TryGetModule<T>()` for optional modules;
- **Network**: old awaiter types removed; use `ConnectAsync` / `ReceiveDataAsync` / `WaitDisconnectedAsync`;
- **Event is reactive now**: `AddEvent` / `RemoveEvent` / `Dispatch` removed; use `Subscribe` (returns `IDisposable`) / `Publish` / `Observe`, with `Runtime/Base/Reactive` as the foundation.

## Quick start

```csharp
CosmosEntry.LaunchAppDomainModules();                       // built-ins + scan all assemblies
var ui = CosmosEntry.UIManager;                             // built-in module
var mine = CosmosEntry.GetModule<IInventoryManager>();      // custom module (throws when missing)

[Module(Priority = 150)]                                    // optional: default 10000
public class InventoryManager : Module, IInventoryManager { /* ... */ }
```

Entities:

```csharp
CosmosEntry.EntityManager.RegisterEntityAsync<EnemyEntity>(new EntityAssetInfo("Enemy"));
var enemy = CosmosEntry.EntityManager.ShowEntity<EnemyEntity>("Enemy");
CosmosEntry.EntityManager.RegisterLogicEntity<BattleLogic>("battle", "logic");  // no GameObject
```

## Pages

The Chinese pages are the complete reference; the English manual in the repository covers the same ground in depth.

| Page | Contents |
| --- | --- |
| [Home](Home) | Overview and navigation (Chinese) |
| [Quick-Start](Quick-Start) | Environment, launch, modules, entities |
| [Module-System](Module-System) | Lifecycle, priority, contracts, ticking, threading |
| [Built-in-Modules](Built-in-Modules) | 13 modules with APIs and samples |
| [Utilities](Utilities) | 15 static utility classes |
| [Foundation](Foundation) | Data structures, async, pools, singletons |
| [Architecture-and-Integration](Architecture-and-Integration) | MVC templates, providers, editor tools |
| [FAQ](FAQ) | Startup errors and runtime pitfalls |

## Environment

- Unity 2018+; .NET API 4.x (Unity 2021.3 LTS recommended);
- UPM git import: `https://github.com/DonnYep/CosmosFramework.git#v1.3_upm`.
