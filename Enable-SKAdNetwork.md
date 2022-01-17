> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
***

Apple provides [SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork) as a privacy-safe way for ad networks like AppLovin to track installs. Until iOS 14, ad networks could attribute campaigns based on a user’s IDFA. But starting with iOS 14, ad networks are less able to use IDFAs to attribute which users have installed based on which ads they have interacted with.

## Why Should I Implement SKAdNetwork?
You can no longer rely on IDFA to track ad campaign performance. If you support SKAdNetwork, this increases the number of eligible campaigns that may serve on your app. This increases demand and therefore eCPMs.

## Enable SKAdNetwork to track conversions
To enable this functionality, update the `SKAdNetworkItems` key with an additional dictionary that defines `SKAdNetworkIdentifier` value in your [Info.plist](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps?language=objc).

> For more information, see “SKAdNetwork: Configuring the Participating Apps” in [Apple’s StoreKit Developer documentation](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).

An up-to-date list of SKAdNetwork partners can be found in the repository: [SKAdNetworkItems.xml](https://github.com/cleveradssolutions/CAS-iOS/blob/master/SKAdNetworkItems.xml)

🌟 **Note:** Additional `SKAdNetworkIdentifier` values may be added in the future. We recommend checking back on this page for updates.

***
> **What’s Next?**  
> 
> - Implement [App Tracking Transparency](App-Tracking-Transparency) authorization request.
> - [Preparing Mediated Networks](Preparing-Mediated-Networks)