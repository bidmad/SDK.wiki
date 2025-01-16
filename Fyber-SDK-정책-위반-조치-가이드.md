# 2025.01.14부터 발생한 Fyber SDK 관련 PlayStore 정책 위반 사항에 대한 조치 안내입니다.
아래 내용을 참고하시어 플랫폼에 맞게 Fyber SDK 선언을 제거 부탁 드립니다.

## Android(Native)
- build.gradl에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Flutter
- External Libraries > Flutter Plugin > bidmad_plugin > android > build.gradle에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Unity
- Assets/Bidmad/Editor > OBHDependencies.xml에서 아래 Fyber SDK 선언을 제거 합니다.

   <androidPackage spec="com.adop.sdk.adapter:fyber:8.2.3.4"/> //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Cocos2dx
- proj.android/app > bidmad.gradle에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## Unreal
- Plugins/BidmadPlugin/Source/BidmadPlugin/Bidmad_AOS_UPL.xml에 있는 buildGradleAdditions 태그에서 아래 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.

## ReactNative
- android/app/build.gradle에서 Fyber SDK 선언을 제거 합니다.

   implementation 'com.adop.sdk.adapter:fyber:8.2.3.4' //연동 시기에 따라 Fyber 버전은 다를 수 있습니다.
