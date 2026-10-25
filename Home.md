# CosmosFramework Wiki

CosmosFramework 是一款中轻量级 Unity 开发框架：统一模块生命周期、可插拔资源方案、集中式实体刷新、async/await 语法与多网络通道，并附带工具类、数据结构与编辑器工具。

> 本 Wiki 是**导航与速查**；完整细节以仓库文档为准：
> [使用手册](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/MANUAL.md) ·
> [README](https://github.com/DonnYep/CosmosFramework#readme) ·
> [English](English)

## 快速导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](Quick-Start) | 环境、导入、启动、取模块、写模块、用实体 |
| [模块系统](Module-System) | 生命周期、优先级、契约、取用语义、刷新体系、线程 |
| [内置模块](Built-in-Modules) | 13 个模块的定位、核心 API 与最小示例 |
| [工具类](Utilities) | 15 个静态工具分册与常用 API |
| [基础底座](Foundation) | 数据结构、异步、池、单例、扩展方法 |
| [响应式](Reactive) | Subject / ReactiveProperty / 操作符 / 组合释放 |
| [架构与集成](Architecture-and-Integration) | LiteMVC / PureMVC、资源 Provider、编辑器工具 |
| [常见问题](FAQ) | 启动报错、模块取不到、界面无父节点、网络 await 超时等 |
| [English](English) | English overview |

## ⚠️ 本次为破坏性更新

本版**不向后兼容**，升级前请确认：

- **Controller 模块已移除**：实体刷新并入 Entity，`[TickRefresh]` / `[LateRefresh]` / `[FixedRefresh]` 与 `CosmosEntry.ControllerManager` 全部删除；
- **Entity 契约调整**：`ShowEntity<T>(entityName)`；新增 `RegisterLogicEntity<T>`、`PauseEntityGroup`；
- **模块系统**：`[Module]` 默认优先级 `10000`，内置模块占 `100~1300`，重复契约启动报错；
- **取模块**：`GetModule<T>()` 未注册即抛异常，可选模块用 `TryGetModule<T>()`；
- **网络**：旧 awaiter 类型删除，改用 `ConnectAsync` / `ReceiveDataAsync` / `WaitDisconnectedAsync`；
- **Event 改为 reactive**：`AddEvent` / `RemoveEvent` / `Dispatch` 删除，改用 `Subscribe`（返回 `IDisposable`）/ `Publish` / `Observe`，并新增 `Runtime/Base/Reactive` 响应式基座。

完整清单：[README 破坏性更新](https://github.com/DonnYep/CosmosFramework#%E7%A0%B4%E5%9D%8F%E6%80%A7%E6%9B%B4%E6%96%B0)。

## 环境

- Unity 2018 及以上；.NET API 4.x（推荐 Unity 2021.3 LTS）；
- 遵循 unityPackage 规范，可放 `Packages` 目录，或 UPM Git 导入：
  `https://github.com/DonnYep/CosmosFramework.git#v1.3_upm`。

## 相关链接

- 仓库：https://github.com/DonnYep/CosmosFramework
- Hydrogen（TCP 库）：https://github.com/DonnYep/Hydrogen
- 示例：`Assets/Examples/`
- Issues：https://github.com/DonnYep/CosmosFramework/issues
