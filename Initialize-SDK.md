> :zap: Before you start  
> Make sure you have correctly [Preparing Mediated Networks](Preparing-Mediated-Networks).

- [Import framework to scripts](#import-framework-to-scripts)
- [Create MediationManager](#initialize-mediationmanager)
- [Get the manager](#get-the-manager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
- [Ads processing](#ads-processing)
- [Retrieve the Version Number](#retrieve-the-version-number)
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
   
<details><summary>Swift</summary>

```swift
@main
class AppDelegate: UIResponder, UIApplicationDelegate {
/* Class body ... */

    var window: UIWindow?
    var manager: CASMediationManager?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Configure CAS.settings before initialize
        // Configure CAS.targetingOptions before initialize
        manager = CAS.buildManager()
            // Set Ad formats used in app
            .withAdTypes(CASType.banner, CASType.interstitial, CASType.rewarded)
            // Set Test ads or live ads
            .withTestAdMode(isTestBuild) 
            // Set User Id (optional)
            .withUserID(userID)
            .withCompletionHandler({ initialConfig in
                if let error = initialConfig.error {
                   print("CAS Initialization failed: \(error)")
                } else {
                   print("CAS Initialization completed")
                }
            })
            // Set CAS ID
            .create(withCasId: casID)
        return true
    }
}

@available(iOS 13.0, *)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
  var window: UIWindow?
  ...
}
```
</details><details><summary>Objective-C</summary>

```objc
@interface AppDelegate : UIResponder <UIApplicationDelegate>
@property (strong, nonatomic) UIWindow *window;
@property (strong, nonatomic) CASMediationManager *manager;
@end

@implementation AppDelegate
/* Class body ... */

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Configure [CAS settings] before initialize
    // Configure [CAS targetingOptions] before initialize

    // Create Manager Builder
    CASManagerBuilder *builder = [CAS buildManager];
    // Set Ad formats used in app
    [builder withAdFlags:CASTypeFlags.banner | CASTypeFlags.interstitial | CASTypeFlags.rewarded];
    // Set Test ads or live ads
    [builder withTestAdMode:isTestBuild];
    // Set User Id (optional)
    [builder withUserID:userId];
    [builder withCompletionHandler:^(id<CASInitialConfig> _Nonnull config) {
        if (config.error) {
            NSLog(@"CAS Initialization failed:" + error");
        } else {
            NSLog(@"CAS Initialization completed");
        } 
    }];
 
    // Set CAS ID and create a manager
    self.manager = [builder createWithCasId:casID];
    return YES;
}
@end
```
</details>

⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
Not following this step will result in noticeable integration issues.

:warning: Some third party networks require a `window: UIWindow?` property in the **AppDelegate**, even when **SceneDelegate** is used.  Missing the property will cause Fatal Error:  
```
Terminating app due to uncaught exception 'NSInvalidArgumentException',  
reason: '-[MyApp.AppDelegate window]: unrecognized selector sent to instance 0x282efc980'
```

## Get the manager
Feel free to call create again to get the manager when you've lost it:
```swift
manager = CAS.buildManager().create(withCasId: casID) 
```
Create will only occur if it is needed.

## Always test with test ads
When building and testing your apps, make sure you use test ads rather than live, production ads. 

⚠️ Warning: If you test with live traffic, some networks might flag this as fraudulent activity. You might also experience issues getting filled due to your waterfall configuration or the network’s targeting parameters. We strongly suggest that you test with live ads when you validate the integration.

The easiest way to load test ads is to use `.withTestAdMode(true)`

⚠️ Key Point: Make sure you replace these test ad mode to `false` before publishing your app.

## Subscribe listener to Ad Loading response
<details><summary>Swift</summary>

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
</details><details><summary>Objective-C</summary>
 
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
- ⚠️ Turning off the processing leads to the complete destruction of the ready ads from memory. And reactivation after destruction requires a new load of ads to memory.
- The state will not be saved between sessions.

## Retrieve the Version Number
To programmatically retrieve the SDK version number at runtime, CAS provides the following method:
```swift
String sdkVersion = CAS.getSDKVersion();
```

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - See the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.