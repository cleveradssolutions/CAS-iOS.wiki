To register for ad events, set the `delegate` property on `CASBannerView` to an object for banner or set argument on show ad, that implements the `CASCallback` protocol. Generally, the class that implements banner ads also acts as the delegate class, in which case, the `delegate` property can be set to `self`.  

Each of the methods in `CASCallback` is marked as optional, so you only need to implement the methods you want. This example implements each method and logs a message to the console:
```swift
/// Executed when the ad is displayed.
/// - Parameter ad: Information of displayed ad
optional func willShown(ad adStatus: CASStatusHandler){
    if adStatus.priceAccuracy == CASPriceAccuracy.undisclosed {
        NSLog("Begin impression %@ ads with undisclosed cost from %@", adStatus.adType.description, adStatus.network)
    } else {
        let accuracy = adStatus.priceAccuracy == CASPriceAccuracy.floor ? "a floor" : "an average"
        NSLog("Begin impression %@ ads with %@ cost of %.4f CPM from %@.",
              adStatus.adType.description, accuracy, adStatus.cpm, adStatus.network)
    }
}

/// Executed when the ad is failed to display.
/// - Parameter  message: Error message
optional func didShowAdFailed(error: String)

/// Executed when the user clicks on an Ad.
optional func didClickedAd()

/// Executed when the Ad is completed.
/// Banner Ad does not use this callback.
optional func didCompletedAd()

/// Executed when the ad is closed.
/// The Banner Ad cannot be displayed automatically after this callback for the current view.
/// If you decide to show the Banner Ad on this view then you need refresh view visibility.
optional func didClosedAd()
```

⚠️ Warning. When an error occurs during ad impression, executed the `didShowAdFailed(:)` only.  
`didClosedAd()` in this case will not be executed, since the impression is not considered successful.

### Impression Metadata
| Property Name | Type | Description | Examples |
|---|---|---|---|
|adType|CASType|The Placement Type for the impression.|CASType.banner|
|network|String|Demand Source name is the name of the mediation-side entity that purchased the impression.|CASNetwork.vungle|
|cpm|Double|The Cost Per Mille estimated impressions of the ad in USD. The value accuracy is returned in the priceAccuracy property.|1.55|
|priceAccuracy|CASPriceAccuracy|Accuracy of the CPM value. May return one of the following: <br>- Floor as minimum eCPMs;<br>- Bid is the exact and committed value per 1000 impressions;<br>- Undisclosed - When the demand source does not agree to disclose the payout of every impression.|CASPriceAccuracy.floor|
|versionInfo|String|Version of the mediation network SDK rendering the ad.|"1.2.3"|
|identifier|String|Internal demand source name in CAS database.|"Vungle33"|

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)