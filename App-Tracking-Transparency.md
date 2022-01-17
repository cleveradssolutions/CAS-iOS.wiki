> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [User Tracking Usage Description](#user-tracking-usage-description)
- [Request Tracking Authorization](#request-tracking-authorization)
- [Avoid Apple rejecting your build](#avoid-apple-rejecting-your-build)
***
With iOS 14.5 and later, you need to receive the user’s permission through the [AppTrackingTransparency framework](https://developer.apple.com/documentation/apptrackingtransparency) in order to track them or access their device’s advertising identifier. Tracking refers to the act of linking user or device data collected from your app with user or device data collected from other companies’ apps, websites, or offline properties for targeted advertising or advertising measurement purposes. Tracking also refers to sharing user or device data with data brokers.  

To request permission to track the user and access the device’s advertising identifier, use the AppTrackingTransparency framework. You must also include a purpose string in the system prompt that explains why you’d like to track the user. Unless you receive permission from the user to enable tracking, the device’s advertising identifier value will be all zeros and you may not track them as described above.

> For more information, see: [Apple User Privacy and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/).  


## User Tracking Usage description
Before display the [App Tracking Transparency authorization request](https://developer.apple.com/app-store/user-privacy-and-data-use/) for accessing the IDFA, update your `Info.plist` to add the `NSUserTrackingUsageDescription` key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized ads to you.</string>
```
Some examples include:
- Your data will be used to provide you a better and personalized ad experience.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use, the device you are on, and the country you are in.  

## Request Tracking Authorization
To present the authorization request, call `requestTrackingAuthorizationWithCompletionHandler:`. We recommend waiting for the completion callback prior to initialize ads, so that if the user grants the App Tracking Transparency permission, the CAS mediation can use the IDFA in ad requests.
```swift
import AppTrackingTransparency
import AdSupport
...
func requestIDFA() {
  ATTrackingManager.requestTrackingAuthorization(completionHandler: { status in
    // Tracking authorization completed. Start initialize CAS here.
    CAS.create(...)
  })
}
```

⭐ Key Point: For a better user experience, we recommend adding a **Pre permission pop-up** preceding the call to `requestTrackingAuthorizationWithCompletionHandler:` to clarify the permission and data usage to users.  
The pre permission pop-up is used to improve the likelihood of receiving tracking authorization from your app users. It is designed to appear before your app calls Apple’s App Tracking Transparency (ATT) prompt, and provides a soft-launch to Apple’s ATT prompt to help you to optimize your users permissions opt-in.

## Avoid Apple rejecting your build
When submitting for review, please include one of the following information in the Review Notes section for each version of your app on App Store Connect.
- My app have enabled the AppTrackingTransparency framework permission request for iOS 14.5+ only. 
- My app does not include AppTrackingTransparency framework.

***
> **What’s Next?**  
> 
> - Integrate mediation frameworks:
>   - [Optimal Ads solution](Optimal-Ads-solution)
>   - [Cross promotion](Cross-promotion)
>   - [Advanced integration](Advanced-integration)