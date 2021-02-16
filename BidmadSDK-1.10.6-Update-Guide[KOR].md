## (Android) BidmadSDK 1.10.6 업데이트 가이드

-------

1.10.6 버전에서 Android 11 지원을 위해 Ad Network 라이브러리가 업데이트 되었습니다.<br> 
*최신 버전에서 제공되는 라이브러리들은 AndroidX를 지원하므로 [마이그레이션 가이드](https://github.com/bidmad/SDK/wiki/AndroidX-Support-Library-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EC%9A%94%EC%B2%AD)에 따라 프로젝트를 AndroidX로 마이그레이션 부탁 드립니다.

--------

### **_Android Studio Project_**

1. CaulySDK 업데이트(CaulySDK.aar은 [샘플에서 다운로드](https://drive.google.com/file/d/1zjEQd8oIepy0oU9HcEBuvozbumdYCX8z/view))

   1) bidmadsdk module의 libs에 있는 CaulySDK-3.5.09를 CaulySDK-3.5.11로 교체
   2) bidmadsdk module의 build.gradle에서 아래와 같이 Cauly 정보를 변경.

   ```
           implementation(name: 'CaulySDK-3.5.11', ext: 'aar')
   ```

2. BidmadSDK 버전 업데이트
   1) build.gradle : app의 dependencies에서 bidmadSDK 버전을 1.10.6으로 변경

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.10.6'  //Androidx 사용자
   ```

----

### **_Unity Project_**

1. CaulySDK 업데이트(CaulySDK.aar은 [패키지에서 다운로드](https://drive.google.com/file/d/1SAUAhl3AQeWAN0BQD8WCy4sjgMjhv31f/view))
   Plugins > Android > CaulySDK-3.5.09를 CaulySDK-3.5.11로 교체
