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

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)