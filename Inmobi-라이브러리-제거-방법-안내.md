# Inmobi 라이브러리 제거 방법 안내

Bidmad에 의존된 Inmobi 10.0.5 버전에서 Google PlayStore 정책 위반사항이 발견되었습니다.<br>
이로 인해 **2023/12/3 자정(UTC)부터는 해당 라이브러리를 포함하는 경우 신규 버전 출시 시 반려 당할 수 있습니다.**<br>

현재 Inmobi 10.0.5가 포함된 버전은 각 플랫폼 별로 다음과 같습니다.<br>

Native(Andorid) : 3.5.0 버전 이하<br>
Flutter(Andorid) : 1.5.4 버전 이하<br>
Unity(Andorid) : 3.3.0 버전 이하<br>
Unreal(Andorid) : 1.4.1 버전 이하<br>
Cocos2dx(Andorid) : 2.1.0 버전 이하<br>

이에 해당하시는 분은 Bidmad를 최신 버전으로 업데이트 하시거나, 아래 방법에 따라 현재 버전에서 Inmobi 라이브러리를 제거 바랍니다.<br>
[Native(Andorid) 최신버전 확인하러 가기](https://github.com/bidmad/Bidmad-Android)<br>
[Flutter 최신버전 확인하러 가기](https://github.com/bidmad/Bidmad-Flutter)<br>
[Unity 최신버전 확인하러 가기](https://github.com/bidmad/Bidmad-Unity)<br>
[Unreal 최신버전 확인하러 가기](https://github.com/bidmad/Bidmad-Unreal)<br>
[Cocos2dx 최신버전 확인하러 가기](https://github.com/bidmad/Bidmad-Cocos2dx)<br>

<details>
<summary>Google PlayStore 정책 원문</summary>
<div markdown="1">
2023년 12월 3일 자정(UTC)부터 <a href="https://support.google.com/googleplay/android-developer/answer/10144311">사용자 데이터 정책</a>을 준수하지 않는 SDK 버전이 포함된 새로운 앱 출시 버전은<br>
출시에서 차단될 수 있습니다. SDK 제공업체에서 제공하는 경우 정책을 위반하는 코드가 포함되지 않고 정책을 준수하는 버전의 SDK로 업그레이드하거나<br>
앱에서 이 SDK를 삭제하는 것이 좋습니다.<br><br>

SDK 제공업체에 따르면 10.1.1 버전으로 업그레이드하거나 SDK 제공업체에 문의하여 적합한 이후 버전을 사용할 수 있는지 확인하는것이 좋습니다.<br>
Google은 서드 파티 소프트웨어를 보증하거나 추천할 수 없습니다.<br><br>

조치 필요: 정책을 준수하는 새 버전을 업로드하고 정책을 준수하지 않는 버전을 비활성화하세요.<br>
</div>
</details>

------

### Native 플랫폼에서 Inmobi 라이브러리 제거 방법

build.gradle 파일의 dependencies 태그에서 com.adop.adapter.fc:fcNetwork-adapter:x.x.x 버전에 아래와 같은 exclude 옵션 선언<br>

```java
    implementation ('com.adop.adapter.fc:fcNetwork-adapter:x.x.x')//x.x.x은 예시이며, 현재 연동된 버전에서 exclude option을 선언바랍니다.
    {
        exclude group:'com.inmobi.monetization', module:'inmobi-ads'
    }
```

------

### Flutter 플랫폼에서 Inmobi 라이브러리 제거 방법

1. External Libraries > Flutter Plugins > bidmad_plugin-버전 > android > build.gradle 파일 Open<br>
2. dependencies 태그에서 com.adop.adapter.fc:fcNetwork-adapter:x.x.x 버전에 아래와 같은 exclude 옵션 선언<br>

```java
    implementation ('com.adop.adapter.fc:fcNetwork-adapter:x.x.x')//x.x.x은 예시이며, 현재 연동된 버전에서 exclude option을 선언바랍니다.
    {
        exclude group:'com.inmobi.monetization', module:'inmobi-ads'
    }
```

------

### Unity 플랫폼에서 Inmobi 라이브러리 제거 방법

1. EDM4U에서 Android Resolver를 이용해 Gradle 파일에 Resolve 수해<br>
2. /Assets/Plugins/Android/mainTemplate.gradle 파일 Open<br>
3. dependencies 태그에서 com.adop.adapter.fc:fcNetwork-adapter:x.x.x 버전에 아래와 같은 exclude 옵션 선언<br>

```java
    implementation ('com.adop.adapter.fc:fcNetwork-adapter:x.x.x')//x.x.x은 예시이며, 현재 연동된 버전에서 exclude option을 선언바랍니다.
    {
        exclude group:'com.inmobi.monetization', module:'inmobi-ads'
    }
```

------

### Unreal 플랫폼에서 Inmobi 라이브러리 제거 방법

1. /Plugins/BidmadPlugin/Source/BidmadPlugin/Bidmad_AOS_UPL.xml 또는 Bidmad_UPL.xml 파일 open<br>
2. dependencies에서 com.adop.adapter.fc:fcNetwork-adapter:x.x.x 버전에 다음과 같은 exclude 옵션 선언<br>

```java
    implementation ('com.adop.adapter.fc:fcNetwork-adapter:x.x.x')//x.x.x은 예시이며, 현재 연동된 버전에서 exclude option을 선언바랍니다.
    {
        exclude group:'com.inmobi.monetization', module:'inmobi-ads'
    }
```

------

### Cocos2dx 플랫폼에서 Inmobi 라이브러리 제거 방법

1. 프로잭트 내 bidmad.gradle 파일 Open<br>
2. dependencies 태그에서 com.adop.adapter.fc:fcNetwork-adapter:x.x.x 버전에 아래와 같은 exclude 옵션 선언<br>

```java
    implementation ('com.adop.adapter.fc:fcNetwork-adapter:x.x.x')//x.x.x은 예시이며, 현재 연동된 버전에서 exclude option을 선언바랍니다.
    {
        exclude group:'com.inmobi.monetization', module:'inmobi-ads'
    }
```