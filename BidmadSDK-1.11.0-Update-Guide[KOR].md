## (Android) BidmadSDK 1.11.0 업데이트 가이드

-------

1.11.0 버전으로 업데이트 되면서 BidmadSDK와 연동된 Ad Network들에 대해 변경 사항이 발생하였습니다.<br>
아래 가이드에 따라 1.11.0 버전으로 업데이트 바랍니다.

--------

### **_Android Studio Project_**

1. Build.gradle : App Level 파일 내 allprojects > repositories 태그의 내용 수정<br>
   1) Old Version에 해당하는 스크립트를 제거하고, New Version 스크립트로 변경
   ```
        //Old Version
        google()
        jcenter()
        flatDir{
            dirs 'libs'
            dirs "${project(':bidmadsdk').projectDir}/libs"
        }
        maven { url 'https://dl.bintray.com/pubnative/maven' } //pubnative
        maven { url "http://repository.youappi.com/repository/release" } //youappi
        maven { url  "https://dl.bintray.com/adop-repo/SDK" } //bidmad
        maven { url  "https://adcolony.bintray.com/AdColony" } //adcolony
        maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
        maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters' } //ironsource
        maven { url "https://s3.amazonaws.com/moat-sdk-builds" } //mopub
        maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift

        //New Version(1.11.0)
        google()
        jcenter()
        flatDir{
            dirs 'libs'
        }
        maven { url  "https://dl.bintray.com/adop-repo/SDK" } //bidmad
        maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
        maven {
            url "s3://repo.cauly.net/releases"
            credentials(AwsCredentials) {
                accessKey "AKIAWRZUK5MFKYVSUOLB"
                secretKey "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"
            }
        } //Cauly

   ```
2. bidmadsdk 모듈 제거<br>
   *bidmadsdk 모듈을 추가 하지 않은 경우 해당 과정을 진행할 필요 없습니다.<br>
   *bidmadsdk 모듈 내 CaulySDK를 별도로 프로젝트에 추가한 경우 해당 SDK는 제거 바랍니다.<br>

   1) File > Project Structure > Modules > bidmadsdk 모듈 제거 > apply
   2) 프로젝트내 bidmadsdk 폴더 제거

3. BidmadSDK 버전 업데이트
   1) build.gradle : app의 dependencies에서 bidmadSDK 버전을 1.11.0으로 변경

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.11.0'  //Androidx 사용자
   ```

----

### **_Unity Project_**
*Unity에서 사용하는 SDK 명칭이 com.adop.sdk:bidmad-androidx에서 com.adop.sdk:bidmad-androidx-g로 변경되었습니다.
*com.adop.sdk:bidmad-androidx-g에서는 com.android.tools.build:gradle:3.5.4 이하 버전 사용이 가능합니다.

1. Gradle 파일 내 allprojects allprojects > repositories 태그의 내용을 수정
   *2019.04 버전-baseProjectTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle
   1) Old Version 스크립트를 제거하고 New Version 스크립트를 추가.
   ```
   //Old version
   allprojects {
      repositories {
         google()
         jcenter()
         flatDir {
           dirs 'libs'
         }
         maven { url "https://dl.bintray.com/pubnative/maven" }              //pubnative
         maven { url "http://repository.youappi.com/repository/release" }    //youappi
         maven { url "https://dl.bintray.com/adop-repo/SDK" }               //bidmad
         maven { url "https://adcolony.bintray.com/AdColony" }              //adcolony
         maven { url "https://s3.amazonaws.com/moat-sdk-builds" }            //mopub
         maven { url 'https://dl.bintray.com/ironsource-mobile/android-sdk' } //ironsource
         maven { url 'https://dl.bintray.com/ironsource-mobile/android-adapters'} //ironsource
         maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
      }
   }

   //New Version
   allprojects {
       repositories {
          ...
          google()
          jcenter()
          flatDir {
            dirs 'libs'
          }
          maven { url "https://dl.bintray.com/adop-repo/SDK" }               //bidmad
          maven { url "https://adcolony.bintray.com/AdColony" }              //adcolony
       }
   }
   ```
2. Plugins > Android 폴더 내 CaulySDK aar파일 제거
3. Gradle 파일 내 bidmadSDK version 변경<br>
*2019.04 버전-launcherTemplate.gradle, 2019.04 이전 버전-mainTemplate.gradle<br>
   ```
      implementation 'com.adop.sdk:bidmad-androidx-g:1.0.0'
   ```
