- [Enable SKAdNetwork to track conversions](#enable-skadnetwork-to-track-conversions)
- [Request App Tracking Transparency authorization](#request-app-tracking-transparency-authorization)
***

In iOS 14, Apple introduced global privacy changes that you need to comply with. This section explains how to comply with these changes and thereby avoid a material drop in revenue.

[SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork) is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.  

Going forward, fewer campaigns can rely on the IDFA to track ad campaign performance. Supporting SKAdNetwork will increase the number of eligible campaigns that may serve on your app which will increase demand and therefore eCPMs.  

## Enable SKAdNetwork to track conversions
To enable this functionality, update the `SKAdNetworkItems` key with an additional dictionary that defines `SKAdNetworkIdentifier` value in your [Info.plist](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps?language=objc).

An up-to-date list of SKAdNetwork partners can be found in the repository: [SKAdNetworkItems.xml](https://github.com/cleveradssolutions/CAS-iOS/blob/master/SKAdNetworkItems.xml)

> ⭐ **Note:** Additional `SKAdNetworkIdentifier` values may be added in the future. We recommend checking back on this page for updates.

## Request App Tracking Transparency authorization
iOS 14 and above requires publishers to obtain permission to track the user's device across applications.  

> ⭐ Key Point: If you decide to include App Tracking Transparency (ATT) in your app, you can use the User Messaging Platform (UMP) SDK to trigger an IDFA explainer that gives users some context of why you're asking for this permission. Be aware that the usage of the UMP SDK affects all users of your app.  
> If you're not using the UMP SDK, the rest of this page shows you how to implement the OS-level ATT authorization request manually.

To display the App Tracking Transparency authorization request for accessing the IDFA, update your Info.plist to add the NSUserTrackingUsageDescription key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized ads to you.</string>
```
Some examples include:
- Your data will be used to provide you a better and personalized ad experience.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use, the device you are on, and the country you are in.  

To present the authorization request, call `requestTrackingAuthorizationWithCompletionHandler:`. We recommend waiting for the completion callback prior to [initialzie ads](#step-10-initialize-the-sdk), so that if the user grants the App Tracking Transparency permission, the CAS mediation can use the IDFA in ad requests.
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

For more information, see [Apple's developer documentation](https://developer.apple.com/documentation/bundleresources/information_property_list/nsusertrackingusagedescription) or [Google Ads documentation](https://developers.google.com/admob/ios/ios14#request).

> Regarding guideline 2.1.0, If your app does not include AppTrackingTransparency functionality, please indicate this information in the Review Notes section for each version of your app in App Store Connect when submitting for review.  

> ⭐ **Important:** CAS does not provide legal advice. Therefore, the information on this page is not a substitute for seeking your own legal counsel to determine the legal requirements of your business and processes, and how to address them.  

***
> **What’s Next?**  
> 
> - Integrate mediation frameworks:
>   - [Optimal Ads solution](Optimal-Ads-solution)
>   - [Cross promotion](Cross-promotion)
>   - [Advanced integration](Advanced-integration)