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
$casVersion = '~> 2.6.1'
```
> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)  

3. Add mediation a pod lines from a table below to your app's target:
```ruby
pod 'CleverAdsSolutions-SDK/[First network]', $casVersion
pod 'CleverAdsSolutions-SDK/[Second network]', $casVersion
pod ...
```
4. From the command line run in directory with Podfile:
```ruby
pod install --repo-update
```
5. Open XCode `.xcworkspace` to use cocoa pods in your project.

<table>
<thead>
<tr>
    <th>Ad Source</th>
    <th>Banner</th>
    <th>Interstitial</th>
    <th>Rewarded</th>
    <th>Privacy Policy</th>
    <th>Changelog</th>
</tr>
</thead>
<tbody>
<tr align="center">
    <td rowspan="2">
        <a href="https://admob.google.com/home">Google Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://policies.google.com/technologies/ads">Privacy Policy</a></td>
    <td><a href="https://developers.google.com/admob/ios/rel-notes">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://unity3d.com/legal/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/Unity-Technologies/unity-ads-ios/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.ironsrc.com/">IronSource</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://www.adcolony.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AdColony/AdColony-iOS-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://kidoz.net/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://superawesome-ios-sdk.readthedocs.io/en/latest/CHANGELOG.html">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://vungle.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://www.applovin.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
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
    <td><a href="https://www.inmobi.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://support.inmobi.com/monetize/download-sdk/ios-changelogs">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/InMobi', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.facebook.com/business/marketing/audience-network">Facebook AN</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.facebook.com/docs/audience-network/policy/">Privacy Policy</a></td>
    <td><a href="https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/FBAudienceNetwork', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://yandex.com/dev/mobile-ads/">Yandex Ads</a><br>
        <a href="#yandex-ads-proxy">#Proxy</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:heavy_minus_sign:</td>
    <td>:heavy_minus_sign:</td>
    <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/">Privacy Policy</a></td>
    <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://target.my.com/">MyTarget</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://legal.my.com/us/mytarget/privacy/">Privacy Policy</a></td>
    <td><a href="https://target.my.com/help/partners/ioshistory/en">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mintegral.com/">Mintegral</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.mintegral.com/en/privacy/">Privacy Policy</a></td>
    <td><a href="http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.pangleglobal.com/">Pangle</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.pangleglobal.com/privacy/enduser-en">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/Pangle', $casVersion</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.tapjoy.com/">Tapjoy</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.tapjoy.com/legal/players/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://dev.tapjoy.com/en/ios-sdk/Changelog">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>pod 'CleverAdsSolutions-SDK/Tapjoy', $casVersion</code>
    </td>
</tr>
</tbody>
</table>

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
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)