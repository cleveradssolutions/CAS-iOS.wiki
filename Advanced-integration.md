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
$casVersion = '~> 2.2.1'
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
    <th>Ad Source</th>
    <th>Banner</th>
    <th>Interstitial</th>
    <th>Rewarded</th>
    <th><a href="https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule">COPPA</a></th>
    <th>Privacy Policy</th>
    <th>Changelog</th>
</tr>
</thead>
<tbody>
<tr align="center">
    <td rowspan="2">
        <a href="https://cleveradssolutions.com/">CAS Core</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://cleveradssolutions.com/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/cleveradssolutions/CAS-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Core', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://admob.google.com/home">Google Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://policies.google.com/technologies/ads">Privacy Policy</a></td>
    <td><a href="https://developers.google.com/admob/android/rel-notes">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://unity.com/solutions/unity-ads">Unity Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://unity3d.com/legal/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/Unity-Technologies/unity-ads-android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/UnityAds'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.ironsrc.com/">IronSource</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/IronSource', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.adcolony.com/">AdColony</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.adcolony.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/AdColony', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://kidoz.net/">Kidoz</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://kidoz.net/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.superawesome.com/">SuperAwesome</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://sa-mobile-sdk-android.superawesome.tv">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://vungle.com/">Vungle</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://vungle.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Vungle', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.applovin.com/">AppLovin</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.applovin.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/AppLovin', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.inmobi.com/">InMobi</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.inmobi.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://support.inmobi.com/monetize/download-sdk/android-changelogs">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/InMobi', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.facebook.com/business/marketing/audience-network">Facebook AN</a>
        <br><a href="#audience-network-bidding">#Bidding</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.facebook.com/docs/audience-network/policy/">Privacy Policy</a></td>
    <td><a href="https://developers.facebook.com/docs/audience-network/changelog-android">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/FBAudienceNetwork', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://yandex.com/dev/mobile-ads/">Yandex Ads</a><br>
        <a href="#yandex-ads-proxy">Yandex Ads Proxy</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:heavy_minus_sign:</td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/">Privacy Policy</a></td>
    <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mopub.com/">MoPub</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:heavy_minus_sign:</td>
    <td><a href="https://www.mopub.com/en/legal/privacy">Privacy Policy</a></td>
    <td><a href="https://developers.mopub.com/publishers/android/changelog/">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/MoPub', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://target.my.com/">MyTarget</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://legal.my.com/us/mytarget/privacy/">Privacy Policy</a></td>
    <td><a href="https://target.my.com/help/partners/androidhistory/en">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.start.io/">Start.Io</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.start.io/policy/privacy-policy/">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/StartApp', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.chartboost.com/">Chartboost</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://answers.chartboost.com/en-us/articles/200780269">Privacy Policy</a></td>
    <td><a href="https://answers.chartboost.com/en-us/child_article/android-amazon">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.fyber.com/">Fyber FairBid</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.fyber.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developer.fyber.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/FairBid', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mintegral.com/">Mintegral</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.mintegral.com/en/privacy/">Privacy Policy</a></td>
    <td><a href="http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.tapjoy.com/">Tapjoy(beta)</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.tapjoy.com/legal/players/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://dev.tapjoy.com/en/android-sdk/Changelog/">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>pod 'CleverAdsSolutions-SDK/Tapjoy', $casVersion</code>
    </td>
</tr>
</tbody>
</table>

Tags: ![stable](https://img.shields.io/badge/stable-version-blue) ![beta](https://img.shields.io/badge/beta-version-yellow) ![obsolete](https://img.shields.io/badge/obsolete-version-orange)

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