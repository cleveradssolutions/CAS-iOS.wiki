> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Swift](#swift)
- [Objective-C](#objective-c)
***

## Swift
Import framework to scripts:
```swift
import CleverAdsSolutions
```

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

## Objective-C
Import framework to scripts:
```objc
#import <CleverAdsSolutions/CleverAdsSolutions-Swift.h>
```

The `CAS` class gives access to all the possibilities of the SDK.
Singleton instance of `CASSettings` to configure all mediation managers.
```objc
CASSettings *sdkSettings = [CAS settings]
```
Singleton instance of `CASTargetingOptions` to inform SDK of the users details.
```objc
CASTargetingOptions *targetingOptions = [CAS targetingOptions]
```
Last initialized instance of `CASMediationManager` stored with strong pointer. May be **nil** before calling the `[CAS create]` function.
```objc
CASMediationManager *lastManager = [CAS manager]
```
The CAS SDK version string
```objc
NSString *sdkVersion = [CAS getSDKVersion]
```

## Don’t forget to implement app-ads.txt
For both iOS and Android integrations, we encourage our partners to adopt this file and help us combat ad fraud.  
Read detailed instructions on [how to create and upload your app-ads.txt file](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt).

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)