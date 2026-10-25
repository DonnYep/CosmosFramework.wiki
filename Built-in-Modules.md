# 内置模块

13 个内置模块，契约都在 `Modules/<Name>/I<Name>Manager.cs`。下面只列**常用 API**，完整签名看接口文件或[使用手册](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/MANUAL.md)。

---

## Event（响应式事件中心）

契约 `IEventManager`；参数继承 `GameEventArgs`。`Subscribe` 返回 `IDisposable`，`Observe<T>()` 可接操作符。

```csharp
public class LoginEventArgs : GameEventArgs
{
    public string Account;
    public override void Release() { Account = null; }
}

var subscription = CosmosEntry.EventManager.Subscribe<LoginEventArgs>(OnLogin);
CosmosEntry.EventManager.Publish(new LoginEventArgs { Account = "a" });
subscription.Dispose();     // 退订

// 事件流 + 操作符
CosmosEntry.EventManager.Observe<LoginEventArgs>()
    .Where(args => !string.IsNullOrEmpty(args.Account))
    .Subscribe(OnLogin);
```

API：`Subscribe<T>` / `Publish<T>` / `Observe<T>` / `HasEvent<T>` / `GetEventInfo<T>` / `RemoveAllEvents`。
响应式基座见 [响应式](Reactive)。

---

## Resource（资源）

契约 `IResourceManager`；核心是**可插拔 Provider**，模块不依赖任何资源库。

```csharp
CosmosEntry.ResourceManager.SetProvider("AssetDatabase");          // 编辑器兜底
var prefab = await CosmosEntry.ResourceManager.LoadPrefabAsync("EntityPlayer", true);
var handle = CosmosEntry.ResourceManager.InstantiateHandle("Prefabs/Cube", parent);
var go = handle.WaitForCompletion();
CosmosEntry.ResourceManager.UnloadAsset("EntityPlayer");
```

- 句柄 API：`InstantiateHandle` / `LoadSceneHandle`（`WaitForCompletion()` / `Task`）；
- 协程 API：`LoadPrefabAsync` / `LoadAssetAsync` / `LoadSceneAsync`（可 `await`）；
- 诊断：`DiagnosticsEnabled` / `LoadRecords` / `GenerateDiagnosticsReport()`。

---

## WebRequest（HTTP）

契约 `IWebRequestManager`；句柄带超时、重试、优先级与取消。

```csharp
var handle = CosmosEntry.WebRequestManager.AddDownloadTextTaskAsync(url, timeoutSeconds: 10, retryCount: 2);
string text = handle.WaitForCompletion();
handle.Cancel();
```

要**数据**用本模块；要**文件**用 Download。

---

## DataTable（数据表）

契约 `IDataTableManager`；行只读共享，数组 + 主键索引。

```csharp
CosmosEntry.DataTableManager.ReadDataTableAssetAsync(new DataTableAssetInfo("item"), "item");
var table = (DataTable<ItemRow>)CosmosEntry.DataTableManager.GetDataTable("item");
var row = table.GetRowData(1001);
foreach (var r in table.Rows) { }
```

API：`ReadDataTableAssetAsync` / `ReloadDataTableAsync` / `GetDataTable` / `IsDataTableLoaded` / `ReleaseDataTable`。

---

## ObjectPool（对象池）

契约 `IObjectPoolManager`；按名字注册，绑定预制体，支持过期回收。

```csharp
var pool = CosmosEntry.ObjectPoolManager.RegisterObjectPool("bullet", bulletPrefab) as ObjectPool;
var go = pool.Spawn();
pool.Despawn(go);
CosmosEntry.ObjectPoolManager.DeregisterObjectPool("bullet");
```

> 注意：`Spawn()` 在具体类 `ObjectPool` 上，`IObjectPool` 接口未暴露。

---

## Entity（实体：存活 + 集中刷新）

契约 `IEntityManager`；两种载体：`EntityObject`（持有 GameObject）与 `EntityLogic`（纯 C#）。

```csharp
CosmosEntry.EntityManager.RegisterEntityAsync<EnemyEntity>(new EntityAssetInfo("Enemy"));
var e = CosmosEntry.EntityManager.ShowEntity<EnemyEntity>("Enemy");

CosmosEntry.EntityManager.RegisterLogicEntity<BattleLogic>("battle", "logic");
var logic = CosmosEntry.EntityManager.ShowEntity<BattleLogic>("battle");

CosmosEntry.EntityManager.PauseEntityGroup("monsters");
```

刷新：实现 `IEntityTickable` / `IEntityFixedTickable` / `IEntityLateTickable`。
暂停：`IEntityObject.Paused`（个体）与 `PauseEntityGroup`（组）取并集。
细节见[实体文档](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/ENTITY.md)。

---

## UI（界面）

契约 `IUIManager`；界面实现 `IUIForm`（`OnInit/OnOpen/OnClose/OnRelease/OnFocusGained/OnFocusLost`）。

```csharp
var canvas = await CosmosEntry.ResourceManager.LoadPrefabAsync("UICanvas", true);
CosmosEntry.UIManager.SetUIFormAssetHelper(new UGUIAssetHelper(canvas.transform));
await CosmosEntry.UIManager.OpenUIFormAsync<InventoryPanel>(new UIAssetInfo("InventoryPanel"));
CosmosEntry.UIManager.PeekUIForm("InventoryPanel", out var form);
CosmosEntry.UIManager.DeactiveUIForm("InventoryPanel");
```

必须**先**设置 `IUIFormAssetHelper` 再打开界面，否则界面没有父节点。

---

## Audio（音频）

契约 `IAudioManager`；注册音效 → 播放返回 `serialId` → 按 id 控制；支持组、淡入淡出、抢占。

```csharp
CosmosEntry.AudioManager.RegisterAudioAsset("bgm_01");
int id = CosmosEntry.AudioManager.PlayAudio("bgm_01", AudioParams.Default);
CosmosEntry.AudioManager.StopAudio(id, fadeOutSeconds: 0.5f);

var group = CosmosEntry.AudioManager.AddAudioGroup("SFX");
CosmosEntry.AudioManager.PauseAllAudios(0.2f);
```

`AudioParams`：`PlayTime` / `Loop` / `Priority` / `Volume` / `Pitch` / `StereoPan` / `SpatialBlend` / `MaxDistance` / `FadeInSeconds`。

---

## Input（输入）

契约 `IInputManager`；虚拟轴 / 虚拟按钮 + 可替换 `IInputHelper`。

```csharp
CosmosEntry.InputManager.SetInputHelper(new StandardInputHelper());
float h = CosmosEntry.InputManager.GetAxis(InputAxisType._Horizontal);
if (CosmosEntry.InputManager.GetButtonDown(InputButtonType._MouseLeft)) { }

CosmosEntry.InputManager.PushInputBlock(this);   // 弹窗时屏蔽输入
CosmosEntry.InputManager.PopInputBlock(this);
```

---

## FSM（状态机）

契约 `IFSMManager`；状态继承 `FSMState<T>`。

```csharp
public class IdleState : FSMState<Player>
{
    public override void OnStateEnter(IFSM<Player> fsm) { }
    public override void OnStateStay(IFSM<Player> fsm) { }
    public override void OnStateExit(IFSM<Player> fsm) { }
}

var fsm = CosmosEntry.FSMManager.CreateFSM(this, new IdleState(), new RunState());
fsm.ChangeState<RunState>();
```

`FSMState<T>` 还提供 `AddTransition` / `RefreshTransition`；`IFSM<T>` 提供 `ChangeState` / `HasState` / `PeekState` / `OnStateChange`。

---

## Procedure（流程节点）

契约 `IProcedureManager`；把启动 / 登录 / 进场景拆成节点。

```csharp
public class BootState : ProcedureNode
{
    public override void OnInit(ProcedureProcessor p) { }
    public override void OnEnter(ProcedureProcessor p) { }
    public override void OnUpdate(ProcedureProcessor p) { }
    public override void OnExit(ProcedureProcessor p) { }
    public override void OnDestroy(ProcedureProcessor p) { }
}

CosmosEntry.ProcedureManager.AddProcedureNodes(new BootState(), new LoginState());
CosmosEntry.ProcedureManager.RunProcedureNode<BootState>();
```

---

## Network（通道 + async 等待）

契约 `INetworkManager` 只负责通道注册与 Tick；协议实现在 `Assets/CosmosLibs`（KCP / TCP / SUDP / RUDP，独立程序集）。

```csharp
var channel = new TcpClientChannel("MAIN");
CosmosEntry.NetworkManager.AddChannel(channel);          // 必须注册，否则没人调 TickRefresh

await channel.ConnectAsync("127.0.0.1", 7777, ct);
var data = await channel.ReceiveDataAsync(ct);
await channel.WaitDisconnectedAsync(ct);
```

数据先到会进缓冲；断线 / 超时 / 取消都会正常结束等待。
细节见[网络通道异步](https://github.com/DonnYep/CosmosFramework/blob/dev/Docs/NETWORK_ASYNC.md)。

---

## Download（文件下载）

契约 `IDownloadManager`；支持断点续传、并发上限、暂停/恢复/取消。

```csharp
var id = CosmosEntry.DownloadManager.AddDownload(url, savePath, DownloadMode.Overwrite);
CosmosEntry.DownloadManager.LaunchDownload();
CosmosEntry.DownloadManager.PauseDownload();
bool found = CosmosEntry.DownloadManager.GetDownloadInfo(id, out var info);
```

---

## 模块选择速查

| 需求 | 用什么 |
| --- | --- |
| 要 JSON / 文本数据 | WebRequest |
| 要下载文件（大文件、可续传） | Download |
| 要场景内对象（模型/怪物/特效） | Entity（`EntityObject`） |
| 要纯逻辑对象（逻辑帧/服务器） | Entity（`EntityLogic`） |
| 要界面 | UI + Resource |
| 要音效/BGM | Audio |
| 要阶段流程（启动/登录） | Procedure |
| 要状态机 | FSM 或底座的 `BasicFsm` / `SimpleFsm` |
