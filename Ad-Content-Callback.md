To register for ad events, set the `delegate` property on `CASBannerView` to an object for banner or set argument on show ad, that implements the `CASCallback` protocol. Generally, the class that implements banner ads also acts as the delegate class, in which case, the `delegate` property can be set to `self`.  

Each of the methods in `CASCallback` is marked as optional, so you only need to implement the methods you want. This example implements each method and logs a message to the console:
```swift
/// Executed when the ad is displayed.
/// - Parameter ad: Information of displayed ad
optional func willShown(ad adStatus: CASStatusHandler)

/// Executed when the ad is failed to display.
/// The Banner may automatically appear when the Ad is ready again.
/// This will trigger the [willShown] callback again.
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