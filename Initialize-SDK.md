> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Import framework to scripts](#import-framework-to-scripts)
- [Create MediationManager](#create-mediationmanager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
- [CAS class description](#cas-class-description)
***

## Import framework to scripts
Swift:
```swift
import CleverAdsSolutions
```
Objective-C:
```objc
#import <CleverAdsSolutions/CleverAdsSolutions-Swift.h>
```

## Create MediationManager
- An `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS.  
The manager ID is added to your app's code and used to identify ad requests.  
If you haven't created an CAS account and registered an app yet, now's a great time to do so.  
In a real app, it is important that you use your actual CAS manager ID.  
- An `enableTypes` is option to increase application performance by initializing only those ad types that will be used.  
Ad types processing can be enabled manually after initialize with use `manager.setEnabled`.  
- An `demoAdMode` is optional to enable Test ad mode that will always request test ads.  
If you're just looking to experiment with the SDK in a Hello World app, though, you can use the `demoAdMode = true` and any manager ID string.  
- `onInit` is optional subscribe to initialization finish.    

`CAS.create` can be called for different identifiers to create different managers. 

> :warning: Some third party networks require a `window: UIWindow?` property in the **AppDelegate**, even when **SceneDelegate** is used.  
> Missing the property will cause Fatal Error:  
>Terminating app due to uncaught exception 'NSInvalidArgumentException',  
>reason: '-[MyApp.AppDelegate window]: unrecognized selector sent to instance 0x282efc980'
```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
/* Class body ... */

    var window: UIWindow?
    var manager: CASMediationManager?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Configure CAS.settings before initialize
        // Configure CAS.targetingOptions before initialize
        manager = CAS.create(
          managerID: ownIdentifier,
          enableTypes: [CASTypeFlags.banner, CASTypeFlags.interstitial, CASTypeFlags.rewarded], 
          demoAdMode: isTestBuild, 
          onInit: { success, error in  
              // CAS manager initialization done  
          }  
        )  
        return true
    }
}

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
  var window: UIWindow?
  ...
}
```
<details><summary>Objective-C</summary>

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
    self.manager =
        [CAS createWithManagerID:own_identifier
                     enableTypes:CASTypeInt.everything
                      demoAdMode:YES
                          onInit:^(BOOL complete, NSString *_Nullable error) {
             // CAS manager initialization done  
         }];
    return YES;
}
@end
```
***
</details>

> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
Not following this step will result in noticeable integration issues.

## Always test with test ads
When building and testing your apps, make sure you use test ads rather than live, production ads. Failure to do so can lead to suspension of your account.

The easiest way to load test ads is to use `.withTestAdMode(true)`

⚠️ Key Point: Make sure you replace these test ad mode to `false` before publishing your app.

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
- (void)onAdLoaded:(enum CASType)adType {
    // Callback on AdType loaded and ready to shown.
}
- (void)onAdFailedToLoad:(enum CASType) adType withError:(NSString *)error {
    // Callback on AdType failed to load and cant be shown.
}
@end
```
***
</details>

## CAS class description
The `CAS` class gives access to all the possibilities of the SDK.
Singleton instance of `CASSettings` to configure all mediation managers.
```swift
let sdkSettings = CAS.settings
```
Singleton instance of `CASTargetingOptions` to inform SDK of the users details.
```swift
let targetingOptions = CAS.targetingOptions
```
Last initialized instance of `CASMediationManager` stored with strong pointer. May be **nil** before calling the `CAS.create` function.
```swift
let lastManager = CAS.manager
```
The CAS SDK version string
```swift
let sdkVersion = CAS.getSDKVersion()
```

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)