> :zap: Before you start  
> Make sure you have correctly [Preparing Mediated Networks](Preparing-Mediated-Networks).

- [Import framework to scripts](#import-framework-to-scripts)
- [Create MediationManager](#initialize-mediationmanager)
- [Ads processing](#ads-processing)
- [Retrieve the Version Number](#retrieve-the-version-number)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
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
A `CAS ID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID. 
   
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

> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
Not following this step will result in noticeable integration issues.

:warning: Some third party networks require a `window: UIWindow?` property in the **AppDelegate**, even when **SceneDelegate** is used.  Missing the property will cause Fatal Error:  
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

## Subscribe listener to Ad Loading response
```swift
class AdLoadDelegate: CASLoadDelegate{
    init(manager:CASMediationManager){
        manager.adLoadDelegate = self // Weak reference
    }
    func onAdLoaded(_ adType: CASType){
        // Callback on AdType loaded and ready to shown.
    }
    func onAdFailedToLoad(_ adType: CASType, withError error: String?){
        // Callback on AdType failed to load and cant be shown.
    }
}
```
<details><summary>Objective-C</summary>
 
```objc
@interface ViewController : UIViewController<CASLoadDelegate>
@end

@implementation ViewController
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  // Create CASMediationManager
  self.manager.adLoadDelegate = self; // Weak reference
}

- (void)onAdLoaded:(enum CASType)adType {
    // Callback on AdType loaded and ready to shown.
}
- (void)onAdFailedToLoad:(enum CASType) adType withError:(NSString *)error {
    // Callback on AdType failed to load and cant be shown.
}
@end
```
</details>

> ⚠️ Please for `CASType.Banner` use new [CASBannerDelegate](Banner-Ads#ad-events) instead.


***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - See the [Privacy section](Regulation-Settings) for ensuring your application is compliant with privacy regulations.