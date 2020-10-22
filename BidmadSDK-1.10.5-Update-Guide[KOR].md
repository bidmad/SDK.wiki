## (Android) BidmadSDK 1.10.5 업데이트 가이드

-------

1.10.5 버전에서 Adfit Network를 지원하게 됨에 따라 gradle 설정 부분에 변경이 발생하였습니다.<br>
1.10.5 버전으로 업데이트 하시는 고객님들께서는 아래의 절차에 따라 gradle 설정을 변경 부탁 드립니다.

--------

### **_Android Studio Project_**

1. build.gradle(Top level, project)의 allprojects 태그 안에 있는 maven repo 추가
   ```
   allprojects {
       repositories {
          ...
          maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       }
   }
   ```
2. build.gradle(Top level, project)의 dependencies 태그 안에 있는 gradle plugin의 버전이 3.5.4보다 낮은 경우 업데이트<br>
*Android 버전 사용자의 경우 업데이트가 필요하지 않습니다.
   ```
      classpath 'com.android.tools.build:gradle:3.5.4'
   ```
3. build.gradle(app level)에서 bidmadSDK version을 1.10.5로 변경
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.5' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.5'// androidx버전 사용자
   ```
----

### **_Unity Project_**

1. Gradle 파일 내 allprojects 태그 안에 있는 maven repo 추가<br>
*2019.04 버전-baseProjectTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
   allprojects {
       repositories {
          ...
          maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       }
   }
   ```
2. Gradle 파일 내 buildscript > dependencies 태그에 선언된 gradle plugin의 버전이 3.5.4보다 낮은 경우 업데이트<br>
*Android 버전 사용자의 경우 업데이트가 필요하지 않습니다.<br>
*2019.04 버전-launcherTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
      dependencies {
           classpath 'com.android.tools.build:gradle:3.5.4'
      }
   ```
3. Unity gradle 버전이 5.4.1보다 낮은 경우 gradle lib 교체<br>
*Android 버전 사용자의 경우 버전을 변경할 필요가 없습니다.<br>
   1) Unity gradle lib 경로에서 gradle-core-x.x.x 버전 확인
   2) Android Studio를 이용하여 Gradle 5.4.1 버전을 다운로드
      -Android Studio 설치 후 빈 프로젝트를 생성, gradle-wrapper.properties파일을 이용하여 Gradle 5.4.1 다운로드
   3) Android Studio에 셋팅된 Gradle 경로로 진입하여 gradle 5.4.1 lib 폴더를 복사
   4) 사용하고 있는 Unity 버전 폴더 내 Gradle lib와 교체<br><br>
*Android Studio gradle 경로<br>
   &nbsp;&nbsp;$GradleUserHome/wrapper/dists/gradle-5.4.1-all/3221gyojl5jsh0helicew7rwx/gradle-5.4.1/lib<br>
*Unity gradle lib 경로<br>
   &nbsp;&nbsp;Unity\Hub\Editor\버전\PlaybackEngines\AndroidPlayer\Tools\gradle\lib

4. Gradle 파일 내 bidmadSDK version을 1.10.5로 변경
*2019.04 버전-launcherTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.5' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.5'// androidx버전 사용자
   ```