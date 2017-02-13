This tutorial is for developers using Eclipse. Please refer to [Deploy a Demo](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) if you are using Android Studio.

1. Download Demo Source Code
---

* For Linux or Mac OS users, use the following command:

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```

* For Windows 7 (or later version) users, and who have a NTFS drive and have installed git-for-windows, turn to git-for-windows 的[Symbolic Links](https://github.com/git-for-windows/git/wiki/Symbolic-Links)，and use the following command:

```shell
git clone -c core.symlinks=true https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```
* For other Windows users, or those who perfer not to use git-for-windows Symbolic Links, use the following command. And then double click to run `project-copy.bat` in the `EclipseFaceppDemo/FaceppDemo/` folder, then run `project-copy.bat` in the `EclipseFaceppDemo/FaceppDemoUI/` folder:

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK.git
```

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_035.png)

2. Import Face SDK jar + *.so File
---

* Open Eclipse，choose `File > Import > Android > Existing Android Code Into Workspace`，choose `EclipseFaceppDemo` folder;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_041.png)

    * There will be two projects imported into Eclipse. FaceppDemoUI is a library project, while FaceppDemo is a project using this library, which only contains a launching page;
    * It is suggested that you reset the project name when importing project, in order to avoid name collision with existing workspace project;

* Copy the [compiled Face SDK jar + *.so file](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8) to `EclipseFaceppDemo/FaceppDemoUI/libs` folder; (`android-support-v4.jar` is contained by default. The SDK downloaded from Face++ website contains compiled **Face SDK jar + *.so file**, which you can directly use)

* Copy algorithm model to `EclipseFaceppDemo/FaceppDemoUI/res/raw` folder.

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_036.png)

3. Set License Configuration
---

* Add Online Licensing Manager SDK

    * [Online Licensing version SDK] Copy compiled [Online Licensing Manager SDK](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK) jar + \*.so file to `EclipseFaceppDemo/FaceppDemoUI/libs` folder; (The SDK downloaded from Face++ website contains compiled **Online Licensing Manager SDK aar file**, which you can directly use)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_034.png)

    * [Offline Licensing version SDK] Comment out the code after `if` block in `void network()` function in `EclipseFaceppDemo/FaceppDemo/src/com/facepp/demo/LoadingActivity.java`; (Also comment out code related to import)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_037.png)

* Add API_KEY and API_SECRET
    * [Online Licensing version SDK] Add your api_key and api_secret into `EclipseFaceppDemo/FaceppDemoUI/src/com/facepp/library/util/Util.java` (api_key and api_secret are credentials to use Face++ cloud services, which can be accessed in [Face++ Console](https://console.faceplusplus.com/dashboard); Check the [tutorial](https://console.faceplusplus.com/documents/5671789) to learn about how to get api_key and api_secret);

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_040.png)

    * [Offline Licensing version SDK] Assign null value `""` to API_KEY and API_SECRET in `EclipseFaceppDemo/FaceppDemoUI/src/com/facepp/library/util/Util.java`;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_039.png)

4. Set Bundle ID (ApplicationID)
---

* Set the bundle-id in this project as the one you submit in Face++ Console. For how to set bundle-id in Face++ Console, check the [tutorial](https://console.faceplusplus.com/documents/5671789);

* Set `package="..."` in `EclipseFaceppDemo/FaceppDemo/AndroidManifest.xml` as corresponding bundle-id, then sync gradle configurations;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_038.png)

5. Run Demo App
---

Connect your device with computer, click run button, you will then be able to run demo app on your device.

![Face++ Demo](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_029.png)

6. Next Step
---

Congratulations! You've finished this tutorial. You can refer to [Face++ Android SDK API](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/Facepp-Android-API), to learn more about how to use Face++ algorithms to power your applications.


