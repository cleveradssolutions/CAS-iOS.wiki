> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
- [Track Location](#track-location)
- [Debug log mode](#debug-log-mode)
- [Test Device IDs](#test-device-ids)
- [Muted Ad sounds](#muted-ad-sounds)
- [Waterfall Loading Mode](#waterfall-loading-mode)
- [Analytics collection](#analytics-collection)
- [Targeting Options](#targeting-options)
***

## Track Location
The SDK automatically collects location data if the user allowed the app to track the location.  
Enables or disables collecting location data.  
Disabled by default.
```swift
CAS.settings.setTrackLocation(enabled:true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setTrackLocationWithEnabled:YES];
```
</details>

## Debug mode
The enabled Debug Mode will display a lot of useful information for debugging about the states of the sdk with tag CAS.   
Disabling Debug Mode may improve application performance.  
Disabled by default.  

```swift
CAS.settings.setDebugMode(true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setDebugMode:YES];
```
</details>

## Test Device IDs
Identifiers corresponding to test devices which will always request test ads.  
The test device identifier for the current device is logged to the console when the first ad request is made.

```swift
CAS.settings.setTestDevice(["test-device-id"])
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setTestDeviceWithIds:testDeviceIDsArray];
```
</details>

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
> The Analytics collection has no effect on ad revenue.  
```swift
CAS.settings.setAnalyticsCollection(enabled: true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setAnalyticsCollectionWithEnabled:YES];
```
</details>

### Implement a analytics event handler
```swift
class AppDelegate: UIResponder, UIApplicationDelegate, CASAnalyticsHandler {
/* Class body ... */

    var window: UIWindow?
    var manager: CASMediationManager?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Set weak reference to analytics handler
        CASAnalytics.handler = self
        CAS.settings.setAnalyticsCollection(enabled: true)
    
        // TODO: Initialize CAS manager
        return true
    }
    
    override func log(_ eventName: String, _ map: [String: Any]){
      // For example Firebase Analytics implementation
      Analytics.logEvent(eventName, parameters: map)
    }
}
```
<details><summary>Objective-C</summary>

```objc
@interface AppDelegate : UIResponder <UIApplicationDelegate, CASAnalyticsHandler>
@property (strong, nonatomic) UIWindow *window;
@property (strong, nonatomic) CASMediationManager *manager;
@end

@implementation AppDelegate
/* Class body ... */

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Set weak reference to analytics handler
    [CASAnalytics setHandler:self];
    [[CAS settings] setAnalyticsCollectionWithEnabled:YES];
    
    // TODO: Initialize CAS manager
    return YES;
}
@end

- (void)log:(NSString *)eventName:(NSDictionary<NSString *, id> *)map {
    // For example Firebase Analytics implementation
    [FIRAnalytics logEventWithName:eventName parameters:map];
}
```
</details>

## Targeting Options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.
```swift
// Set user age. Limitation: 1-99 and 0 is 'unknown'
CAS.targetingOptions.setAge(12)
// Set user gender
CAS.targetingOptions.setGender(CASTargetingOptions.Gender.male)
// The user's current location.
// Location data is not used to CAS; however, it may be used by 3rd party ad networks.
// Do not use Location just for advertising.
// Your app should have a valid use case for it as well.
CAS.targetingOptions.setLocation(latitude: userLatitude, longitude: userLongitude)
```

***
> **What’s Next?**  
>
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)