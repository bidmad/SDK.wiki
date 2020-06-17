## VungleSDK 업그레이드에 따른 BidmadSDK 변경 안내

-------

6월 29일 이후 Vungle SDK 6.5 이전 버전을 적용한 앱들은 구글 플레이 스토어에서 신규 출시 / 업데이트 제출 시 반려 처리됩니다.

이와 관련하여 SDK 업데이트를 진행하였으니, BidmadSDK 1.9.2 이전 버전을 적용하신 고객님들께서는 아래의 가이드에 따라 조치를 부탁 드립니다.

--------

### **_사용 SDK의 버전 확인_**

BidmadSDK는 Android 버전과 AndroidX 버전을 지원하고 있습니다.

두 버전을 구분하는 방법으로는 두 가지 방법이 있습니다.

1. 파일명으로 구분

   AndroidX 버전의 SDK는 파일명에 **androidx**가 포함되어 있으므로 이를 통해 버전을 구분합니다.

   ```
   BidmadSDK-1.9.2-androidx-release.aar 	-> AndroidX 지원 버전
   BidmadSDK-1.9.2-release.aar 					-> Android 지원 버전
   ```

   

2. Function을 호출하여 버전 명 확인(Android Stuiod Only)

   아래의 Function을 호출하여 return String에 **androidx** 포함여부를 확인합니다.

   ```
   	Common.getSDKVersion()
   ```

----

### **_Android 버전 사용자 조치사항_**

Vungle 6.5버전은 AndroidX를 지원하므로 Android 환경에서는 더 이상 Vungle 네트워크를 이용하실 수 없습니다.

프로젝트를 AndroidX로 마이그레이션 하시거나, 아래에 기재된 Vungle에 관련된 SDK를 제거해주세요.

*Android Studio 사용자의 경우 build.gradle, Unity Editor 사용자의 경우 mainTemplate.gradle 파일을 확인.

```
	implementation 'com.google.ads.mediation:vungle:6.3.24.1'
	implementation 'com.vungle:publisher-sdk-android:6.3.24'
	implementation 'com.mopub.mediation:vungle:6.3.24.0'
```

-----

**_AndroidX 버전 사용자 조치사항_**

AndroidX 사용자시라면 [가이드](https://github.com/bidmad/SDK/wiki/1.8.x----1.9.2-Update-Guide%5BKOR%5D)를 따라 BidmadSDK 1.9.2 버전을 적용해주세요.





