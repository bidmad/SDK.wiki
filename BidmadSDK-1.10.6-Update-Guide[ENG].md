## (Android) BidmadSDK 1.10.6 Update Guide

-------

The Ad Network library has been updated to support Android 11 from version 1.10.6.
*The libraries provided in the latest version support AndroidX, so please follow [the migration guide](https://github.com/bidmad/SDK/wiki/AndroidX-Support-Library-migration-request) to migrate your project to AndroidX.

--------

### **_Android Studio Project_**

1. CaulySDK Update (CaulySDK.aar is [download from sample](https://drive.google.com/file/d/1zjEQd8oIepy0oU9HcEBuvozbumdYCX8z/view))

   1) Replace CaulySDK-3.5.09 in libs of bidmadsdk modul with CaulySDK-3.5.11
   2) Change Cauly information as below in build.gradle of bidmadsdk modul.

   ```
           implementation(name: 'CaulySDK-3.5.11', ext: 'aar')
   ```

2. BidmadSDK Version Update
   1) Change the bidmadSDK version to 1.10.6 in build.gradle : app dependencies

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.10.6'  //Androidx User
   ```

----

### **_Unity Project_**

1. CaulySDK 업데이트(CaulySDK.aar은 [패키지에서 다운로드](https://drive.google.com/file/d/1SAUAhl3AQeWAN0BQD8WCy4sjgMjhv31f/view))
   Plugins > Android > CaulySDK-3.5.09를 CaulySDK-3.5.11로 교체
