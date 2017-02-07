本页教程只适合使用 Android Studio 的开发者，如果您是使用 Eclipse 开发的，请移步至 [运行一个 Demo (Eclipse)](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo(Eclipse))。

1. 下载 Demo 源码
---

如果你还没有下载过源码，可以运行以下命令下载 Demo 源码。

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```

2. 添加人脸 SDK 的 aar 包
---

* 打开 Android Studio，选择 Open an existing Android Studio project，打开 `FaceppDemo` 目录；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_024.png)

* 在等待一小会儿之后， Android Studio 就成功打开了这个项目，这个时候会提示找不到 aar 包，你需要按照后续步骤导入 aar 包；

* 将已经[打包好的人脸 SDK 的 aar 包](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8) 拷贝到 `FaceppDemo/FaceppDemoUI/libs` 目录下；(_注：在官网下载的 SDK 包中也包含了已经编译好的**人脸 SDK 的 aar 包**，你也可以选择直接使_)
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_025.png)

* 将 model（算法模型）拷贝到 `FaceppDemo/FaceppDemoUI/src/main/res/raw` 目录下；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_026.png)

3. 配置授权管理
---

* 添加授权管理 SDK

    * 【对于联网授权的 SDK】将编译打包好的[联网授权管理 SDK](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK)的 aar 包拷贝到 `FaceppDemo/FaceppDemoUI/libs` 目录下；(_注：在官网下载的 SDK 包中也包含了已经编译好的**联网授权管理的 aar 包**，你也可以选择直接使_)
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_033.png)

    * 【对于非联网授权的 SDK】 将`FaceppDemo/build.gradle` 下导入联网授权 SDK 的代码注释掉；将 `FaceppDemo/app/src/main/java/com/facepp/demo/LoadingActivity.java` 代码中 `void network()` 函数 `if` 语句块后面的代码也都注释掉；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_032.png)
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_027.png)

* 添加 API_KEY 和 API_SECRET

    * 【对于联网授权的 SDK】 需要将 api_key 和 api_secret 填写到 `FaceppDemo/FaceppDemoUI/src/main/java/com/facepp/library/util/Util.java` 中（api_key 和 api_secret 是 Face++ 云服务的服务使用凭证，可以在 [Face++ 网站的控制台](https://console.faceplusplus.com.cn/dashboard)中申请获得，你也可以[查看教程](https://console.faceplusplus.com.cn/documents/5671789)学习如何申请 api_key 和 api_secret）；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_030.png)

    * 【对于非联网授权的 SDK】将 `FaceppDemo/FaceppDemoUI/src/main/java/com/facepp/library/util/Util.java` 中的 API_KEY 和 API_SECRET 赋值为空字符串 `""`；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_031.png)

4. 配置 Bundle ID（ApplicationID）
---

* 将项目中的 bundle-id，修改为与你在官网上设置的相同。如果你不会在官网上配置 bundle-id，可以[查看教程](https://console.faceplusplus.com.cn/documents/5671789)。

* 将 `FaceppDemo/app/build.gradle(Module.app)` 中的 `appliactionId` 字段修改为对应的 bundle-id，后同步 gradle 配置即可；
<br>![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_028.png)

5. 运行 Demo
---

将设备接到电脑上后，点击运行按钮，即可看到真机运行效果了。

![Face++ Demo 运行](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_029.png)

6. 下一步
---

恭喜你已经完成了入门教程，接下来你可以进一步学习 [Face++ Android SDK 的 API](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/Facepp-Android-API) 接口，更好的使用我们提供的人脸算法来进行开发，为你的 APP 添加智能的 AI。
