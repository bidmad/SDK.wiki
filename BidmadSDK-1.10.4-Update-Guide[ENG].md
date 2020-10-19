## (Android) BidmadSDK 1.10.4 Update Guide

-------

As ironsource Network was supported in version 1.10.4, there was a change in the gradle configuration.<br>
If you are updating to version 1.10.4, please follow the procedure below to change the gradle setting.

--------

### **_Android Studio Project_**

1. Add maven repo inside allprojects tag in build.gradle(Top level, project)
   ```
   allprojects {
       repositories {
          ...
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters'} //ironsource
       }
   }
   ```
2. Change bidmadSDK version to 1.10.4 in build.gradle(app level)
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.4' // android Version User
      implementation 'com.adop.sdk:bidmad-androidx:1.10.4'// androidx Version User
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
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
          maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters'} //ironsource
       }
   }
   ```
2. Change bidmadSDK version to 1.10.4 in the Gradle file<br>
*2019.04 Version - baseProjectTemplate.gradle<br>
*Versions lower than 2019.04 - mainTemplate.gradle
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.4' // android Version User
      implementation 'com.adop.sdk:bidmad-androidx:1.10.4'// androidx Version User
 
   ```