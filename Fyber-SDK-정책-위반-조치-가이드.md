# Fyber SDK 관련 PlayStore 정책 위반 조치 안내
2025.01.14부터 발생한 Fyber SDK 정책 위반 건이 발생하였고, Fyber SDK 업데이트까지는 다소 시일이 소요되므로,
우선, 아래 내용을 참고하시어 Fyber SDK 선언을 제거 부탁 드립니다.

## Android(Native)
- build.gradle에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Flutter
- External Libraries > Flutter Plugin > bidmad_plugin > android > build.gradle에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Unity
- Assets/Bidmad/Editor > OBHDependencies.xml에서 아래 Fyber SDK 선언을 제거 합니다.

   \<androidPackage spec="com.adop.sdk.adapter:fyber:8.2.3.4"/> //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Cocos2dx
- proj.android/app > bidmad.gradle에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Unreal
- Plugins/BidmadPlugin/Source/BidmadPlugin/Bidmad_AOS_UPL.xml에 있는 buildGradleAdditions 태그에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## ReactNative
- android/app/build.gradle에서 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.
