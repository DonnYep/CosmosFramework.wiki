# QuarkAsset简介
   * QuarkAsset是一套Unity资源热更新管理方案。支持网络AB下载、断点续传、StreamingAssets目录AB本地调试、Editor环境AssetDatabase全Asset目录资源加载。
   * Editor开发阶段使用AssetDatabase模式，无需对资源进行AB打包，减少AB构建造成的时间成本。测试AB时可使用BuiltAssetBundle模式对AB资源进行调试。调试时可使用本地StreamingAssets目录加载，亦可通过URL网络下载并加载AB资源。
   * 相对于传统AB资源加载时需要传入完整的相对路径的做法，Quark加载资源时无需传入AB的完整路径，只需要通过资源名即可完成加载。资源名称区分大小写。若资源名称重复，则使用文件后缀名进行区分。加载通过Quark打包的AB资源时，用户无需考虑资源互相依赖的问题，Quark在AB打包时已经在底层做了处理。用户实际只需要通过API加载所需资源即可。当项目中存在"MyPic.jpg"与MyPic.png的图片资源时，则通过"MyPic.jpg"完整名称对指定图片资源进行加载。
  # Quark使用
  ## Quark资源编辑器
   - Quark编辑器打开方式：菜单栏Window->Cosmos->QuarkAsset。
   ### Quark编辑器面板
   ### QuarkDatasetBuilder面板
   #### QuarkDatasetBuilder
   ![](https://github.com/DonnYep/CosmosFramework/blob/master/Images/Quark/QuarkBuilder-AssetDataset-AB.png) 
   - 此Tab用于Editor模式，在不打包AB的情况下，快速构建资源加载。
   - CreateDataset按钮：当本地不存在QuarkAssetDataset这个ScriptableObject文件对象时，点击会自动生成。此SO是用于Editor资源加载、AB构建的凭证文件。
   - UnderAssetsDirectory按钮：勾选此按钮，则会将Asset目录下的所有文件都作为资源加载的目标。AB打包时会根据Asset下的根目录结构进行AB分包处理。
   - GenerateAssetPath按钮：勾选此项，在按下Build后，会自动生成一个含有资源路径的cs脚本文件。不建议勾选。
   - SortAssetObjectList按钮：此按钮用于Build结束后，对QuarkAssetDataset这个ScriptableObject文件中的对象资源进行名称排序。(没必要勾选)
   - SortAssetBundles按钮：此按钮会在Build结束后，对AssetBundle目录下的文件夹进行名称排序。(没必要勾选)
   - Build按钮：在拥有QuarkAssetDataset的情况下，点击会对被选中的文件夹进行资源构建。被选择的文件夹中的所有文件会被读取识别并记录到QuarkAssetDataset这个文件中。当文件出现了移除更新替换等操作时，只需要重新Build即可。
   - Clear按钮：按下，则清空QuarkAssetDataset文件中所有记录的内容。
   - 添加文件夹：选择目标文件夹，拖拽至下方深色的区域，完成。被拖拽的文件夹会在AssetBundleBuilder面板中的Build结束后被自动划分为一个AB包。因此添加文件夹就等于添加AB。
   - 删除文件夹：选中目标文件夹，邮件，弹出菜单，删除。
   ### AssetBundleBuilder面板
   #### AssetBundleBuilder
   ![](https://github.com/DonnYep/CosmosFramework/blob/master/Images/Quark/QuarkBuilder-AssetBundle-AB.png)
   - BuildTarget：AB打包的目标平台。
   - OutputPath：AB打包的输出路径。输出路径与Assets文件夹目录相同级别，为AB打包后，资源输出的地址。
   - WithoutManifest：默认勾选。不勾选则会生成每个AB所对应的Manifest文件。由于Quark已经做了AB关联处理，因此在实际应用时不需要生成Manifest。
   - ClearOutputFolders：默认勾选。在Build AB之前清空旧的生成目录。
   - CopyToStreamingAssets：AB构建完成后，将构建完成的AB拷贝到StreamingAssets目录。
   - Build按钮：对AB进行构建。
   - UseOffsetEncryption：使用偏移加密。点击后，AB打包时会自动对包体进行位移，以达到加密的效果。
   - 注意：QuarkDatasetBuilder中，示例图中，Audio，Material，Model，Photo...等文件夹在Build之后成为一个AB文件。AB之间的依赖关系由Quark自动处理。因此颗粒度需要用户自主控制。

## Quark在Runtime使用
  ### ![](https://github.com/DonnYep/CosmosFramework/blob/master/Images/Quark/QuarkConfig-AssetDatabase.png)
  #### Runtime模式请使用QuarkResources类进行加载。
  #### AssetDatabase模式
  - 在游戏入口处添加QuarkConfig脚本。Editor模式使用AssetDatabase模式，将构建好的文件拖入QuarkAssetDataset中，运行Unity即可进行加载。
  #### BuiltAssetBundle模式
  - 当AB在本地StreamingAssets目录下时，则可将QuarkBuildPath选中为StreamingAssets。
  - 当AB在网络端，需要测试下载时，将QuarkBuildPath选择为URL，并填入URL地址。下载到的路径分为沙盒路径与自定义路径，沙盒路径可添加相对地址。自定义路径需要传入绝地地址。移动端建议使用沙盒路径。
  - Quark选用了偏移加密。此加密方案具有官方API直接支持，性能好的优势。此方案防小白不防大神。

## Quark配合CosmosFramework框架中的Resource模块使用
  - 请参考案例部分的QuarkLoader。
 