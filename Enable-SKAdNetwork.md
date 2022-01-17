> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
***

In iOS 14, Apple introduced global privacy changes that you need to comply with. This section explains how to comply with these changes and thereby avoid a material drop in revenue.

[SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork) is a privacy safe method provided by Apple for ad networks to track installs. Up until iOS 14, most ad network campaign attribution has been based on a user's IDFA, but on iOS 14 and beyond, IDFAs will be less usable as a way to attribute which users have installed based on which ads they have interacted with.  

Going forward, fewer campaigns can rely on the IDFA to track ad campaign performance. Supporting SKAdNetwork will increase the number of eligible campaigns that may serve on your app which will increase demand and therefore eCPMs.  

## Enable SKAdNetwork to track conversions
To enable this functionality, update the `SKAdNetworkItems` key with an additional dictionary that defines `SKAdNetworkIdentifier` value in your [Info.plist](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps?language=objc).

An up-to-date list of SKAdNetwork partners can be found in the repository: [SKAdNetworkItems.xml](https://github.com/cleveradssolutions/CAS-iOS/blob/master/SKAdNetworkItems.xml)

> ⭐ **Note:** Additional `SKAdNetworkIdentifier` values may be added in the future. We recommend checking back on this page for updates.

***
> **What’s Next?**  
> 
> - Implement [App Tracking Transparency](App-Tracking-Transparency) authorization request.
> - Integrate mediation frameworks:
>   - [Optimal Ads solution](Optimal-Ads-solution)
>   - [Cross promotion](Cross-promotion)
>   - [Advanced integration](Advanced-integration)