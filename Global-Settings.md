> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
- [Muted Ad sounds](#muted-ad-sounds)
- [Waterfall Loading Mode](#waterfall-loading-mode)
- [Analytics collection](#analytics-collection)
- [Measure ad revenue](#measure-ad-revenue)
***

## Muted Ad sounds
Indicates if the application’s audio is muted. Affects initial mute state for all ads.  
Use this method only if your application has its own volume controls.
```swift
CAS.settings.setMuteAdSounds(to: false)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setMuteAdSoundsTo:NO];
```
</details>

## Waterfall Loading Mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
The CAS SDK provides an “auto-request” feature to address this problem.  
By default, CAS SDK starts with auto-request enabled for all managers.  

This means two things:
- When a user finishes watching an ad, CAS immediately tries to replace that ad.
- When a certain placement has trouble obtaining a fill (no traditional mediated network has available inventory and no programmatic demand is bidding within a predetermined amount of time), CAS continues trying to ensure that placement gets a fill by restarting the entire ad request process. This is performed in exponentially increasing time intervals to optimize the chances of getting a fill while minimizing usage of device resources.  

However, you can choose to disable auto-request when you set `manual` loading mode.

|        Mode        |  Load<sup>[*1](#load-f-1)</sup>  | Impact on App performance | Memory usage |        Actual ads<sup>[*2](#actual-f-2)</sup>       |
|:------------------:|:------:|:-------------------------:|:------------:|:------------------------:|
|   fastestRequests  |  Auto  |         Very high         |     High     |       Most relevant      |
|    fastRequests    |  Auto  |            High           |    Balance   |      High relevance      |
|  optimal *(Default)*  |  Auto  |          Balance          |    Balance   |          Balance         |
|   highPerformance  |  Auto  |            Low            |      Low     |       Possible loss      |
| highestPerformance |  Auto  |          Very low         |      Low     |       Possible loss      |
|       manual      | Manual<sup>[*3](#manual-f-3)</sup> |          Very low         |      Low     | Depends on the frequency |

```swift
CAS.settings.setLoading(mode: CASLoadingManagerMode.optimal)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setLoadingWithMode:CASLoadingManagerModeOptimal];
```
</details>

<b id="load-f-1">^1</b>: Auto control load mediation ads starts immediately after initialization and will prepare displays automatically.  

<b id="actual-f-2">^2</b>: Potential increase in revenue by increasing the frequency of ad requests. At the same time, it greatly affects the performance of the application.  

<b id="manual-f-3">^3</b>: Manual control loading mediation ads requires manual preparation of advertising content for display. Use ad loading methods before trying to show: `CASMediationManager.loadInterstitial(), CASMediationManager.loadRewardedAd(), CASBannerView.loadNextAd()`.  

## Analytics collection
Sets CAS analytics collection is enabled for this app on this device.    
By default it is disabled. This setting is persisted across app sessions. 
```swift
CAS.settings.setAnalyticsCollection(enabled: true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setAnalyticsCollectionWithEnabled:YES];
```
</details>

> ❕The Analytics collection has no effect on ad revenue.  

## Measure ad revenue
Measuring your revenue sources helps you understand the lifetime value of your users and grow your app business.  
Started from CAS 2.8.0 SDK have feature to automatic measurement of ad revenue. 
You can contact support to link your CAS app to Google Analytics.  
The Firebase SDK for Google Analytics automatically logs the [ad_impression](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#public-static-final-string-ad_impression) event whenever your users see an ad impression. The alternative event name can be `CAS_Impression`.

CAS provide [Impression-level revenue data](Ad-Content-Callback#impression-metadata) that you can then use to log Google Analytics `ad_impression` events.

***
> **What’s Next?**  
>
> - Please see the [Privacy section](Regulation-Settings) for ensuring your application is compliant with privacy regulations.
> - [Initialize SDK](Initialize-CAS)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)