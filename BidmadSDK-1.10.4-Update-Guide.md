## (Android) BidmadSDK 1.10.0 업데이트 가이드

-------

1.10.0 버전부터 BidmadSDK가 Maven Repository를 통해 배포됩니다.

이에 따라 Gradle에 선언된 Dependency에 대한 설정이 변경되었으므로 [샘플](https://github.com/bidmad/SDK/wiki/SDK)을 참고하시거나 가이드에 따라 변경 부탁 드립니다.
*가이드는 이전 버전(1.9.2)를 기준으로 작성되었습니다. 혹 가이드 내용과 다른 부분이 있다면 문의 부탁 드립니다.

--------

### **_Android Studio Project_**

1. build.gradle(Top level, project)의 allprojects 태그 안에 있는 maven repo 추가
   ```
   allprojects {
       repositories {
          ...
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters'} //ironsource
       }
   }
   ```
2. build.gradle(app level)에서 bidmadSDK version을 1.10.4로 변경
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.4' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.4'// androidx버전 사용자
   ```
----

### **_Unity Project_**

1. Gradle 파일 내 allprojects 태그 안에 있는 maven repo 추가
*2019.04 버전-baseProjectTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
   allprojects {
       repositories {
          ...
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters'} //ironsource
       }
   }
   ```
2. Gradle 파일 내 bidmadSDK version을 1.10.4로 변경
*2019.04 버전-launcherTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.4' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.4'// androidx버전 사용자
   ```