# 架构与集成

## 架构模板（`Runtime/Architeture`）

| 模板 | 组成 | 适用 |
| --- | --- | --- |
| LiteMVC | `Model` / `View` / `Controller` + `CommandBinder` / `CommandPool` | 轻量、事件驱动 |
| PureMVC | `Model` / `View` / `Controller` + `Proxy` / `Mediator` / `Command` / `Notification` | 标准 PureMVC 分层 |

PureMVC 支持特性化注册：

```csharp
[MVCProxy]     // M 层
[MVCMediator]  // V 层
[MVCCommand]   // C 层

MVC.RegisterAttributedMVC(typeof(MyApp).Assembly);   // 在入口调用一次（支持多程序集）
```

两套模板与模块系统解耦，可单独使用（示例 `03_UI` 用 PureMVC）。

## 资源集成（`Runtime/Integrations`）

| 方案 | 实现 | 说明 |
| --- | --- | --- |
| Addressables | `AddressablesProvider` | Unity 官方可寻址资源 |
| YooAsset | `YooAssetProvider` | 包管理式资源 |
| QuarkAsset | `QuarkAssetProvider` | 轻量方案 |
| AssetDatabase | `Editor/ResourceFallback/AssetDatabaseProvider` | 编辑器兜底，无需构建产物 |

接入方式：

```csharp
CosmosEntry.ResourceManager.SetProvider("YooAsset", settings);          // 按名字切换
CosmosEntry.ResourceManager.RegisterProvider("MyProvider", () => new MyProvider());  // 注册自定义实现
```

Provider 契约（`IResourceProvider`）与能力位见[资源文档](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/RESOURCE.md)。

## 编辑器工具（`Editor`）

| 工具 | 位置 | 作用 |
| --- | --- | --- |
| CosmosConfig 面板 | `IndieEditor/CosmosConfig` | 可视化配置启动参数、帮助体、资源方案 |
| 脚本头生成 | `Tools/EditorConfig` | 新建脚本自动加文件头（`IScriptHeaderProvider`） |
| 层级查找 | `Tools/HierachyFinder` | 按名字/组件快速定位场景对象 |
| 搜索工具条 | `Tools/SearchToolBar` | AssetDatabase / GitHub 搜索 |
| 编辑器协程 | `EditorCoroutines` | 编辑器内 coroutine |
| 数据集面板 | `IndieEditor/DatasetBase` | `DatasetBase` 可视化编辑 |
| 模块窗口基类 | `ModuleEditor/Base` | 自定义模块调试窗口基类 |
| AssetBundle 命令 | `Command/AssetBundleCommand` | 构建 AssetBundle |
| 快捷命令 | `Command/ShortcutCommand` | 常用菜单项 |

运行时的模块调试窗口：`Runtime/ModulesDebuger/ModuleDebugWindow.cs`。

## 第三方库

| 库 | 用途 | 位置 |
| --- | --- | --- |
| Hydrogen | TCP | `Runtime/3rdParty/Hydrogen` |
| LitJson | JSON | `Runtime/3rdParty/LitJson` |
| KCP / TCP / SUDP / RUDP | 网络协议实现 | `Assets/CosmosLibs`（独立程序集，不属于框架本体） |
