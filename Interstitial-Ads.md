> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Load an ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Show the ad](#show-the-ad)
- [Minimum interval between impressions](#minimum-interval-between-impressions)
- [Some best practices](#some-best-practices)
***

Interstitial ads are full-screen ads that cover the interface of their host app. They're typically displayed at natural transition points in the flow of an app, such as between activities or during the pause between levels in a game. When an app shows an interstitial ad, the user has the choice to either tap on the ad and continue to its destination or close it and return to the app.  

This guide explains how to integrate interstitial ads into an Android app.  

## Load an ad
Manual load Interstitial ads.  
By default, the **auto-load ads mode is used** and a load method does not need to be called.  
If you use `CASLoadingManagerMode.manual` then please call load before each show ad.  
```swift
manager.loadInterstitial()
```

You can get a callback for the successful loading of the ads:  
```swift
manager.adLoadDelegate = delegate;
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```swift
let adLoaded = manager.isAdReady(type: CASType.interstitial)
```
<details><summary>Objective-C</summary>
 
 ```objc
[self.manager isAdReadyWithType:CASTypeInterstitial];
```
</details>

## Show the ad
The `presentInterstitial()` method requires `UIViewController` and [CASCallback](Ad-Content-Callback) instances as arguments. 
- `controller` The controller from which the Interstitial ad should be shown.
- `callback` The callback for Interstitial ad events. The reference to the `callback` is weak and may be removed from memory.
```swift
manager.presentInterstitial(fromRootViewController: self, callback: delegate)
```
<details><summary>Objective-C</summary>

```objc
[manager presentInterstitialFromRootViewController:self callback:delegate];
```
</details>

## Minimum interval between impressions
You can limit the posting of an interstitial ad to a period of time in seconds after the ad is closed, during which display attempts will fail. Unlimited by default 0 seconds.  
That the interval starts only after the Interstitial Ad closes `CASCallback.didClosedAd()`. During interval after ad closed, display attempts will fire event `CASCallback.didShowAdFailed(error:)` with `CASError.intervalNotYetPassed`.  

You can specify minimal interval **before** initialization to allow overrides settings by the web interface for a given session.
```swift
CAS.settings.setInterstitial(interval: interval)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setInterstitialWithInterval:interval];
```
</details>

If you need to wait for a period of time after the start of the app or after showing a Rewarded Ad until next Interstitial Ad impression then call the following method:
```swift
CAS.settings.restartInterstitialInterval()
``` 
<details><summary>Objective-C</summary>

```objc
[[CAS settings] restartInterstitialInterval];
```
</details>

## Some best practices
- All the rootViewController parameters in Ad APIs must be provided to process ad redirects. In the SDK, all redirects use the present method. Therefore, make sure that the passed `rootViewController` parameters are not null and do not have other present controllers. Otherwise the present will fail because `presentedViewController` already exists.
- Consider whether interstitial ads are the right type of ad for your app.  
Interstitial ads work best in apps with natural transition points. The conclusion of a task within an app, like sharing an image or completing a game level, creates such a point. Because the user is expecting a break in the action, it's easy to present an interstitial ad without disrupting their experience. Make sure you consider at which points in your app's workflow you'll display interstitial ads and how the user is likely to respond.
- Remember to pause the action when displaying an interstitial ad.  
There are a number of different types of interstitial ads: text, image, video, and more. It's important to make sure that when your app displays an interstitial ad, it also suspends its use of some resources to allow the ad to take advantage of them. For example, when you make the call to display an interstitial ad, be sure to pause any audio output being produced by your app.
- Allow for adequate loading time.  
Just as it's important to make sure you display interstitial ads at an appropriate time, it's also important to make sure the user doesn't have to wait for them to load. Loading the ad in advance by calling `loadInterstitial` before you intend to call `presentInterstitial` can ensure that your app has a fully loaded interstitial ad at the ready when the time comes to display one.
- Don't flood the user with ads.  
While increasing the frequency of interstitial ads in your app might seem like a great way to increase revenue, it can also degrade the user experience and lower clickthrough rates. Make sure that users aren't so frequently interrupted that they're no longer able to enjoy the use of your app.

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - See the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.