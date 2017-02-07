1. Download project SDK source code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```

注：如果你使用的版本不是最新版本，请查看 [tags](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/tags) 选择对应的版本。

2. Download Face++ Face SDK
---

登录 [Face++ 官网](https://www.faceplusplus.com.cn/) 选择人脸识别 > SDK > Android，下载 Android SDK。（对于非联网授权的用户，会直接从客服那儿获取到 SDK）
<br>![下载 Face++ 人脸 SDK](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_001.png)

(_注：从官网下载的 SDK 中已经有一个编译好的静态库，如果你想直接学习如何运行 Demo，也可以跳过以下打包的步骤，直接 [运行一个 Demo](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) 来学习如何使用该 SDK 包，来做一个简单功能的人脸检测 APP_)

3. 导入 so 库
---

* 打开 Android Studio，选择 Open an existing Android Studio project，选择你下载 SDK 源码的目录（AS 的反应速度比较慢，您可以多等一会儿），选择 MGFaceppSDK 目录，点击 OK；
<br>![Face++ 导入](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_019.png)

* 在等待一小会儿之后，Android Studio 就已经导入了这个工程（注意：如果你的 ndk-build 不是通过 AS 安装的，则需要手动指定一下 ndk-build 的目录，选择 `local.properties` 加入一行 `ndk.dir=[your ndk-build dir]`），这时候你看到 gradle 运行并没有成功，这是由于我们还没有导入 so 库；

* 将从官网下载的 SDK 解压后，将 so 库拷贝到 `MGFaceppSDK/src/main/jni` 目录下，将 model（算法模型）文件也拷贝到指定目录下，格式如下图所示：
<br>![Face++ 导入 so](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_020.png)

* 导入 so 库后，点击右侧 gradle > refresh all Gradle projects，至此 so 库就导入成功了。
<br>![Face++ gradle refresh](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_021.png)

4. 打包 SDK
---

* SDK 可以打包成供 Android Studio 使用的 aar 包，或是供 Eclipse 使用的 jar + *.so 的包；
* 将右侧 gradle 功能展开后，双击 MGFaceppSDK > :MGFaceppSDK > Task > other > releaseAll 选项，gradle 就会自动开始编译了，需要再等待一段时间；
<br>![releaseAll](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_022.png)

* 编译完成后，我们在左侧的 Project 视图里就可以看到一个 release 文件夹，里面就是我们打包好的 SDK 了（由于依赖的原因，有的时候需要双击两次 releaseAll 选项才会打包出所有的 SDK）；可以看到在打包好的目录中，model（算法模型）也被打包进去了；
<br>![打包完成](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_023.png)

5. 下一步
---

* 完成静态库的打包后，你可以移步至 [运行一个 Demo](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) 来学习如何使用该 SDK 包，来做一个简单功能的人脸检测 APP。

