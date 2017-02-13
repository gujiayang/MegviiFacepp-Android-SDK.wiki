This tutorial is for developers using Android Studio. Please refer to [Deploy a Demo (Eclipse)](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo(Eclipse)) if you are using Eclipse.

1. Download Demo Source Code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```

2. Import Face SDK aar File
---

* Open Android Studiot, choose `Open an existing Android Studio project`, open `FaceppDemo` folder;

![Face++ project configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_024.png)

* Android Studio will then prompt that cannot find aar file, so the next step will be importing aar file;

* Copy the [compiled Face SDK aar file](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8) to `FaceppDemo/FaceppDemoUI/libs` folder: (The SDK downloaded from Face++ website contains compiled **Face SDK aar file**, which you can directly use)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_025.png)

* Copy algorithm model to `FaceppDemo/FaceppDemoUI/src/main/res/raw` folder.

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_026.png)

3. Set License Configuration
---

* Add Online Licensing Manager SDK

    * [Online Licensing version SDK] Copy compiled [Online Licensing Manager SDK](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK) aar file to `FaceppDemo/FaceppDemoUI/libs` folder: (The SDK downloaded from Face++ website contains compiled **Online Licensing Manager SDK aar file**, which you can directly use)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_033.png)

    * [Offline Licensing version SDK] Comment out the code about importing LicMgr SDK in `FaceppDemo/build.gradle`; And in `FaceppDemo/app/src/main/java/com/facepp/demo/LoadingActivity.java`, comment out the code after `if` block in `void network()` function;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_032.png)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_027.png)

* Add API_KEY and API_SECRET

    * [Online Licensing version SDK] Add your api_key and api_secret into `FaceppDemo/FaceppDemoUI/src/main/java/com/facepp/library/util/Util.java` (api_key and api_secret are credentials to use Face++ cloud services, which can be accessed in [Face++ Console](https://console.faceplusplus.com/dashboard); Check the [tutorial](https://console.faceplusplus.com/documents/5671789) to learn about how to get api_key and api_secret);

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_030.png)

    * [Offline Licensing version SDK] Assign null value `""` to API_KEY and API_SECRET in `FaceppDemo/FaceppDemoUI/src/main/java/com/facepp/library/util/Util.java`;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_031.png)

4. Set Bundle ID (ApplicationID)
---

* Set the bundle-id in this project as the one you submit in Face++ Console. For how to set bundle-id in Face++ Console, check the [tutorial](https://console.faceplusplus.com/documents/5671789);

* Set `appliactionId` in `FaceppDemo/app/build.gradle(Module.app)` as corresponding bundle-id, then sync gradle configurations;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_028.png)

5. Run Demo App
---

Connect your device with computer, click run button, you will then be able to run demo app on your device.

![Face++ Demo run](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_029.png)

6. Next Step
---

Congratulations! You've finished this tutorial. You can refer to [Face++ Android SDK API](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/Facepp-Android-API), to learn more about how to use Face++ algorithms to power your applications.
