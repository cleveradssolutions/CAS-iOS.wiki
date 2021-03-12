> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Interface Builder](#interface-builder)
- [Create programmatically](#create-programmatically)
- [Ad Size](#ad-size)
  - [Adaptive Banners](#adaptive-banners)
  - [Smart Banners](#smart-banners)
- [Load Banner Ad](#load-banner-ad)
- [Check Ad Availability](#check-ad-availability)
- [Banner refresh rate](#banner-refresh-rate)
***

Banner ads occupy a spot within an app's layout, either at the top or bottom of the device screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start. 

This guide shows you how to integrate banner ads from CAS into an iOS app.
Banner ads are displayed in `CASBannerView` objects, so the first step toward integrating banner ads is to include a `CASBannerView` in your view hierarchy. This is typically done either with the Interface Builder or programmatically.

## Interface Builder
A `CASBannerView` can be added to a storyboard or xib file like any typical view. When using this method, be sure to add width and height constraints to match the ad size you'd like to display. For example, when displaying a banner (320x50), use a width constraint of 320 points, and a height constraint of 50 points.

## Create programmatically
A `CASBannerView` can be instantiated directly. Here's an example of how to create a `CASBannerView`, aligned to the bottom center of the safe area of the screen, with a banner size of 320x50:
<details><summary>Swift</summary>

```swift
class ViewController: UIViewController, CASCallback {
/* Class body ... */
    override func viewDidLoad() {
        super.viewDidLoad()
        // In this case, we instantiate the banner with desired ad size.
        manager.setBanner(size: CASSize.banner)
        bannerView = CASBannerView(manager: manager)      
        bannerView.setTranslatesAutoresizingMaskIntoConstraints = false
        
        // Optional set delegate of Banner Ad state changes
        bannerView.delegate = self           // Weak reference
        
        // This view controller is used to present an overlay when the ad is clicked. 
        // It should normally be set to the view controller that contains the GADBannerView.
        bannerView.rootViewController = self // Weak reference
        
        // Add BannerView To View
        view.addSubview(bannerView)
        view.addConstraints(
        [NSLayoutConstraint(item: bannerView,
                            attribute: .bottom,
                            relatedBy: .equal,
                            toItem: bottomLayoutGuide,
                            attribute: .top,
                            multiplier: 1,
                            constant: 0),
         NSLayoutConstraint(item: bannerView,
                            attribute: .centerX,
                            relatedBy: .equal,
                            toItem: view,
                            attribute: .centerX,
                            multiplier: 1,
                            constant: 0)
        ])
        
        
    }
}
```
</details>
<details><summary>Objective-C</summary>
 
```objc
@implementation ViewController
/* Class body ... */
- (void)viewDidLoad {
    [super viewDidLoad];
        // In this case, we instantiate the banner with desired ad size.
        [manager setBannerSize: CASSize.banner];
        self.bannerView = [[CASBannerView alloc] initWithManager:manager];        
        [self.bannerView setTranslatesAutoresizingMaskIntoConstraints:NO];
        
        // Optional set delegate of Banner Ad state changes
        [self.bannerView setDelegate:self]; // Weak reference
        
        // This view controller is used to present an overlay when the ad is clicked. 
        // It should normally be set to the view controller that contains the GADBannerView.
        [self.bannerView setRootViewController:self]; // Weak reference

        // Add BannerView To View
        [self.view addSubview:self.bannerView];
        [NSLayoutConstraint activateConstraints:@[
           [NSLayoutConstraint constraintWithItem:self.bannerTest
                                        attribute:NSLayoutAttributeBottom
                                        relatedBy:NSLayoutRelationEqual
                                           toItem:self.view
                                        attribute:NSLayoutAttributeBottom
                                       multiplier:1
                                         constant:0],
           [NSLayoutConstraint constraintWithItem:self.bannerTest
                                        attribute:NSLayoutAttributeCenterX
                                        relatedBy:NSLayoutRelationEqual
                                           toItem:self.view
                                        attribute:NSLayoutAttributeCenterX
                                       multiplier:1
                                         constant:0]
      ]];
    }
}
```
</details>

## AdSize
| Size in dp (WxH) |      Description     |    Availability    |  CASSize constant |
|:----------------:|:--------------------:|:------------------:|:----------------:|
|      320x50      |    Standard Banner   | Phones and Tablets |      banner      |
|      728x90      |    IAB Leaderboard   |       Tablets      |    leaderboard   |
|      300x250     | IAB Medium Rectangle | Phones and Tablets | mediumRectangle |

We recommended set banner size once immediately after create `CASMediationManager`.
```swift
manager.setBanner(size: CASSize.banner)
// OR same
bannerView.adSize = CASSize.banner
```
<details><summary>Objective-C</summary>

```objc
[manager setBannerSize:CASSize.banner];
// OR same
bannerView.adSize = CASSize.banner;
```
</details>

### Adaptive Banners
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance. [You can read more in this article.](https://developers.google.com/admob/android/banner/adaptive)

Use the appropriate static methods on the ad size class, such as `CASSize.getAdaptiveBanner` to get an adaptive `CASSize` object.
```swift
// Get adaptive size in container view group:
adaptiveSize = CASSize.getAdaptiveBanner(inContainer: containerView)
// Get adaptive size in full screen width:
adaptiveSize = CASSize.getAdaptiveBanner(inWindow: containerWindow)
// Get adaptive size with width parameter:
adaptiveSize = CASSize.getAdaptiveBanner(forMaxWidth: maxWidth)
```

### Smart Banners
Typically, Smart Banners on phones have a `banner` size. Or on tablets a `leaderboard` size.

Use the static method in the CASSize class to get the smart CASSize object.
```swift
smartSize = CASSize.getSmartBanner()
```

## Load Banner Ad 
By default, the auto-load ads mode is used and a load method does not need to be called.  
If you use `CASLoadingManagerMode.manual` then please call load after create `CASBannerView` and change banner size.  
Also you can use the load for cancel current impression and load next ad.
```swift
bannerView.loadNextAd();
```

You can get a callback for the successful loading of an ad subscribe.
```swift
manager.adLoadDelegate = delegate;
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```swift
let adLoaded = manager.isAdReady(type: CASType.banner)
```
<details><summary>Objective-C</summary>
 
 ```objc
[self.manager isAdReadyWithType:CASTypeBanner];
```
</details>

## Banner refresh rate
An ad unit’s automatic refresh rate determines how often a new ad request is generated for that ad unit.  
We recommend using 30 seconds (Default) refresh rate.  
You may also set a custom refresh rate of 5-360 seconds.  
This setting is available for change through the web application settings.   

You can specify refresh rate **before** initialization to allow overrides settings by the web interface for a given session.
```swift
CAS.settings.setBannerRefreshInterval(interval)
```

<details><summary>Objective-C</summary>
 
 ```objc
[[CAS settings] setBannerRefreshWithInterval:interval];
```
</details>

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)