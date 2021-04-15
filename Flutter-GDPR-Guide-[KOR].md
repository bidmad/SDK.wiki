# 유럽사용자 동의 요청(GDPR)

Bidmad와 연동된 AdNetwork SDK에서 제공하는 GDPR(EU 온라인 개인정보보호지침 및 개인정보 보호법)에 대한 Interface를 제공하고 있습니다.<br>
Ad Network에 따라 인터페이스가 상이한 부분이 있어 총 두 가지 Interface를 제공하고 있으므로 사용하시는 네트워크에 맞는 Interface를 사용 바랍니다.<br>

*일부 네트워크의 경우 GDPR Interface를 제공하지 않는 경우가 있으므로 GDPR 적용 전에 문의를 부탁 드립니다.

------

### Google GDPR Interface

Google에서는 Funding Choices 플랫폼을 통해 사용자 동의 팝업을 설정하고 UMP SDK를 통해 사용자에게 노출 시킵니다.<br>
Google GDPR Interface는 Google(Admob / Admanager)에서 제공하는 UMP SDK에 대한 Wrapper Interface 입니다.<br>
Bidmad 이전에 UMP SDK를 통해 Google GDPR을 적용하였다면, Bidmad에서 제공하는 Interface로 변경하여 작업을 하지 않아도 괜찮습니다.<br><br>

Funding Choices에서 사용자 동의 팝업 양식 생성 후 아래 사용법에 따라 사용자 동의 요청을 수행하세요.

1. 객체 초기화 및 콜백 리스너 세팅

   함수를 호출하고 응답 결과를 받기 위해 객체를 초기화하고 콜백 리스너를 세팅합니다.

```java
import 'package:bidmad_plugin/FlutterBidmadCommon.dart';
import 'package:bidmad_plugin/FlutterBidmadGDPRforGoogle.dart';
...
FlutterBidmadCommon common;
FlutterBidmadGDPRforGoogle googleGDPRConsent;
...
common.initGDPRChannel().then((value) {
    String _channelNm = value;
    googleGDPRConsent = FlutterBidmadGDPRforGoogle(channelName: _channelNm);
    googleGDPRConsent.setListener(
            onConsentFormDismissed: (String errorDescription) { ... }, 
            onConsentFormLoadFailure: (String errorDescription) { ... }, 
            onConsentFormLoadSuccess: () { ... }
            onConsentInfoUpdateFailure: (String errorDescription) { ... }, 
            onConsentInfoUpdateSuccess: () { ... })
```

2. 최신 동의 정보 요청

   동의 정보에 대한 업데이트를 요청하여 사용자의 동의가 필요한지 확인합니다.<br>
   성공응답을 받았다면 isConsentFormAvailable를 호출하여 양식에 접근이 가능한지 확인 후 loadForm을 호출하는 것을 권장합니다.

```java
googleGDPRConsent.requestConsentInfoUpdate();

....
// If success,
onConsentInfoUpdateSuccess: () {
      // Check if the consent form is available
      googleGDPRConsent.isConsentFormAvailable().then((value) {
        if (value) {
          // Load the Consent Form
          googleGDPRConsent.loadForm();
        }
      });
    }

onConsentInfoUpdateFailure: (String errorDescription) {
      print(errorDescription);
    }
...

```

3. 양식 불러오기

   Funding Choices에서 설정한 양식을 불러옵니다.<br>
   성공응답을 받았다면 getConsentStatus를 호출하여 사용자의 동의가 필요한 상태인지 확인한 후 팝업을 띄울것을 권장합니다.

```java
googleGDPRConsent.loadForm();
....
// Consent Form Loading Successful
onConsentFormLoadSuccess: () {
      // Check if the GDPR Consent is needed
      googleGDPRConsent.getConsentStatus().then((value) {
        switch (value) {
          // GDPR Consent is needed
          case 1 :
            // Displaying GDPR Consent Form
            googleGDPRConsent.showForm();
            break;
          case 0 :
            print('BIDMAD_UMPConsentStatusUnknown');
            break;
          case 2 :
            print('BIDMAD_UMPConsentStatusNotRequired');
            break;
          case 3 :
            print('BIDMAD_UMPConsentStatusObtained');
            break;
          default:
            print('BIDMAD_UMPConsentStatusUnknown');
            break;
        }
      });
    }, 
....
onConsentFormLoadFailure: (String errorDescription) {
      print(errorDescription);
    }, 
```

4. 팝업 띄우기

   사용자에게 동의를 받기위해 팝업을 띄웁니다.

```java
googleGDPRConsent.showForm();
....
onConsentFormDismissed: (String errorDescription) {
      print(errorDescription);
    }, 
....
```

*테스트 옵션<br>
테스트가 필요한 경우 setDebug(String testDeviceId, bool isTestEurope)를 호출하여 디버깅 모드를 세팅합니다.<br>
TEST-DEVICE-HASHED-ID는 Log에서 확인할 수 있습니다.<br>

iOS: <UMP SDK> To enable debug mode for this device, set: UMPDebugSettings.testDeviceIdentifiers = @[ @"TEST DEVICE UNIQUE ID" ]; <br>
AOS: UserMessagingPlatform: Use new ConsentDebugSettings.Builder().addTestDeviceHashedId("TEST-DEVICE-HASHED-ID") to set this as a debug device.

reset 함수를 호출하면 테스트 결과를 초기화 할 수 있습니다.

```java
common.initGDPRChannel().then((value) {
    String _channelNm = value;
    googleGDPRConsent = FlutterBidmadGDPRforGoogle(channelName: _channelNm);
    ...
    googleGDPRConsent.reset();
    googleGDPRConsent.setDebug('TEST-DEVICE-HASHED-ID', true);
    ...
    googleGDPRConsent.requestConsentInfoUpdate();
```

------

### GDPR Interface

Google(Admob / Admanager)를 제외한 타 Ad Network에서 제공하는 GDPR Interface에 대한 대응 Interface입니다.<br>
타 Ad Network에서는 광고 요청 시 사용자 동의 결과(동의 / 비동의)에 대한 값을 SDK에 전달하도록 Interface가 구성되어 있으며<br>
Bidmad에서 제공하는 GDPR Interface는 사용자 동의 결과를 각 Ad Network의 SDK에 전달하는 역할을 수행합니다.<br>

GDPR Interface를 사용하고자 하시는 경우 사용자 동의를 받기 위한 팝업을 개발 하신 후 팝업 결과에 따라 GDPR Interface를 호출바랍니다.

```java
FlutterBidmadCommon common = FlutterBidmadCommon();
...
common.setUseArea(true); // true is EEA, false is not EEA
common.setGDPRSetting(true); // true is Consent, false is no consent
common.getGDPRSetting(); //Get user GDPR consent result, GDPRConsentStatus[YES(1),NO(0),UNKWON(-1),UNUSE(-2)]
```