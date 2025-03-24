> [!NOTE]  
> Please note that the new CAS 4 version is available as an early release and may have issues.

## Changes
CAS 4.0 introduces several enhancements to streamline management and improve the stability of in-app ads:

- **Unified Management:** All ad formats are now managed using a CAS ID string with the new `CASAppOpen`, `CASInterstitial` and `CASRewarded` ad objects. Read more about the new implementation below. Previously, this required working with a `CASMediationManager` instance.
- **Ad Type Management:** Use `CASManagerBuilder.withAdTypes()` only if you continue to use `CASMediationManager` for ad requests. For the new `CASInterstitial` and `CASRewarded` implementations, you should skip this function call.
- **Preloading and Caching:** You can now preload and cache multiple instances of ads for each ad format, reducing latency and improving ad display performance.
- **Support Native Ad format:** Read more about new [Native Ad format implementation](Native-Ads).
- **Single impression delegate**: All ad objects have `CASImpressionDelegate` to collect impression data via new `AdContentInfo` structure. Read more below.
- **Banner View Constructor:** A new constructor for `CASBannerView` has been added that accepts a CAS ID parameter. The old constructor that accepted a `MediationManager` parameter is now deprecated.
- **Show ad with null Activity**: The `present(from: UIViewController?)` method for screen ads no longer requires an `UIViewController`, but it is still recommended to pass an `UIViewController` when possible. The CAS SDK will attempt to determine the last created `UIViewController` of your app.
- **User ID Specification:** The `CAS.targetingOptions.userId` property is now available for specifying the User ID. The previous method using `CASManagerBuilder.withUserID()` has been deprecated.

### RC 5
- Fixed an issue where screen ads could not be displayed with the "Ad already displayed" error due to a load call occurring during ad display.
- Fixed an issue where `CASMediaView` in `UIStackView` could have a size of `0`.
- Fixed a Native Ad content reuse issue from LiftoffMonetize.
- Fixed a rare issue where the load ad call for bidding ad content was lost.
- Improved screen ad content checks for `show()`. 
- Added a Native Ads template for fullscreen sizes where (width > 350 && height > 500) or (width >= 500 && height > 350).
- Added a Native Ads support for CASExchange.
- Added support GPP HDR for Bid Requests.
- Update SDK: Google Ads (12.2.0), Pangle (6.5.0.9), Bigo Ads (4.7.0), Fyber (8.3.6), HyprMX (6.4.2), InMobi (10.8.2), Unity Ads (4.14.0), Vungle (7.4.5), Yandex Ads (7.11.1), YSO Network (1.1.31)


<details><summary>Early beta versions</summary>

### RC 4
- Fixed auto-collection of IRLD to Firebase.
- Fixed a rare issue blocking interstitial loading due to the rewarded extra fill feature.
- Fixed some minor errors in the mediation logic.

### RC 3
- Improved performance of loading multiple ads simultaneously.
- Fixed crash from `[FIRApp appWasConfiguredTwice:usingOptions:]`.
- Fixed Google UMP for iOS App on Mac.
- Fixed `CASChoicesView` size for Native Ads.
- Renamed `adInfo: AdContentInfo?` property to `contentInfo: AdContentInfo?` for each ad format.
- Renamed properties in the `CASBannerView` to be consistent with other ad formats:
  - `adDelegate` to `delegate`
  - `isAdReady` to `isAdLoaded`
  - `loadNextAd` to `loadAd`
- Added new adapter for Prado Ads. Contact our manager if you want to try a new ad network. To integrate, you need to include the adapter to build: `pod 'CleverAdsSolutions-SDK/Prado'`
- Added support Native Ad and AppOpen Ad from Bigo Ads, Pangle, Mintegral, LiftoffMonetize.
- Update Ads SDK versions: GoogleAds 12.0.0, IronSource 8.7.0.0, Chartboost 9.8.1, AudienceNetwork 6.17.0, Mintegral 7.7.7, YandexAds 7.10.1, Pangle 6.5.0.8, Ogury 5.0.2

### RC 2
- Added automatic initialization of the Tenjin SDK when you provide the API key in the CAS SDK initialization parameters. The CAS SDK will handle the `connect()`, `optIn()`, or `optOut()` functions calls for Tenjin SDK. ` .withMediationExtras("tenjin_key", TENJIN_SDK_KEY)`
- Added new adapter for YSO Network. Contact our manager if you want to try a new ad network `pod 'CleverAdsSolutions-SDK/YsoNetwork'`.
- Removed LoopMe adapter support.


</details>

## Integration
Follow the [Project setup page](Home) but use version `4.0.1-rc5`.

## CAS ID
This identifier is typically the application iTunes ID, which helps uniquely identify the ad content
being loaded and displayed.
```swift
let casID = "12345678"
```

## Initialize Ads
You can skip the manual call for ad initialization, and then the SDK will automatically perform the initialization before the first ad load. However, if it's important for you to change the configuration or listen to states of the Consent Flow, make sure to initialize it at least once before the first ad load.
```swift
import CleverAdsSolutions

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Configure CAS.settings before initialize
        CAS.settings.taggedAudience =  Audience.notChildren
        // Configure CAS.targetingOptions before initialize

        _ = CAS.buildManager()
             #if DEBUG
            .withTestAdMode(true) // Use Test ads for debug
             #endif
            .withConsentFlow(ConsentFlow()
                .withCompletionHandler { status in
                     if status == ConsentFlowStatus.obtained {
                        // User consent obtained.
                    }
                 })
            .withCompletionHandler({ initialConfig in
                if let error = initialConfig.error {
                   print("CAS Initialization failed: \(error)")
                } else {
                   print("CAS Initialization completed")
                }
            })
            .create(withCasId: casID)

        return true
    }
}
```

> [!IMPORTANT]  
> Use `CASManagerBuilder.withAdTypes()` only if you continue to use `CASMediationManager` for ad requests. For the new `CASInterstitial` and `CASRewarded` implementations, you should skip this function call.

## Autoload Ad mode
If enabled, the ad will automatically load new content when the current ad is dismissed or completed. Additionally, it will automatically retry loading the ad if an error occurs during the loading process.  

(Deprecated) Previously, you used settings to choose between automatic or manual loading modes. 
```kotlin
CAS.settings.setLoading(mode: CASLoadingManagerMode.manual)
```

With the update to CAS 4.0, you can now configure automatic loading individually for each ad object. Below is an example of using the `isAutoloadEnabled` property **and the default value for each ad format**.
```kotlin
bannerView.isAutoloadEnabled = CAS.settings.getLoadingMode() != CASLoadingManagerMode.manual

interstitialAd.isAutoloadEnabled = false
rewardedAd.isAutoloadEnabled = false
appOpenAd.isAutoloadEnabled = false
```
The `CASNativeLoader` does not have an autoload ad mode.

## CASImpressionDelegate (new)
A functional interface for listening to ad impression events.
```swift
class AppController: UIViewController, CASImpressionDelegate {

    func adDidRecordImpression(info: AdContentInfo) {
        // Called when an ad impression occurs.  
    }
}

```
Each ad format has an `weak var impressionDelegate: CASImpressionDelegate` property within the ad object for registering a delegate.

### AdContentInfo (new)
The deprecated `CASImpression` has been replaced by the new `AdContentInfo` data structure, which contains information about the loaded/displayed ad. You can access `AdContentInfo` using `CASImpressionDelegate` or `var coneInfo: AdContentInfo?` property.

| Name               | Type         | Description                                                                                                                                                             |
| ------------------ | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `format`           | `AdFormat`   | Gets the format of the ad that is shown. See new `AdFormat` enum.                                                                                                       |
| `sourceName`       | `String`     | Gets the display name of the mediated network that purchased the impression.                                                                                            |
| `sourceId`         | `AdCourceId` | Gets the ID of the mediated network that purchased the impression. See new `AdSourceId` enum.                                                                           |
| `sourceUnitId`     | `String`     | Gets the Ad Unit ID from the mediated network that purchased the impression.                                                                                            |
| `creativeId`       | `String?`    | Gets the Creative ID associated with the ad, if available. May be null. You can use this ID to report creative issues to the Ad review team.                            |
| `revenue`          | `Double`     | Gets the revenue generated from the impression, in USD. The revenue value may be either estimated or exact, depending on the precision specified by `revenuePrecision`. |
| `revenuePrecision` | `Int`        | Gets the precision type of the revenue field. See new `AdRevenuePrecision` constants.                                                                                   |
| `impressionDepth`  | `Int`        | Gets the total number of impressions across all ad formats for the current user, across all sessions.                                                                   |
| `revenueTotal`     | `Double`     | Gets the accumulated value of user ad revenue in USD from all ad format impressions.                                                                                    |

## Native Ad (new)
Read more about new [Native Ad format implementation](Native-Ads).

## CASScreenContentDelegate (new)
A delegate for handling events related to screen ad content.   
Each screen ad format has an `weak var delegate: CASScreenContentDelegate` property within the ad object for registering a delegate.
```swift
class AppController: UIViewController, CASScreenContentDelegate {

    func screenAdDidLoadContent(_ ad: any CASScreenContent) {
        // Called when the ad content has been successfully loaded.
    }

    func screenAd(_ ad: any CASScreenContent, didFailToLoadWithError error: AdError) {
        // Called when the ad content fails to load.
    }
    
    func screenAd(_ ad: any CASScreenContent, didFailToPresentWithError error: AdError) {
        // Called when the ad content fails to present.
    }
    
    func screenAdDidPresentContent(_ ad: any CASScreenContent) {
        // Called when the ad content is successfully shown.  
    }

    func screenAdDidClickContent(_ ad: any CASScreenContent) {
        // Called when the ad content is clicked by the user. 
    }

    func screenAdDidDismissContent(_ ad: any CASScreenContent) {
        // Called when the ad content is dismissed. 
    }
}
```


## App Open Ad
The App Open Ad format has been newly implemented in the `CASAppOpen` class. 
```swift
// Can be initialized along with the UIViewControlelr.
let appOpenAd = CASAppOpen(casID: casID)

override func viewDidLoad() {
    super.viewDidLoad()
    // Optionally, you can register delegates.
    let screenContentDelegate: CASScreenContentDelegate = self
    let impressionDelegate: CASImpressionDelegate = self
    
    appOpenAd.delegate = screenContentDelegate
    appOpenAd.impressionDelegate = impressionDelegate
    
    if you want to load ads automatically {
        appOpenAd.isAutoloadEnabled = true // Disabled by default
    } else {
        appOpenAd.loadAd()
    }
    
    if you want ads to be displayed automatically when the app becomes active {
        appOpenAd.isAutoshowEnabled = true // Disabled by default
    }
}

func presentAdIfLoaded() {  
    if (appOpenAd.isAdLoaded) {
        appOpenAd.present(from: self)
    } else {
        appOpenAd.loadAd()
    }
}
```

## Interstitial Ad
The Interstitial Ad format has been newly implemented in the `CASInterstitial` class. 
```swift
// Can be initialized along with the UIViewController.
let interstitialAd = CASInterstitial(casID: casID)

override func viewDidLoad() {
    super.viewDidLoad()
    // Optionally, you can register delegates.
    let screenContentDelegate: CASScreenContentDelegate = self
    let impressionDelegate: CASImpressionDelegate = self
    
    interstitialAd.delegate = screenContentDelegate
    interstitialAd.impressionDelegate = impressionDelegate

    if you want to load ads automatically {
        interstitialAd.isAutoloadEnabled = true // Disabled by default
    } else {
        interstitialAd.loadAd()
    }
    
    if you want ads to be displayed automatically when the app becomes active {
        interstitialAd.isAutoshowEnabled = true // Disabled by default
    }
}

// Not mandatory, but you can check the ad loaded
func isInterstitialAdLoaded() -> Bool {
    return interstitialAd.isAdLoaded
}

func presentInterstitialAd() {
    interstitialAd.present(from: self)
}
```

### Minimum interval between Interstitial ads
Attempting to show a new ad within this interval after the previous ad has closed will result in a call to `CASScreenContentCallback.screenAd(_:didFailToPresentWithError:)` with `AdErrorCode.notPassedInterval`. By default, this interval is set to 0 seconds, or it uses the global `CAS.settings.interstitialInterval` value.
```kotlin
interstitialAd.minInterval = 0
```

## App Return Ad
Automatic display of App Return Ads is available for `CASAppOpen` and `CASInterstitial`. To enable this feature, use the `isAutoshowEnabled` property. Note that the ad must be ready for display at the time of returning to the app. Disabled by default.
```kotlin
appOpenAd.isAutoshowEnabled = true
interstitialAd.isAutoshowEnabled = true
```

## Rewarded Ad
The Interstitial Ad format has been newly implemented in the `CASRewarded class. 
```swift
// Can be initialized along with the UIViewController.
let rewardedAd = CASRewarded(casID: casID)

override func viewDidLoad() {
    super.viewDidLoad()
    // Optionally, you can register delegates.
    let screenContentDelegate: CASScreenContentDelegate = self
    let impressionDelegate: CASImpressionDelegate = self
    
    rewardedAd.delegate = screenContentDelegate
    rewardedAd.impressionDelegate = impressionDelegate

    if you want to load ads automatically {
        rewardedAd.isAutoloadEnabled = true // Disabled by default
    } else {
        rewardedAd.loadAd()
    }
}

// Not mandatory, but you can check the ad loaded
func isRewardedAdLoaded() -> Bool {
    return rewardedAd.isAdLoaded
}

func presentRewardedAd() {
    rewardedAd.present(from: self, userDidEarnRewardHandler: { info in
        // Called when a user earns a reward from the ad.
    })
}
```

## AdError
- The `AdError.description` provides more detailed error information. There can be multiple detailed messages for a single error code. 
- All error code constants moved from `AdError` to `AdErrorCode`.
- New errors have been added: `AdErrorCode.timeout`, `AdErrorCode.reject` and `AdErrorCode.notInitialized`.
