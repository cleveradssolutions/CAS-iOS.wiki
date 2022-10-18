[Advanced integration]: Advanced-integration

[CAS Base]: https://cleveradssolutions.com
[casNotes]: https://github.com/cleveradssolutions/CAS-iOS/releases
[Google Ads]: https://admob.google.com/home
[amNotes]: https://developers.google.com/admob/ios/rel-notes
[Unity Ads]: https://unity.com/solutions/unity-ads
[unNotes]: https://github.com/Unity-Technologies/unity-ads-ios/releases
[IronSource]: https://www.ironsrc.com
[isNotes]: https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/
[AdColony]: https://www.adcolony.com
[acNotes]: https://github.com/AdColony/AdColony-iOS-SDK/blob/master/CHANGELOG.md
[Kidoz]: https://kidoz.net
[kzNotes]: https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example
[SuperAwesome]: https://www.superawesome.com
[saNotes]: https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios
[Vungle]: https://vungle.com
[vunNotes]: https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md
[AppLovin]: https://www.applovin.com
[alNotes]: https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases
[InMobi]: https://www.inmobi.com
[imNotes]: https://github.com/InMobi/sdk-sample-code-ios/blob/master/CHANGELOG.md
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[metaNotes]: https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog
[MyTarget]: https://target.my.com
[mtNotes]: https://target.my.com/help/partners/mob/ioshistory/en
[Mintegral]: https://www.mintegral.com
[minNotes]: http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en
[Pangle]: https://www.pangleglobal.com
[Tapjoy]: https://www.tapjoy.com
[tjNotes]: https://dev.tapjoy.com/en/ios-sdk/Changelog
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[yaNotes]: https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md
[Chartboost]: https://www.chartboost.com
[cbNotes]: https://answers.chartboost.com/en-us/child_article/ios-ios-swift
[DigitalTurbine]: https://www.digitalturbine.com
[dtNotes]: https://developer.fyber.com/hc/en-us/articles/360010922578-Marketplace-iOS-Changelog

- [Integration](#integration)
- [App Transport Security](#app-transport-security)
- [Swift Build Settings](#swift-build-settings)
- [Add Queries Schemes](#add-queries-schemes)
- [Optional permissions](#optional-permissions)
- [App-Bound Domains](#app-bound-domains)
***
## Integration
Follow these steps to integrate CleverAdsSolutions with Сocoapods.  CocoaPods is a dependency manager for Objective-C and Swift; it automates and simplifies the SDK integration process. See the CocoaPods Guide on [Getting Started](http://guides.cocoapods.org/using/getting-started.html) and [Using CocoaPods](http://guides.cocoapods.org/using/using-cocoapods.html) for more information.

#### 1. Open Podfile
The Podfile is a specification that describes the dependencies of the targets of one or more Xcode projects. The file should simply be named `Podfile`.
#### 2. Add podfile header
Add the following lines to the beginning of podfile: 
```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/cleveradssolutions/CAS-Specs.git'
$casVersion = '~> 2.9.4'
```
  > ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)  
### 3. Add pods to your app's target
```ruby
target 'YourProjectName' do
  # There should be `pod` on ready-made solutions and/or separate adapters.
  # pod 'CleverAdsSolutions-SDK/[Solution|Adapter]', $casVersion
end
```
### 4.  Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. One dependency per solution is enough.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
```ruby
pod 'CleverAdsSolutions-SDK/Optimal', $casVersion
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is NOT intended for apps in [Apple Kids Category](Apple-Kids-Category), read more below.
```ruby
pod 'CleverAdsSolutions-SDK/Families', $casVersion
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```ruby
pod 'CleverAdsSolutions-Base', $casVersion
```

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

> ⭐ Those ad networks that are not included in standard solutions can be added separately, read more about [Advanced integration].  

> ⚠️ Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Additional-Google-AdMob-steps), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)  

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:-----:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][casNotes] |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][amNotes] |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][unNotes] |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][isNotes] |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][acNotes] |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes] |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][alNotes] |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][imNotes] |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][mtNotes] |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][minNotes] |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check:  | :ballot_box_with_check: | :heavy_minus_sign: |
| [Tapjoy] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][tjNotes] |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][metaNotes] |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][kzNotes] |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][saNotes] |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][yaNotes] |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][cbNotes] |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][dtNotes] |


### 5. Install pods to project
Open the terminal window and run:
```
cd into/your/project/folder
```
Run pod install with repo update:
```
pod install --repo-update
```
### 6. Open Xcode Workspace
Open XCode `.xcworkspace` to use cocoapods in your project.

## App Transport Security
With the release of iOS 9 Apple introduced ATS, which requires apps to make secure network connections via SSL and enforces HTTPS connections through its requirements on the SSL version, encryption cipher, and key length. At this time, CAS highly recommends **disabling ATS** in your application. Please note that, while CAS fully supports HTTPS, some of our advertisers and 3rd party ad tracking providers do not. Therefore enabling ATS may result in a reduction in fill rate.  

In order to prevent your ads (and your revenue) from being impacted by ATS, please disable it by adding the following to your info.plist:
```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

## Swift Build Settings
Clever Ads Solutions uses Swift 5.  
Swift 5 introduced ABI stability, which allowed iOS to start bundling the standard libraries in the OS starting with iOS 12.2.  
For iOS versions 12.2.0 or earlier, in the main target of your Xcode project select `Build Settings` and follow steps:
1. Set `Yes` to `Always Embed Swift Standard Libraries` property to avoid the application crashes after start with the error:  
  `dyld: Library not loaded: @rpath/libswiftCore.dylib`
2. Add `/usr/lib/swift` to `Runpath Search Paths` property to prevent any issues with `libswiftCore.dylib`.

## Add Queries Schemes
With the release of iOS 9, Apple also restricted usage of the canOpenURL: API, which CAS mediation networks uses to make decisions about whether or not we can land users in certain apps from our Dynamic End Cards (DECs).  
 
For example, one of our ad units could be for a new movie, and the associated DEC may present functionality to the user that allows them to send a tweet about it using the Twitter app.  
Note that if the schemes are not added, users will be taken to the app’s website instead, which may result in an undesirable user experience - having to login to the site, for example.  
In order to enable deep-linking for the apps the CAS uses, please add the following entry to your app's plist:
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fb</string>
    <string>instagram</string>
    <string>tumblr</string>
    <string>twitter</string>
</array>
```

## Optional permissions
In iOS 10, Apple has extended the scope of its privacy controls by restricting access to features like the camera, photo library, etc. In order to unlock rich, immersive experiences in the SDK that take advantage of these services, please add the following entry to your apps plist:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Some ad content may require access to the photo library.</string>
<key>NSCameraUsageDescription</key>
<string>Some ad content may access camera to take picture.</string>
<key>NSMotionUsageDescription</key>
<string>Some ad content may require access to accelerometer for interactive ad experience.</string>
```

## App-Bound Domains
In June 2020, Apple introduced [App-Bound Domains](https://webkit.org/blog/10882/app-bound-domains/) as an opt-in feature for developers to limit the domains for all `WKWebView` in an app to 10 or fewer, through the `WKAppBoundDomains` **Info.plist** key.  

⚠️ Currently, the CAS SDK doesn't support this feature.  

If you add the `WKAppBoundDomains` key to your **Info.plist** file, the CAS SDK may fail to load ads.  

***
> **What’s Next?**  
> 
> - Prepare for iOS 14+
>   - [Enable SKAdNetwork](Enable-SKAdNetwork)
>   - Implement [App Tracking Transparency](App-Tracking-Transparency) authorization request.
> - [Preparing Mediated Networks](Preparing-Mediated-Networks)