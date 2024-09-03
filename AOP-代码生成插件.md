### 1、说明

插件为目标类生成AOP辅助代码，包含以下功能：
- @AndroidAopReplaceClass 
- @AndroidAopMatchClassMethod 
- @AndroidAopModifyExtendsClass
- @AndroidAopCollectMethod

虽然有这样的插件，但也需要你了解本库的使用方法，来甄别挑选生成的代码，不要无脑复制～

### 2、安装插件

- [插件市场](https://plugins.jetbrains.com/plugin/25179-androidaop-code-viewer)，在 Android Studio 中搜索插件 **AndroidAOP Code Viewer** 安装即可
    - 👆插件市场需要审核不一定是最新版本 ![最新版本](https://img.shields.io/jetbrains/plugin/v/25179?label=插件市场最新版本&color=blue&style=flat)


- [点此下载插件](https://github.com/FlyJingFish/AndroidAOPPlugin/blob/master/out/artifacts/AndroidAOPPlugin_jar/AndroidAOPPlugin.jar?raw=true)，然后自行搜索如何安装本地插件
    - 👆此处下载链接保持最新版本 [![idea 插件版本](https://img.shields.io/github/v/tag/FlyJingFish/AndroidAOPPlugin?label=尝鲜插件版本&color=blue&style=flat)
](https://github.com/FlyJingFish/AndroidAOP/wiki/AOP-%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90%E6%8F%92%E4%BB%B6)

- 安装后 IDE 右侧会显示出名为 AOPCode 的插件

### 3、使用 

在你想要切入的代码上右击鼠标 -> 点击 AndroidAOP Code -> 右侧点击AOPCode查看生成的代码，如图：

![about](https://github.com/user-attachments/assets/e168ac99-2951-4f95-8474-e1ea895b6306)

### 4、特别说明

- 生成的 `@AndroidAopReplaceClass`、`@AndroidAopReplaceMethod` 和 `@AndroidAopMatchClassMethod` 代码中的类名和函数签名都是绝对正确的（[如有问题欢迎指正](https://github.com/FlyJingFish/AndroidAOPPlugin/issues/new)）。
- 生成的 `@AndroidAopReplaceMethod` Java 方法不包括 Kotlin 源代码的 suspend 函数
- 生成的 `@AndroidAopReplaceMethod` Kotlin 函数有可能有所偏差，需要你亲自比对一下。如: `可空 ?`、`是否Kotlin源代码的类型`
