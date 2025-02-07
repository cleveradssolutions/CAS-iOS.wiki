Native ads are advertising assets seamlessly integrated into the user interface using components that are native to the platform. They are displayed through the same views you use to construct your app's layouts, allowing for a cohesive user experience. Additionally, these ads can be customized to align with your app's visual design, ensuring they feel like a natural part of the content rather than intrusive advertisements.

- [Load an Ad](#load-an-ad)
  - [Load multiple ads (optional)](#load-multiple-ads-optional)
  - [Validate Ad Content (optional)](#validate-ad-content-optional)
  - [Release resources](#release-resources)
- [Handle an ad events](#handle-an-ad-events)
- [Display an Ad](#display-an-ad)
  - [Display native Ad Templates](#display-native-ad-templates)
  - [Manual display native Ad](#manual-display-native-ad)
- [Native Ad assets](#native-ad-assets) 
  - [Media Content](#media-content) 
  - [Ad attribution](#ad-attribution) 
  - [AdChoices overlay](#adchoices-overlay) 
  - [Star Rating view](#star-rating-view) 
- [Advertising requirements](#advertising-requirements)

# Load an Ad
Native ads are loaded with the `CASNativeLoader` class. A `CASNativeLoaderDelegate` for handling events related to native ad content.  
In most cases, a `casID` is the same as your application package name.

```swift
import CleverAdsSolutions

class AppController: UIViewController, CASNativeLoaderDelegate { 

    let adLoader = CASNativeLoader(casID: casID)

    override func viewDidLoad() {
        super.viewDidLoad()
        loadNativeAds()
    }

    func loadNativeAds(){
        let loaderDelegate: CASNativeLoaderDelegate = self
        adLoader.delegate = loaderDelegate
        adLoader.adChoicesPlacement = AdChoicesPlacement.topRight // by default
        adLoader.isStartVideoMuted = true // by default
        adLoader.loadAd()
    }
    
    // MARK: - CASNativeLoaderDelegate
    
    func nativeAdDidLoadContent(_ ad: NativeAdContent) {
        handlerNativeAdEvents(ad)
        registerNativeAdContent(ad)  
    }

    func nativeAdDidFailToLoad(error: AdError) {
        // (Optional) Handle Ad load errors  
    }
}
```

After a call to `load()`, a single callback is made to the previously defined `CASNativeLoaderDelegate` to deliver the native ad object or report an error.

### Load multiple ads (optional)
The `load(maxNumberOfAds:)` method takes an additional parameter: the number of ads the SDK should attempt to load for the request. It's not guaranteed that the SDK will return the exact number of ads requested.
```kotlin
adLoader.load(maxNumberOfAds: 3)
```

The `nativeAdDidLoadContent(_:)` will be called multiple times, once for each ad that is successfully loaded, up to the specified maximum number of ads.  
If the load operation fails, the `nativeAdDidFailToLoad(error:)` will be called once with the error details.

Apps requesting multiple ads should call `CASNativeLoader.isLoading` in their callback implementations to determine whether the loading process has finished.
```swift
func nativeAdDidLoadContent(_ ad: NativeAdContent) {  
    handlerNativeAdEvents(ad)
    registerNativeAdContent(ad)
    
    if (adLoader.isAdLoading) {
        // The AdLoader is still loading ads.
        // Expect more nativeAdDidLoadContent(_:) 
        // or nativeAdDidFailToLoad(error:) callbacks.
    } else {
        // The AdLoader has finished loading ads.
    }   
} 
```


# Handle an ad events
To be notified of events related to the native ad interactions, set the delegate property of the native ad and then implement `CASNativeAdDelegate` to receive the following delegate calls:

```swift
class AppController: UIViewController, CASNativeContentDelegate, CASNativeLoaderDelegate { 

    func handleNativeAdEvents(_ nativeAd: NativeAdContent) {
        let adInfo: AdContentInfo = netiveAd.adInfo
        
        let nativeAdDelegate: CASNativeContentDelegate = self
        nativeAd.delegate = nativeAdDelegate
        // nativeAd.impressionDelegate = self
    }

    // MARK: CASNativeContentDelegate
    
    func nativeAd(_ ad: NativeAdContent, didFailToPresentWithError error: AdError) {
        // (Optional) Handle Ad render errors. 
        // Called from CASNativeView.setNativeAd(nativeAd)  
    }

    func nativeAdDidClickContent(_ ad: NativeAdContent) {
        // (Optional) Called when the native ad is clicked by the user.  
    }
}
```


Don't implement any custom click handlers on any views over or within the native ad view. To observe click events yourself, use the ad delegate `nativeAdDidClickContent(_:)`. Clicks on the ad view assets are handled by the SDK as long as you correctly populate and register the asset views, as discussed in the previous section.

# Display an Ad
Once you have loaded an ad, all that remains is to display it to your users. 

For the Native Ad format, there is the corresponding `CASNativeView` class. This class is a `ViewGroup` that publishers should use as the root for the `NativeAdContent`. A single `CASNativeView` corresponds to a single native ad. Each view used to display that ad's assets (the `UIImageView` that displays the screenshot asset, for instance) should be a child of the `CASNativeView` object.

## Display native ad Templates
The easiest way to integrate native ads into your app is via the templates API. You just need to create the empty `CASNativeView` and specify the size to `setAdTemplateSize`.
```kotlin
@IBOutlet weak var adView: CASNativeView!
    
override func viewDidLoad() {
    super.viewDidLoad()
    loadNativeAds()
    
    val size = AdSize.mediumRectangle
    adView.setAdTemplateSize(size)

    customizeAdViewAppearance(adView)
}
```
> [!NOTE]  
> Creating the layout may cause UI rendering to freeze briefly, so it is recommended to set the template size only once when initializing the view.

When you set the ad template size using `setAdTemplateSize(_:)`, the `CASNativeView` automatically registers all native asset views with the corresponding template assets for the selected size. 

**Optional:** Customize the appearance of asset views after calling `setAdTemplateSize` by modifying properties from the `CASNativeView`.
```kotlin
fun customizeAdViewAppearance(_ adView: CASNativeView) {
    // Default values are shown below:
    adView.backgroundColor = UIColor.white
    adView.callToActionView?.configuration?.baseBackgroundColor = UIColor.tintColor
    adView.headlineView?.textColor = UIColor.darkText
}
```

## Manual display native ad

#### 1. Layout the UIViews
The first step is to lay out the `UIViews` that will display native ad assets. You can do this in the Interface Builder as you would when creating any other xib file. 

The Custom Class value it's set to `CASNativeView`. This is the ad view class that is used to display a `NativeAdContent`.

<img width="257" alt="Image" src="https://github.com/user-attachments/assets/f07d96db-473a-4994-a9bf-e4a764e585d0" />

You'll also need to set the custom class for the `CASMediaView`, which is used to display the video or image for the ad.

<img width="262" alt="Image" src="https://github.com/user-attachments/assets/8530a12a-6b85-42bf-8a8d-9197202b8599" />

#### 2. Link outlets to views
Once the views are in place and you've assigned the correct ad view class to the layout, link the ad view's asset outlets to the `UIViews` you've created. Here's how you might link the ad view's asset outlets to the `UIViews` created for an ad:

<img width="255" alt="Image" src="https://github.com/user-attachments/assets/8e5ca7d1-8983-4372-8186-7d94b7e3c0f4" />

In the outlet panel, the outlets in `CASNativeAdView` have been linked to the `UIViews` laid out in the Interface Builder. This lets the SDK know which `UIView` displays which asset. It's also important to remember that these outlets represent the views that are clickable in the ad.

Values for registered views will be set automatically when calling `setNativeAd()`.  
Note that views for which the loaded ad does not provide content will be hidden with `view.isHidden = true`.

#### 3. Register the native ad content
This final step registers the native ad object with the view that's responsible for displaying it. Note that you can also reuse an existing `CASNativeView` if one is already present in your fragment or activity, or you can create an instance dynamically without using a layout file. Simply call `setNativeAd` for each new `NativeAdContent`.

```swift
func registerNativeAdContent(_ nativeAd: NativeAdContent) {
    netiveAd.rootViewController = self // not required
    
    adView.setNativeAd(nativeAd)
}
```

#### Validate Ad Content (Optional)
Native ads can be preloaded and cached to reduce latency when displaying ads to users. However, these ads have a limited lifespan and may expire after a certain period. To ensure a seamless user experience, you should validate the ad content before displaying it.

Use the `NativeAdContent.isExpired` property to check if the ad has expired. If you attempt to display an expired ad, it will trigger an `nativeAd(_:didFailToPresentWithError)` callback.

```swift
func registerNativeAdContent(_ nativeAd: NativeAdContent) {
    if nativeAd.isExpired {
        loadNativeAds()
        return
    }
    
    netiveAd.rootViewController = self // not required
    adView.setNativeAd(nativeAd)
}
```

If you display the ad immediately in `nativeAdDidLoadContent(_:)`, there's no need to check its validity, as it is guaranteed to be fresh at that moment. 

# Native Ad assets

| Name             | Type           | Required    | Included                   | Description                                                                                                                                 |
| ---------------- | -------------- | ----------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| adChoicesView    | CASChoicesView | Yes         | Always                     | Read below about AdChoices overlay.                                                                                                         |
| mediaView        | CASMediaView   | Yes         | Always                     | Read below about Media Content.                                                                                                             |
| headlineView     | UILabel        | Yes         | Always                     | The headline text of the native ad.                                                                                                         |
| adLabelView      | UILabel        | If provided | Not always                 | Read below about Ad attribution.                                                                                                            |
| callToActionView | UIButton       | If provided | Not always                 | Button that encourages users to take action (for example, "Visit site" or "Install"). This text may truncate after 15 characters.           |
| iconView         | UILabel        | If provided | Always for app install ads | The small app icon or advertiser logo with square aspect ratio (1:1).                                                                       |
| bodyView         | UILabel        | No          | Always                     | The body text of the native ad. This text may truncate after 90 characters.                                                                 |
| advertiserView   | UILabel        | No          | Always for content ads     | Text that identifies the advertiser (for example, advertiser name, brand name, or visible URL). This text may truncate after 25 characters. |
| storeView        | UILabel        | No          | Not always                 | The name of the store where the product or service is available.                                                                            |
| priceView        | UILabel        | No          | Not always                 | The price of the product or service advertised.                                                                                             |
| reviewCountView  | UILabel        | No          | Not always                 | The number of reviews the app has received.                                                                                                 |
| starRatingView   | UIView         | No          | Not always                 | The rating from 0-5 that represents the average rating of the app in a store.                                                               |

### Media Content
You're required to use the `CASMediaView` asset instead of the `UIImageView` asset if you want to include a main image asset in the layout for your native ad.  
The `CASMediaView` is a special `UIView` designed to display the main media asset, either video or image. Can be defined in an XML layout or constructed dynamically. It should be placed within the view hierarchy of a `CASNativeView`, just like any other asset view.  The media view will be populated automatically when calling setNativeAd().
- Check if the video asset is available using `nativeAd.hasVideoContent`.
- Obtain the recommended aspect ratio of the media content using `nativeAd.mediaContentAspectRatio`.

### Ad attribution
You must clearly display the text "Ad", "Advertisement", or "Sponsored" (localized appropriately). The badge is required to be a minimum of 15px height and width. Ad attribution must be displayed at the top of the ad.

### AdChoices overlay
Ad AdChoices overlay logo must be displayed at the top of the ad 
Each ad view must display an AdChoices overlay logo. Also, it's important that the AdChoices overlay be easily seen, so choose background colors and images appropriately.

#### Use AdChoices placements
An AdChoices overlay can be added by the SDK if `CASNativeView.adChoicesView` not registered. Leave space in your preferred corner of your native ad view for the automatically inserted AdChoices logo.  
Use `AdChoicesPlacement` constants to set preferred corner. 
```swift
adLoader.adChoicesPlacement = AdChoicesPlacement.topRight
```
By default the AdChoices icon position is set to the top right.

#### Use custom AdChoices view
The AdChoices custom view feature lets you position the AdChoices icon in a custom location. This is different from AdChoices position controls, which only allows specification of one of the four corners.  
The following example demonstrates how to set a custom AdChoices view, with the AdChoices icon rendered inside the `CASChoicesView`.

```swift
@IBOutlet weak var adChoicesView: CASChoicesView!

adView.adChoicesView = adChoicesView
```

> [!NOTE]  
> Google Ads does not support `adView.adChoicesView`. Instead, specify the desired `AdChoicesPlacement` for the logo. Other ad sources will display their logo in your custom view.

### Star Rating view
The rating from 0.0-5.0 that represents the average rating of the app in a store.
#### Use template view with auto populate rating value
Add `CASStarRatingView` to view hierarchy and CAS SDK populate rating value for you.
```swift
@IBOutlet weak var starRatingView: CASStarRatingView!

adView.starRatingView = starRatingView
```

#### Use custom view with auto populate rating value 
Implement `NativeAdStarRating` interface in your custom view.
```swift
class CustomRatingView : UIView, NativeAdStarRating {
    var rating: NSNumber?
}

@IBOutlet weak var starRatingView: CustomRatingView!

adView.starRatingView = starRatingView
```

#### Use custom view with manual populate rating value
You need populate `nativeAd.starRating` value to custom view, for example `RatingBar` view:
```swift

if let rating = nativeAd.starRating {
    customRatingView.rating = rating
}

adView.starRatingView = customRatingView
```

## Advertising requirements
- Native ads smaller than 32x32 points won't serve. Ads this small can be difficult to see or interact with and may adversely affect the display quality of advertiser assets.
- For native video ads, the main asset `mediaView` must be at least 120x120 points. Video ads won't serve to implementations with main asset `CASMediaViews`smaller than 120 points in any dimension.
- The Ad View must be visible and non-transparent.
- At a single point in time, a loaded ad can only be served in one View. Simultaneous display of a single ad in multiple Views may result in the loss of impression.
- The app must be active (not running in the background).
- Don't edit the text content of assets.
- Don't edit the content of images.