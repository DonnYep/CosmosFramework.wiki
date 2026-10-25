# 响应式（Reactive）

极简 reactive 基座，位于 `Runtime/Base/Reactive`，是 Event 模块与响应式状态的底座。

## 类型

| 类型 | 说明 |
| --- | --- |
| `Observable<T>` | 可观察序列基类；`Subscribe(Action<T>)` 及重载 |
| `AnonymousObservable<T>` | 用委托构造自定义流 |
| `Subject<T>` | 多播主体，兼作 `IObserver<T>`（`OnNext` / `OnError` / `OnCompleted`） |
| `ReactiveProperty<T>` | 响应式属性；赋值即推送（相同值跳过） |
| `IReadOnlyReactiveProperty<T>` | 只读视图 |
| `Disposable` | `Empty` / `Create(Action)` |
| `CompositeDisposable` | 句柄集合，统一释放订阅 |

操作符：`Where` / `Select` / `DistinctUntilChanged`（扩展方法，可链式组合）。

## 语义

| 场景 | 行为 |
| --- | --- |
| 订阅 | 返回 `IDisposable`，释放即退订 |
| 派发中退订 | 安全 |
| 派发中新订阅 | 本轮不触发，下一轮生效 |
| 完成 / 出错后订阅 | 立即收到对应信号 |
| 观察者抛异常 | 向 `OnNext` 调用方传播 |
| `ReactiveProperty` 订阅 | 先注册，再立即推送当前值 |
| 相同值 | 默认不推送，可传自定义 `IEqualityComparer<T>` |

## 用法

### 属性

```csharp
public readonly ReactiveProperty<int> Hp = new ReactiveProperty<int>(100);

// 订阅立即收到 100
var subscription = Hp.Subscribe(hp => hpText.text = hp.ToString());
Hp.Value = 80;                    // 推送
Hp.SetValueWithoutNotify(60);     // 静默设置
subscription.Dispose();
```

### 事件流

```csharp
var source = new Subject<int>();
var subscription = source
    .Where(v => v % 2 == 0)
    .Select(v => v * 10)
    .DistinctUntilChanged()
    .Subscribe(v => Debug.Log(v));
```

### 生命周期统一释放

```csharp
readonly CompositeDisposable subscriptions = new CompositeDisposable();

void Start()
{
    subscriptions.Add(CosmosEntry.EventManager
        .Observe<LoginEventArgs>()
        .Subscribe(OnLogin));
    subscriptions.Add(model.Hp.Subscribe(OnHpChanged));
}
void OnDestroy() => subscriptions.Dispose();
```

## 边界

- 不含调度器与时间操作符（节流 / 防抖 / 延时）；
- 派发是同步调用，观察者里的耗时逻辑会阻塞发布方；
- 引用类型去重默认按引用相等，需要值语义时传入自定义比较器。
