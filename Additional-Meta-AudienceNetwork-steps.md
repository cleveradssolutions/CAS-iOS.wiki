> :zap: Before you start  
> Make sure you have correctly [update app Info.plist](Update-app-Info.plist).
***

## iOS Advertising Tracking Enabled for Audience Network
Implement the [setAdvertiserTrackingEnabled](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/advertising-tracking-enabled) flag, irrespective of the use of mediation, to inform Facebook whether to use the data to deliver personalized ads.  
Set flag to inform Audience Network to use the data to deliver personalized ads in line with your own legal obligations, platform terms, and commitments you’ve made to your users.
```swift
import CleverAdsSolutions
import FBAudienceNetwork

func requestATT(){
    FBAdSettings.setAdvertiserTrackingEnabled(enabled)
    CAS.create(...)
}
```
## Facebook’s Limited Data Use flag in California
For information about how to implement Facebook’s Limited Data Use flag in California, visit [Facebook’s developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options).  

If you do not want to enable Limited Data Use (LDU) mode, pass an empty string array:
```swift
FBAdSettings.setDataProcessingOptions(modes: [])  
```
To enable LDU for users and specify user geography, call `setDataProcessingOptions` in a form like this:
```swift
FBAdSettings.setDataProcessingOptions(modes: ["LDU"], country: 1, state: 1000)  
```

***
> 🔗 **Done! What’s Next?**  
> 
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.