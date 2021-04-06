> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies.
No additional code is required for each partner network.  

Any of the dependencies of the partner frameworks have an implicit CAS Core dependency.
1. Open your project's Podfile. 
2. Add the following lines to the beginning of podfile:
```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/cleveradssolutions/CAS-Specs.git'
$casVersion = '~> 2.1.4'
```
> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)  

3. Add mediation a pod lines from a table below to your app's target:
```ruby
pod 'CleverAdsSolutions-SDK/[First network]', $casVersion
pod 'CleverAdsSolutions-SDK/[Second network]', $casVersion
pod ...
```
4. Then from the command line run:
```ruby
pod install --repo-update
```

<table>
    <thead>
        <tr>
            <th>Mediation</th>
            <th>Banner</th>
            <th>Interstitial</th>
            <th>Rewarded</th>
            <th><a href="https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule" target="_blank" rel="noopener noreferrer">COPPA</a></th>
            <th>Privacy Policy</th>
            <th>Changelog</th>
        </tr>
    </thead>
    <tbody>
        <tr align="center">
            <td rowspan="2">
                <a href="https://cleveradssolutions.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/cleveradssolutions/CAS-Specs/master/CAS.json" alt="CAS childrens-online-privacy-protection-rule"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://cleveradssolutions.com/privacy-policy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/cleveradssolutions/CAS-iOS/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Core', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://admob.google.com/home" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/Google-Mobile-Ads-SDK?label=Google%20Ads" alt="Google Ads"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://policies.google.com/technologies/ads" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developers.google.com/admob/ios/rel-notes" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://unity.com/solutions/unity-ads" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/UnityAds?label=Unity%20Ads" alt="Unity Ads"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://unity3d.com/legal/privacy-policy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/Unity-Technologies/unity-ads-ios/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.ironsrc.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/IronSourceSDK?label=IronSource" alt="IronSource"></a>
            </td>
            <td>:heavy_minus_sign:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/IronSource', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.adcolony.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/AdColony?label=AdColony" alt="AdColony"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.adcolony.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/AdColony/AdColony-iOS-SDK/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/AdColony', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://kidoz.net/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/badge/Kidoz-8.9.0-blue" alt="Kidoz"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://kidoz.net/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.superawesome.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/badge/SupweAwesome-7.2.19-blue" alt="SuperAwesome"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://vungle.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/VungleSDK-iOS?label=Vungle" alt="Vungle"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://vungle.com/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Vungle', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.applovin.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/AppLovinSDK?label=AppLovin" alt="AppLovin"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.applovin.com/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/AppLovin', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.start.io/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/StartAppSDK?label=Start.Io" alt="Start.Io"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.start.io/policy/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td>:heavy_minus_sign:</td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/StartApp', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.inmobi.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/InMobiSDK?label=InMobi" alt="InMobi"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.inmobi.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://support.inmobi.com/monetize/download-sdk/ios-changelogs" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/InMobi', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.facebook.com/business/marketing/audience-network" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/FBAudienceNetwork?label=Audience%20Network" alt="Audience Network"></a>
            <br><a href="#audience-network-bidding">FAN Bidding</a>
                </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://developers.facebook.com/docs/audience-network/policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developers.facebook.com/docs/audience-network/changelog-ios" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/FBAudienceNetwork', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://yandex.com/dev/mobile-ads/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/YandexMobileAds?label=Yandex%20Ads" alt="Yandex Ads"></a><br>
                <a href="#yandex-ads-proxy">Yandex Ads Proxy</a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:heavy_minus_sign:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6">Official <code>pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion</code><br>
                Proxy <code>pod 'CleverAdsSolutions-SDK/YandexAdsProxy', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.mopub.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/mopub-ios-sdk?label=MoPub" alt="MoPub"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:heavy_minus_sign:</td>
            <td><a href="https://www.mopub.com/en/legal/privacy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developers.mopub.com/publishers/ios/changelog/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/MoPub', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://target.my.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/myTargetSDK?label=MyTarget" alt="MyTarget"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://legal.my.com/us/mytarget/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://target.my.com/help/partners/ioshistory/en" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.fyber.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/FairBidSDK?label=FairBid" alt="Fyber"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.fyber.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developer.fyber.com/hc/en-us/articles/360010021878-FairBid-iOS-SDK-Changelog" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/FairBid', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.chartboost.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/ChartboostSDK?label=Chartboost" alt="Chartboost"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://answers.chartboost.com/en-us/articles/200780269" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://answers.chartboost.com/en-us/child_article/ios-ios-swift" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.tapjoy.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/TapjoySDK?color=yellow&label=Tapjoy" alt="Tapjoy"></a>
            </td>
            <td>:heavy_minus_sign:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.tapjoy.com/legal/players/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://dev.tapjoy.com/en/ios-sdk/Changelog" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Tapjoy', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.fyber.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/badge/Fyber-7.8.2-orange" alt="Fyber"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td><a href="https://www.fyber.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developer.fyber.com/hc/en-us/articles/360010922578-Marketplace-iOS-Changelog" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Fyber', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://advertising.amazon.com/" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/AmazonAd?color=orange&label=AmazonAd" alt="Amazon Ad"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:heavy_minus_sign:</td>
            <td>:heavy_minus_sign:</td>
            <td>:heavy_minus_sign:</td>
            <td><a href="https://advertising.amazon.com/legal/privacy-notice" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://developer.amazon.com/docs/mobile-ads/mb-ios-release-notes.html" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/AmazonAd', $casVersion</code></td>
        </tr>
        <tr align="center">
            <td rowspan="2">
                <a href="https://www.verizonmedia.com/advertising/solutions#/mobile" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/cocoapods/v/Verizon-Ads-StandardEdition?color=orange&label=Verizon" alt="Verizon Media"></a>
            </td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:white_check_mark:</td>
            <td>:heavy_minus_sign:</td>
            <td><a href="https://www.verizonmedia.com/policies/us/en/verizonmedia/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
            <td><a href="https://sdk.verizonmedia.com/standard-edition/releasenotes-ios.html" target="_blank" rel="noopener noreferrer">Changelog</a></td>
        </tr>
        <tr>
            <td colspan="6"><code>pod 'CleverAdsSolutions-SDK/Verizon', $casVersion</code></td>
        </tr>
    </tbody>
</table>

Tags: ![stable](https://img.shields.io/badge/stable-version-blue) ![beta](https://img.shields.io/badge/beta-version-yellowgreen) ![obsolete](https://img.shields.io/badge/obsolete-version-orange)

## Audience Network Bidding
Audience Network to become bidding only in 2021. Read more on [Audience Network blog post](https://www.facebook.com/audiencenetwork/news-and-insights/audience-network-to-become-bidding-only-beginning-with-ios-in-2021/).  
To use the FAN Bidding, you need to add the FairBid dependency to your build gradle.

## Yandex Ads Proxy
If you have problems on download Yandex Ads SDK then you can use the following proxy dependency instead.
```ruby
pod 'CleverAdsSolutions-SDK/YandexAdsProxy'
```

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Follow our integration guides and configure our sdk:
>   - [Configuring SDK](Configuring-SDK)
> - [Verify your integration](Verify-Integration)