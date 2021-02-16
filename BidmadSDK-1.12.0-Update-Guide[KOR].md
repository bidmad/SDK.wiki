## (Android) BidmadSDK 1.12.0 업데이트 가이드

-------

1.12.0 버전 변경 사항<br>-신규 광고 타입 Offerwall 추가<br>-버그 수정<br>

아래 가이드에 따라 1.12.0 버전으로 업데이트 바랍니다.<br>

--------

### **_Android Studio Project_**

1. Build.gradle : App Level 파일 내 allprojects > repositories 태그에 아래 코드 추가<br>
   
   ```
        maven { url "https://tapjoy.bintray.com/maven" } //Tapjoy
   ```
3. BidmadSDK 버전 업데이트
   1) build.gradle : app의 dependencies에서 bidmadSDK 버전을 1.12.0으로 변경

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.12.0'  //Androidx 사용자
   ```

