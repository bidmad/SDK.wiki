## (Android) BidmadSDK 1.10.0 업데이트 가이드

-------

1.10.6 버전에서 Android 11 지원을 위해 Ad Network 라이브러리가 업데이트 되었습니다. 
*최신 버전에서 제공되는 라이브러리들은 AndroidX를 지원하므로 마이그레이션 가이드에 따라 프로젝트를 AndroidX로 마이그레이션 부탁 드립니다.

--------

### **_Android Studio Project_**

1. Cauly aar 교체

   1) bidmadsdk modul의 libs에 있는 CaulySDK-3.5.09를 CaulySDK-3.5.11로 교체

   ```
           implementation(name: 'CaulySDK-3.5.11', ext: 'aar')
   ```

2. build.gradle : app의 dependencies에서 bidmadSDK 버전을 1.10.6으로 변경

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.10.6'  //Androidx 사용자
   ```

----

### **_Unity Project_**

1. Cauly aar 교체
   *Android 버전 SDK 사용자
