# Android( Updated 2020.02.27. )

###  [[ENG] Android Start Guide](https://docs.google.com/document/d/1YHvi-8ZivepTYdmfmPmSZlD6SEfI_EaBhBe2DswLl-U/edit)
###  [[KOR] Android Start Guide](https://docs.google.com/document/d/1xrToEAdyct7ro341RTVcLqRyTUowvCOQCB_1u1XqI84/edit)
### [SDK](https://drive.google.com/open?id=15Wbl325z6YGJCL8pPwtCPOMaUWqcXPR9)

# Android X ( Updated 2020.02.27. )
### [[ENG] Android X Start Guide](https://docs.google.com/document/d/1-WtU2zVGtqQwV0MJEdoMRGQUe4pNW7z_TCmwf13AT48/edit)
### [[KOR] Android X Start Guide](https://docs.google.com/document/d/18f9QPL33sf0Hnny8GbklXMUTo3byIethwJ23HAex8UY/edit)

### [SDK](https://drive.google.com/open?id=1jVF7Phh7rdEE4fUGX8E-u-n9zg6RCwDK)

# iOS (Objective-C)

###  [[ENG] IOS Start Guide](https://drive.google.com/file/d/1KJIiPiUaWpQHDnqSdJzLFGbDAk7ys5XZ/view?usp=sharing)
###  [[KOR] IOS Start Guide](https://drive.google.com/file/d/1KJIiPiUaWpQHDnqSdJzLFGbDAk7ys5XZ/view?usp=sharing)
### [SDK](https://drive.google.com/file/d/1486Qs5DugdkRSADIwTCo0NlQ23jG2-nP/view?usp=sharing)
### [샘플예제 ](https://drive.google.com/file/d/1THTtUUBYuAykDEEYXxa3NWNmVqeaOYQw/view?usp=sharing)



# Unity

### [Unity 2019/2018/2017 - Android, 2020.03.02](https://drive.google.com/open?id=1JYd3pqcnm-mjCMdIry6fecyzI5oxR7cK)
### [Unity 2019/2018/2017 - Android X, 2020.03.02](https://drive.google.com/open?id=1BGl8v3bShqTunCYyfONkysEbbiTeO1FO)

[참고] UnityPackage builde set up - Android
1. 2017에서 사용 시 Android Manifest.xml에서 android:icon="@mipmap/app_icon" 을        android:icon="@drawable/app_icon"로 변경

### [[ENG] Unity Start Guide](https://docs.google.com/document/d/17xRYSuqU718rgscnKS5q6Bwkqs4l2RFhG04osdnj6fA/edit#heading=h.198j0ni4x5hv)

### [Project Download Link](https://drive.google.com/a/adop.cc/file/d/1TgjAQcusonE_4WI9tGbjQbz-K6Q6ozWU/view?usp=sharing)

### [Unity IOS Update Module](https://drive.google.com/file/d/1UI33dywIJtoRFIL9ce7GoFuaa7MRAmf4/view?usp=sharing)


### [Unity 5.6.X 버전 - AndroidX,iOS](https://drive.google.com/file/d/1RZOs4hA11X726bhB1tz3OBAkaEJQklzQ/view?usp=sharing)

### [Unity 5.6.X 버전 - Android,iOS](https://drive.google.com/file/d/11nubM2DXiR-uADMIey9cb27WDoEsOpAH/view?usp=sharing)


[참고] UnityPackage builde set up - iOS

1. BuildSettings > Bitcode = NO 설정할 것.
2. BuildSettings > other link flags 에 -ObjC 추가할 것.
3. General에서  BidmadSDK.framework가 반드시, embedded & sign 으로 되어있는지 확인요.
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
4. Check the ApplicationIdentifier value of the app through the Google Admob account and add the following to info.plist.

   `<key>GADApplicationIdentifier</key>`
   `<string>ca-app-pub-3940256099942544~1458002511</string>`

5. When using Reward advertisement, check API KEY value through AppLovin account and add it to info.plist as below.

 `<key>AppLovinSdkKey</key>`
 `<string>XdnXU3f54cTAyFTQyu2k6zU78GyvMWhDJF7BIlJ2Ms94r3CRiveA_ewD-2fGbkSHO5H0tTS_pfoo7XAMmfFNBK</string>`

6. Add Frameworks and Libraries> libxml2.tbd file


