## Features
- This update made huge changes to the handling of ad requests. Our goal was to increase the efficiency and performance of collaboration between Waterfall and Bidding systems.
- Filtration of ineffective floors from the waterfall.
- Added bidding for AdColony, Vungle, AppLovin.
- Facebook AN bidding no longer requires Fyber FairBid SDK.
- Improved Admob priority detection. 
- Improved calculation of the Adaptive banner size.
## Changes
- The CAS no longer affects to Facebook Audience network [Data processing options for Users in California](https://developers.facebook.com/docs/marketing-apis/data-processing-options/) and [Advertising Tracking Enabled](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/advertising-tracking-enabled).  
⚠️ You will need to implement the flags irrespective of the use of mediation. 
```
import FBAudienceNetwork

FBAdSettings.setDataProcessingOptions(modes:)
FBAdSettings.setAdvertiserTrackingEnabled()
```
## Banner Ads update
- We had to rethink the structure of banners and banner sizes to make their work clearer and more efficient.
- Each `CASBannerView` has its own unique ad view. ~~Global ad instance for all CASBannerView.~~. 
  > Attention. Several banners can be displayed on one screen.
- Change banner size no longer destroys views of a different size.
- Added `CASBannerView.isAdReady` to check a specific banner view instead of a global banner `CASMediationManager.isAdReady(CASSize.banner)`.
- Added `CASBannerView.refreshInterval` to define a unified refresh interval for the current view instead of using the global `CASSettings.setBannerRefresh(interval:)`.
- Added `CASBannerView.disableAdRefresh()` to disable refresh ad for the current view.
- `CASBannerView.delegate` have migrated from `CASCallback` to use the new `CASBannerView.adDelegate` property with a more intuitive `CASBannerDelegate` protocol.
- Added `CASBannerView.isAutoloadEnabled` property to enable/disable autoload ads for each banner view.
- Removed functionality that very rarely could cause blocking from networks for resizing ads.
- Deprecated `CASMediationManager.setBanner(size:)` in favor of defining the banner size for each `CASBannerView.adSize`.
- Deprecated `CASMediationManager.hideBanner()` in favor of defining the visibility for each `CASBannerView.isHidden`.
## Cross promotion update
- Improved stability and performance.
- Improved iPad support for banners.
- The banner ad content is adjusted to fit the Medium Rectangle size.
- Added load error "Impression cap" when ad creative has reached its daily cap for user.
- Added option of creative to lock rotation of full-screen ads.
- Added option of creative to disable background for full-screen ads.
- Added option of creative to disable banner for full-screen ads.
## Bug Fixes
- Fixed calling UI API on background thread when App Open Ads should be displayed.
## Adapters update
- The composition of the `Optimal` solution has been changed: + Pangle, + TapJoy, + MyTarget, ~~Kidoz~~, ~~FairBid~~, ~~SuperAwesome~~
- Removed support for the following networks: FairBid, Start.IO, MoPub 
- Create new a `Families` solution designed for applications aimed at a children's audience. 

| Network | Version | Dependency | Optimal | Families |
|:-------:|:-------:|-------|:-------:|:-------:|
| Google Ads | [8.13.0](https://developers.google.com/admob/ios/rel-notes)  | `pod 'CleverAdsSolutions-SDK/GoogleAds'` | :white_check_mark: | :white_check_mark: |
| AdColony | [4.7.2](https://github.com/AdColony/AdColony-iOS-SDK/blob/master/CHANGELOG.md)  | `pod 'CleverAdsSolutions-SDK/AdColony'` | :white_check_mark: | :white_check_mark: |
| AppLovin | [10.3.7](https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases)  | `pod 'CleverAdsSolutions-SDK/AppLovin'` | :white_check_mark: | :white_check_mark: |
| IronSource | [7.1.13](https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/)  | `pod 'CleverAdsSolutions-SDK/IronSource'` | :white_check_mark: | :white_check_mark: |
| InMobi | [10.0.1](https://support.inmobi.com/monetize/download-sdk/ios-changelogs)  | `pod 'CleverAdsSolutions-SDK/InMobi'` | :white_check_mark: | :white_check_mark: |
| Vungle | [6.10.5](https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md)  | `pod 'CleverAdsSolutions-SDK/Vungle'` | :white_check_mark: | :white_check_mark: |
| Unity Ads | [4.0.0](https://github.com/Unity-Technologies/unity-ads-ios/releases)  | `pod 'CleverAdsSolutions-SDK/UnityAds'` | :white_check_mark: | :white_check_mark: |
| MyTarget | [5.14.4](https://target.my.com/help/partners/mob/ioshistory/ru)  | `pod 'CleverAdsSolutions-SDK/MyTarget'` | :white_check_mark: | :white_check_mark: |
| Facebook AN | [6.9.0](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog)  | `pod 'CleverAdsSolutions-SDK/FBAudienceNetwork'` | :white_check_mark: |  |
| Mintegral | [7.0.6](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en) | `pod 'CleverAdsSolutions-SDK/Mintegral'` | :white_check_mark: | :white_check_mark: |
| Pangle | 4.2.0.2  | `pod 'CleverAdsSolutions-SDK/Pangle'` | :white_check_mark: | :white_check_mark: |
| Tapjoy | [12.8.1](https://dev.tapjoy.com/en/ios-sdk/Changelog) | `pod 'CleverAdsSolutions-SDK/Tapjoy'` | :white_check_mark: | :white_check_mark: |
| Kidoz | [8.9.1](https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example) | `pod 'CleverAdsSolutions-SDK/Kidoz'` |  | :white_check_mark: |
| SuperAwesome | [8.1.3](https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios) | `pod 'CleverAdsSolutions-SDK/SuperAwesome'` |  | :white_check_mark: |
| Yandex Ads | [4.4.2](https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md)  | `pod 'CleverAdsSolutions-SDK/YandexAds'` |  |  |
| FairBid | Removed | ~~`pod 'CleverAdsSolutions-SDK/FairBid'`~~ |  |  |
| Start.Io | Removed | ~~`pod 'CleverAdsSolutions-SDK/StartApp'`~~ |  |  |
| MoPub | Removed | ~~`pod 'CleverAdsSolutions-SDK/MoPub'`~~ |  |  |
