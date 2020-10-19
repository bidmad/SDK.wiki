## (Android) BidmadSDK 1.10.4 업데이트 가이드

-------

1.10.4 버전에서 ironsource Network를 지원하게 됨에 따라 gradle 설정 부분에 변경이 발생하였습니다.<br>
1.10.4 버전으로 업데이트 하시는 고객님들께서는 아래의 절차에 따라 gradle 설정을 변경 부탁 드립니다.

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

1. Gradle 파일 내 allprojects 태그 안에 있는 maven repo 추가<br>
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
2. Gradle 파일 내 bidmadSDK version을 1.10.4로 변경<br>
*2019.04 버전-launcherTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.4' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.4'// androidx버전 사용자
   ```