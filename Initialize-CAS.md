> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

- [Import framework to scripts](#import-framework-to-scripts)
- [Create MediationManager](#initialize-mediationmanager)
- [Ads processing](#ads-processing)
- [Retrieve the Version Number](#retrieve-the-version-number)
- [Targeting options](#targeting-options)
***

## Import framework to scripts
Swift:
```swift
import CleverAdsSolutions
```
Objective-C:
```objc
@import CleverAdsSolutions;
// OR
#import <CleverAdsSolutions/CleverAdsSolutions-Swift.h>
```

## Initialize MediationManager
In most cases, a `casID` is the same as your application store ID.
- A store ID of an iOS app uniquely identifies your app in the Apple App Store.
- You can find an app's store ID in the URL of your app’s Apple App Store listing. For example, the URL of an app page is `apps.apple.com/us/app/id123456789`. The app's store ID is `123456789`.
-  If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). 
- In a real app, it is important that you use your actual CAS manager ID.  

 > <img alt="Danger" src="https://github.com/cleveradssolutions/.github/blob/main/badge/danger.svg"><br>
> Do not initialize mediated advertising SDKs (CAS does that for you).  
> Not following this step will result in noticeable integration issues.

```swift
@main
class AppDelegate: UIResponder, UIApplicationDelegate {
/* Class body ... */

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Configure CAS.settings before initialize
        // Configure CAS.targetingOptions before initialize
        let manager = getAdManager()
        return true
    }
    
    func getAdManager() -> CASMediationManager {
        return CAS.buildManager()
            // List Ad formats used in app
            .withAdTypes(CASType.banner, CASType.interstitial, CASType.rewarded)
            // Set Test ads or live ads
            .withTestAdMode(isTestBuild) 
            .withCompletionHandler({ initialConfig in
                if let error = initialConfig.error {
                   print("CAS Initialization failed: \(error)")
                } else {
                   print("CAS Initialization completed")
                }
            })
            // Set your CAS ID
            .create(withCasId: casID)
    }
}

@available(iOS 13.0, *)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
  var window: UIWindow?
  ...
}
```
<details><summary>Objective-C</summary>

```objc
@interface AppDelegate : UIResponder <UIApplicationDelegate>
@property (strong, nonatomic) UIWindow *window;
@end

@implementation AppDelegate
/* Class body ... */

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Configure [CAS settings] before initialize
    // Configure [CAS targetingOptions] before initialize
    CASMediationManager* manager = [self getAdManager];
    return YES;
}

- (CASMediationManager *)getAdManager{
    CASManagerBuilder* builder = [CAS buildManager];
    // List Ad formats used in app
    [builder withAdFlags:CASTypeFlagsBanner | CASTypeFlagsInterstitial | CASTypeFlagsRewarded];
    [builder withTestAdMode:isTestBuild];
    [builder withCompletionHandler:^(id<CASInitialConfig> _Nonnull config) {
        if (config.error) {
            NSLog(@"CAS Initialization failed: %@", config.error);
        } else {
            NSLog(@"CAS Initialization completed");
        }
    }];
    return [builder createWithCasId:casID];
}
@end
```
</details>

> <img alt="Issue" src="https://github.com/cleveradssolutions/.github/blob/main/badge/issue.svg"><br>
> Some third party networks require a `window: UIWindow?` property in the `AppDelegate`, even when `SceneDelegate` is used.  Missing the property will cause Fatal Error:  
```
Terminating app due to uncaught exception 'NSInvalidArgumentException',  
reason: '-[MyApp.AppDelegate window]: unrecognized selector sent to instance 0x282efc980'
```

## Ads processing
CAS have functionality to limit the processing of specific `CASType`.  
This can be useful when you need to improve application performance by turning off unused formats.  
Or if you have determined that the user will no longer need to be shown ads, for example after purchase.  
List the `CASType` that will be used in your application:
```swift
.withAdTypes(CASType.banner, CASType.interstitial, CASType.rewarded)
```

🌟 Your choice helps us configuring mediation in the most effective way for you, depending on the chosen ad formats.  

Also, the state can be changed after initialization using the following methods:
```swift
manager.setEnabled(true, type: CASType.Interstitial)
```
- If processing is inactive then all calls to the selected ad type will fail with error `CASError.managerIsDisabled`.
- The state will not be saved between sessions.
- ⚠️ Turning off the processing leads to the complete destruction of the ready ads from memory. And reactivation after destruction requires a new load of ads to memory.

## Retrieve the Version Number
To programmatically retrieve the SDK version number at runtime, CAS provides the following method:
```swift
String sdkVersion = CAS.getSDKVersion();
```

## Targeting options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.  
Set user age. Limitation: 1-99 and 0 is 'unknown'
```swift
CAS.targetingOptions.setAge(12)
```
Set user gender.
```swift
CAS.targetingOptions.setGender(CASTargetingOptions.Gender.male)
```
Set the user's current location. Location data is not used to CAS; however, it may be used by third party ad networks.
```swift
CAS.targetingOptions.setLocation(latitude: userLatitude, longitude: userLongitude)
```

The SDK can automatically collects location data if the user allowed the app to track the location.  Disabled by default. 
```swift
CAS.settings.setTrackLocation(enabled:true)
```
> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Do not use Location just for advertising. Your app should have a valid use case for it as well.

***
>  🔗 **Done! What’s Next?**  
> 
>  - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
>   - [Verify Integration](Verify-Integration)
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)