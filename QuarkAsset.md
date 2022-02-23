# QuarkAsset 
## QuarkAsset资源管理方案
  ### QuarkAsset简介
   * QuarkAsset是一套Unity资源管理热更新方案。方案内含Editor模式与AssetBundle模式。Editor模式可用于开发阶段快速迭代资源，且无需打包即可直接获取资源。AssetBundle模式可在Editor下进行测试，并在打包后加载AB资源。
   * Quark加载资源时，无需传入完整的资源地址，只需使用资源名即可获取指定资源。资源名称区分大小写。若资源名称重复，则使用文件后缀名进行区分。如项目中同时存在名为"MyPic"的图片资源，其中一张图片为png，另一张为jpg，则加载时使用"MyPic.jpg"即可加载到指定的图片资源。
  ### QuarkAsset使用
   * 菜单栏Window->Cosmos->QuarkAsset打开Quark编辑器面板。若当前无Dataset，则点击"CreateDataset"按钮生成。Dataset表示资源集合，AB打包时会读取Dataset中的文件夹路径，将最高级别的文件夹默认设置为一个AB包。打包过程中AB包之间的依赖会由Quark自行分析并记录，用户无需考虑依赖包的加载，Quark会解决。![](https://github.com/DonnYep/CosmosFramework/blob/V1.1/Images/Quark/QuarkConfig-None.png)