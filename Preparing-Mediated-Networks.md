> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Podfile configuration](#podfile-configuration)
- [Solutions](#solutions)
- [Apple Kids Category](#apple-kids-category)
- [Advanced Integration](#advanced-integration)
- [Additional instructions](#additional-instructions)
  - [Meta Audience Network Data processing options](#meta-audience-network-data-processing-options)
***
This page shows you how to integrate CAS mediation network adapters in your app.

## Podfile configuration
The Podfile is a specification that describes the dependencies of the targets of one or more Xcode projects. The file should simply be named `Podfile`.

1. Create/open `Podfile` in the project folder.
2. Add the following lines to the beginning of podfile: 
```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/cleveradssolutions/CAS-Specs.git'
$casVersion = '~> 2.9.3'
```

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)  
3. Add/update your app's target.  
Look for the CAS pods below in **Solutions** and **Advanced Integrations** scope.
```ruby
target 'SampleApp' do
  # There should be `pod` on ready-made solutions and/or separate adapters.
  # pod 'CleverAdsSolutions-SDK/[Solution|Adapter]', $casVersion
end
```
4. After add all the dependencies into a podfile, open the command line and run in directory with Podfile:
```
pod install --repo-update
```
5. Open XCode `.xcworkspace` to use cocoa pods in your project.

## Solutions
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. One dependency per solution is enough.
- **An Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
⚠️ The Optimal ads solution includes Facebook Audience Network and you should to implement [Data Processing Options](#meta-audience-network-data-processing-options).
```ruby
pod 'CleverAdsSolutions-SDK/Optimal', $casVersion
```
- **A Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is not intended for apps in [Apple Kids Category](#apple-kids-category), read more below.
```ruby
pod 'CleverAdsSolutions-SDK/Families', $casVersion
```

In the table you can see which partners are included in the solutions.
| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Privacy Policy | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:--------------:|:-----:|
| [CAS Base](https://cleveradssolutions.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://cleveradssolutions.com/privacy-policy) | [Notes](https://github.com/cleveradssolutions/CAS-Android/releases) |
| [Google Ads](https://admob.google.com/home) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://policies.google.com/technologies/ads) | [Notes](https://developers.google.com/admob/android/rel-notes) |
| [Unity Ads](https://unity.com/solutions/unity-ads) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://unity3d.com/legal/privacy-policy) | [Notes](https://github.com/Unity-Technologies/unity-ads-android/releases) |
| [IronSource](https://www.ironsrc.com) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) | [Notes](https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/) |
| [AdColony](https://www.adcolony.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.adcolony.com/privacy-policy/) | [Notes](https://github.com/AdColony/AdColony-iOS-SDK/blob/master/CHANGELOG.md) |
| [Kidoz](https://kidoz.net) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://kidoz.net/privacy-policy/) | [Notes](https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example/blob/master/CHANGELOG.md) |
| [SuperAwesome](https://www.superawesome.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://www.superawesome.com/privacy-hub/privacy-policy/) | [Notes](https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios/blob/develop/CHANGELOG.md) |
| [Vungle](https://vungle.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://vungle.com/privacy/) | [Notes](https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md) |
| [AppLovin](https://www.applovin.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.applovin.com/privacy/) | [Notes](https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases) |
| [InMobi](https://www.inmobi.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.inmobi.com/privacy-policy/) | [Notes](https://github.com/InMobi/sdk-sample-code-ios/blob/master/CHANGELOG.md) |
| [MyTarget](https://target.my.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://legal.my.com/us/mytarget/privacy/) | [Notes](https://target.my.com/help/partners/mob/ioshistory/en) |
| [Mintegral](https://www.mintegral.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.mintegral.com/en/privacy/) | [Notes](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en) |
| [Pangle](https://www.pangleglobal.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.pangleglobal.com/privacy/enduser-en) | :heavy_minus_sign: |
| [Tapjoy](https://www.tapjoy.com/) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.tapjoy.com/legal/players/privacy-policy/) | [Notes](https://dev.tapjoy.com/en/ios-sdk/Changelog) |
| [Meta AN](https://www.facebook.com/business/marketing/audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://developers.facebook.com/docs/audience-network/policy/) | [Notes](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog) |
| [Yandex Ads](https://yandex.com/dev/mobile-ads/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [link](https://yandex.com/legal/mobileads_sdk_agreement/) | [Notes](https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md) |
| [Chartboost](https://www.chartboost.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [link](https://www.cookiebot.com/en/privacy-policy-generator-gdpr/) | [Notes](https://answers.chartboost.com/en-us/child_article/ios-ios-swift) |

## Apple Kids Category
[The Kids category](https://developer.apple.com/app-store/kids-apps/) on the App Store is a great way for people to easily find apps specifically designed for children ages 11 and under on iPhone, iPod touch, and iPad.  
But the limits for advertising are too critical and only specialized ad networks for children, such as Kidoz and SuperAwesome, are allowed.  

CAS do not support a ready solution for Kids Category, but feel free to add Kidoz and SuperAwesome networks if you wish in `Advanced Integration` section.

## Advanced Integration
Advanced integration makes it possible to choose any variations of mediation networks. Feel free not to use ready-made solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `Podfile`: 
```ruby
target 'MyApp' do
  pod 'CleverAdsSolutions-Base', $casVersion
  pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion
  pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion
  pod 'CleverAdsSolutions-SDK/AppLovin', $casVersion
  pod 'CleverAdsSolutions-SDK/InMobi', $casVersion
  pod 'CleverAdsSolutions-SDK/AdColony', $casVersion
  pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion
  pod 'CleverAdsSolutions-SDK/Vungle', $casVersion
  pod 'CleverAdsSolutions-SDK/Pangle', $casVersion
  pod 'CleverAdsSolutions-SDK/Tapjoy', $casVersion
  pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion
  pod 'CleverAdsSolutions-SDK/IronSource', $casVersion
  pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion
  pod 'CleverAdsSolutions-SDK/AudienceNetwork', $casVersion
  pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion

  # Children Audience only
  pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion

  # In closed beta
  pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion
  pod 'CleverAdsSolutions-SDK/Fyber', $casVersion
end
```
After any change to a `Podfile`, you need to call the `pod install --repo-update` command to apply the changes.
> ⚠️ Adapter versions must always match, so a single variable is used to determine the version.  

## Additional instructions
Some networks require additional steps to comply with policies or to correct known issues.
### Meta Audience Network Data processing options
#### iOS Advertising Tracking Enabled for Audience Network
Implement the [setAdvertiserTrackingEnabled](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/advertising-tracking-enabled) flag, irrespective of the use of mediation, to inform Facebook whether to use the data to deliver personalized ads.  
Set flag to inform Audience Network to use the data to deliver personalized ads in line with your own legal obligations, platform terms, and commitments you’ve made to your users.
```swift
import CleverAdsSolutions
import FBAudienceNetwork
import AppTrackingTransparency

func requestATT(){
  ATTrackingManager.requestTrackingAuthorization(completionHandler: { status in
    FBAdSettings.setAdvertiserTrackingEnabled(enabled)
    CAS.create(...)
  })
}
```
#### Facebook’s Limited Data Use flag in California
For information about how to implement Facebook’s Limited Data Use flag in California, visit [Facebook’s developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options).  

If you do not want to enable Limited Data Use (LDU) mode, pass an empty string array:
```swift
FBAdSettings.setDataProcessingOptions(modes: [])  
```
To enable LDU for users and specify user geography, call `setDataProcessingOptions` in a form like this:
```swift
FBAdSettings.setDataProcessingOptions(modes: ["LDU"], country: 1, state: 1000)  
```

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - [Verify your integration](Verify-Integration)
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)