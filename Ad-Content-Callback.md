To register for ad events, set argument on present ads, that implements the `CASCallback` protocol. Generally, the class that implements ads also acts as the delegate class, in which case, the `callback` property can be set to `self`.  

Each of the methods in `CASCallback` is marked as optional, so you only need to implement the methods you want. This example implements each method and logs a message to the console:
```swift

func willShown(ad adStatus: CASStatusHandler){
    // Executed when the ad is displayed.
    if adStatus.priceAccuracy == CASPriceAccuracy.undisclosed {
        NSLog("Begin impression %@ ads with undisclosed cost from %@", adStatus.adType.description, adStatus.network)
    } else {
        let accuracy = adStatus.priceAccuracy == CASPriceAccuracy.floor ? "a floor" : "an average"
        NSLog("Begin impression %@ ads with %@ cost of %.4f CPM from %@.",
              adStatus.adType.description, accuracy, adStatus.cpm, adStatus.network)
    }
}

func didShowAdFailed(error: String){
  // Executed when the ad is failed to display.
}
 
func didClickedAd(){
  // Executed when the user clicks on an Ad.
}

func didCompletedAd(){
  // Executed when the Ad is completed.
}

func didClosedAd(){
  // Executed when the ad is closed.
}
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
|creativeIdentifier|String|The creative id tied to the ad, if any. May be null.<br>You can report creative issues to our Ad review team using this id.|Any identifier string|
|impressionDepth|Int|The amount of impressions of all ad formats to the current user for all sessions.|3|
|lifetimeRevenue|Double|The total revenue in USD from impressions of all ad formats to the current user for all sessions.|0.03|

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)