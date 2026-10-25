# 工具类

均为 `Cosmos.Utility` 下的静态分册，直接调用，无需初始化（Debug / Json 可选装帮助体）。

| 分册 | 用途 | 常用 API |
| --- | --- | --- |
| `Utility.Text` | 字符串 | `IsStringValid` / `Combine` / `FormatCombine` / `GenerateRandomString` / `GetUTF8Length` / `Replace` / `StringSplit` |
| `Utility.IO` | 文件与目录 | `ReadTextFileContent` / `WriteTextFile` / `ReadBinaryFile` / `CopyDirectory` / `GetAllFilesRecursively` / `GetFileSize` / `GenerateFileMD5` / `CombineURL` |
| `Utility.Time` | 时间与时间戳 | `MillisecondTimeStamp` / `SecondNow` / `TimestampToDateTime` / `GetStartOfDay` / `GetTotalHours` / `GetWeekTime` |
| `Utility.Converter` | 字节/对象/十六进制 | `Object2Bytes` / `ConvertToHexString` / `FormatBytes` / `EncodeToBase64` |
| `Utility.Compression` | 压缩 | `CompressString` / `DecompressBytes` / `CreateZipFromDirectory` / `ExtractZipToDirectory` |
| `Utility.Encryption` | 摘要与加解密 | `MD5Encrypt` / `GenerateHexMD5` / `HmacSHA256` / `AESEncrypt` / `AESDecrypt` / `XorEncrypt` / `GUID` |
| `Utility.Algorithm` | 算法与随机 | `BinarySearch` / `Shuffle` / `Disrupt` / `SortByAscending` / `RandomRange` / `RandomNormalDistribution` |
| `Utility.Assert` | 断言 | `NotNull` / `IsNull` / `Predicate` / `State` / `ExceptionCatcher` |
| `Utility.Debug` | 日志 | `LogInfo` / `LogWarning` / `LogError` / `SetHelper` / `DisableDebugLog` |
| `Utility.Json` | JSON | `ToJson` / `ToObject` / `BytesToObject` / `SetHelper` |
| `Utility.Net` | 网络辅助 | `IsRequestSucceeded` / `GetContentLength` / `GetLocalIPv4Address` / `GetPublicIPAddress` / `PingURI` |
| `Utility.Unity` | Unity 辅助 | `DestroyObject` / `FindSceneGameObject` / `CameraScreenshotAsTexture` / `GetRandomPointInCircle` / `DrawCircleXZ` / `PostToUnityThread` / 协程任务 |
| `Utility.Assembly` | 反射 | `GetDerivedTypes` / `GetInstancesByAttribute` / `GetPropertyValue` / `SetFieldValue` / `InvokeMethod` |
| `Utility.Program` | 进程 | `StartProcess` / `GetMemoryUsage` |

## 示例

```csharp
// 字符串与路径
if (!Utility.Text.IsStringValid(name)) return;
var text = Utility.Text.FormatCombine("player/", id, "/avatar");

// 文件读写 + JSON
Utility.IO.WriteTextFile(path, Utility.Json.ToJson(data));
var loaded = Utility.Json.ToObject<SaveData>(Utility.IO.ReadTextFileContent(path));

// 时间
var now = Utility.Time.MillisecondTimeStamp();
var startOfDay = Utility.Time.GetStartOfDay(DateTime.Now);

// 摘要
var md5 = Utility.Encryption.GenerateHexMD5(bytes);

// 随机与洗牌
var list = new List<int> { 1, 2, 3 };
list.Shuffle();
```

## 扩展方法

`Base/Extensions` 按目标分组，常用：

| 分组 | 示例 |
| --- | --- |
| 对象 | `obj.As<T>()`（安全转换）、`obj.CastTo<T>()`（强制转换） |
| 集合 | `ListExts` / `IEnumerableExts` / `IDictionaryExts` / `QueueExts` / `StackExts` |
| Unity | `GameObjectExts`（`GetOrAddComponent`）、`TransformExts`（`SetAndAlignParent`）、`ComponentExts`、`UGUIExts`、`CameraExts`、`TextureExts` |
| 反射/文件 | `TypeExts` / `FileExts` |
