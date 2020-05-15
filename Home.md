# Android( Updated 2020.04.27. )

###  [[ENG] Android Setting Guide](https://docs.google.com/document/d/1s-UWpMr01SMYkzm64ouiUVWG5J0PBvygnl_w3ULGGx0/edit?usp=sharing)
###  [[ENG] Android API Document](https://docs.google.com/document/d/1GZLw1Tr6NSuIrK98UioDFtDyVhIdlgk7KTfMaWZz1D8/edit?usp=sharing)
###  [[KOR] Android Setting Guide](https://docs.google.com/document/d/1Y_AfCRJUOWWle1wiCRWAyhz1fBXngH2x4K0_zyfpQYM/edit?usp=sharing)
###  [[KOR] Android API Document](https://docs.google.com/document/d/1d0cntF3T8NlKLWLWjbB-hICF2qIa9bcZXnYsIEFsW8E/edit#)
### [Android SDK&Sample](https://drive.google.com/open?id=15Wbl325z6YGJCL8pPwtCPOMaUWqcXPR9)
### [AndroidX SDK&Sample](https://drive.google.com/open?id=1jVF7Phh7rdEE4fUGX8E-u-n9zg6RCwDK)

# iOS (Objective-C)

###  [[ENG] IOS Start Guide](https://drive.google.com/file/d/1UuQqlatH2S_N5euyIPjTDmZwjph7uJXI/view?usp=sharing)
###  [[KOR] IOS Start Guide](https://drive.google.com/file/d/1UuQqlatH2S_N5euyIPjTDmZwjph7uJXI/view?usp=sharing)
### [SDK](https://drive.google.com/file/d/1PPzaV9gWNKxSDlDyqMlMdTDHT0JSwvnS/view?usp=sharing)
### [샘플예제 ](https://drive.google.com/file/d/1jnn6OJO8T4LKvbdrIUPhKDME2OYC2cob/view?usp=sharing)



# Unity
### [[ENG] Unity Start Guide](https://drive.google.com/open?id=1qL1mU8XXa_2epTyQ93oqY3EBLuw_Dr5bvDoQ5FgXMNA)
### [[ENG] Unity Sample Code](https://docs.google.com/document/d/1oq5kBsMpBx1t145SU_Pdx21pbu2mSQJqiRjT0SeOPKo/edit?usp=sharing)


### *Android Part
### [Unity 2019/2018/2017 - Android, 2020.04.27](https://drive.google.com/open?id=1JYd3pqcnm-mjCMdIry6fecyzI5oxR7cK)
### [Unity 2019/2018/2017 - Android X, 2020.04.27](https://drive.google.com/open?id=1BGl8v3bShqTunCYyfONkysEbbiTeO1FO)
### [Unity 5.6 - Android, 2020.03.17](https://drive.google.com/open?id=1_s3qHm6GwNX-T9uDkXh1Tq9ql3D3K9qp)
### [Unity 5.6 - AndroidX, 2020.03.17](https://drive.google.com/open?id=1M9DUdFhiWSlmSWPWAQGWQFTqc2xLWKHU)
[참고] UnityPackage builde set up - AOS
1. 2017에서 사용 시 Android Manifest.xml에서 android:icon="@mipmap/app_icon" 을        android:icon="@drawable/app_icon"로 변경

### *iOS Part
### [Unity - iOS, 2020.03.17](https://drive.google.com/file/d/1gk0Lojy2KnO66yNyZoQQ7orGMNlEqYYL/view?usp=sharing)
### [Unity - iOS, 2020.04.24](https://drive.google.com/file/d/1ItDdLGu1dKuppnzPhuV08FAlQMPpbuMr/view?usp=sharing)

[참고] UnityPackage builde set up - iOS

1. BuildSettings > Bitcode = NO 설정할 것.
2. BuildSettings > other link flags 에 -ObjC 추가할 것.
3. General에서  BidmadSDK.framework, MoPub.framework가 반드시, embedded & sign 으로 되어있는지 확인요.
4. Google Admob 계정을 통해서 해당하는 앱의  ApplicationIdentifier 값 정보를 확인한 후, info.plist에 아래와 같이 추가해준다.
   
` <key>GADApplicationIdentifier</key>`
 `<string>ca-app-pub-3940256099942544~1458002511</string>`

5. Reward 광고 사용시, AppLovin 계정을 통해서 API KEY 값을 확인 후, 아래와 같이 info.plist에 추가해준다.

  `<key>AppLovinSdkKey</key>`
`<string>XdnXU3f54cTAyFTQyu2k6zU78GyvMWhDJF7BIlJ2Ms94r3CRiveA_ewD-2fGbkSHO5H0tTS_pfoo7XAMmfFNBK</string> `

6. Frameworks and Libraries  > libxml2.tbd 파일을 추가해준다.

[Notes] On building UnityPackage

1. BuildSettings> Bitcode = NO Set it.
2. Add -ObjC to BuildSettings> other link flags.
3. In General, make sure BidmadSDK.framework is embedded & sign.
   In General, make sure MoPub.framework is embedded & sign. too.
4. Check the ApplicationIdentifier value of the app through the Google Admob account and add the following to info.plist.

   `<key>GADApplicationIdentifier</key>`
   `<string>ca-app-pub-3940256099942544~1458002511</string>`

5. When using Reward advertisement, check API KEY value through AppLovin account and add it to info.plist as below.

 `<key>AppLovinSdkKey</key>`
 `<string>XdnXU3f54cTAyFTQyu2k6zU78GyvMWhDJF7BIlJ2Ms94r3CRiveA_ewD-2fGbkSHO5H0tTS_pfoo7XAMmfFNBK</string>`

6. Add Frameworks and Libraries> libxml2.tbd file


