## (Android) BidmadSDK 1.10.5 Update Guide

-------

As Adfit Network was supported in version 1.10.5, there was a change in the gradle configuration.<br>
If you are updating to version 1.10.5, please follow the procedure below to change the gradle setting.

--------

### **_Android Studio Project_**

1. Add maven repo inside allprojects tag in build.gradle(Top level, project)
   ```
   allprojects {
       repositories {
          ...
          maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       }
   }
   ```
2. Update when the version of gradle plugin in dependencies tag of build.gradle(Top level, project) is lower than 3.5.4<br>
*For Android version users, no update is required.
   ```
      classpath 'com.android.tools.build:gradle:3.5.4'
   ```
3. Change bidmadSDK version to 1.10.5 in build.gradle(app level)
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.5' // android Version User
      implementation 'com.adop.sdk:bidmad-androidx:1.10.5'// androidx Version User
   ```
----

### **_Unity Project_**

1. Add maven repo inside allprojects tag in Gradle file<br>
*2019.04 Version - baseProjectTemplate.gradle<br>
*Versions lower than 2019.04 - mainTemplate.gradle
   ```
   allprojects {
       repositories {
          ...
          maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       }
   }
   ```
2. Update when the version of the gradle plugin declared in the buildscript > dependencies tag in the gradle file is lower than 3.5.4<br>
*For Android version users, no update is required.<br>
*2019.04 Version - baseProjectTemplate.gradle<br>
*Versions lower than 2019.04 - mainTemplate.gradle
   ```
      dependencies {
           classpath 'com.android.tools.build:gradle:3.5.4'
      }
   ```
3. Replace gradle lib if Unity gradle version is lower than 5.4.1<br>
*For Android version users, no update is required.<br>
   1) Check gradle-core-x.x.x version in Unity gradle lib path
   2) Download Gradle 5.4.1 version using Android Studio
      -Create an empty project after installing Android Studio, and download Gradle 5.4.1 using gradle-wrapper.properties file
   3) Move the Gradle path set in Android Studio and copy the gradle 5.4.1 lib folder
   4) Replace with Gradle lib in the Unity version folder you are using<br><br>
*Android Studio gradle path<br>
   &nbsp;&nbsp;$GradleUserHome/wrapper/dists/gradle-5.4.1-all/3221gyojl5jsh0helicew7rwx/gradle-5.4.1/lib<br>
*Unity gradle lib path<br>
   &nbsp;&nbsp;Unity\Hub\Editor\Version\PlaybackEngines\AndroidPlayer\Tools\gradle\lib

4. Change bidmadSDK version to 1.10.4 in the Gradle file<br>
*2019.04 Version - baseProjectTemplate.gradle<br>
*Versions lower than 2019.04 - mainTemplate.gradle
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.5' // android Version User
      implementation 'com.adop.sdk:bidmad-androidx:1.10.5'// androidX Version User
   ```