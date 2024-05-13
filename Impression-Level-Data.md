> :zap: Before you start  
> Make sure you have correctly [Initialize CAS](Initialize-CAS). 

- [Ad Impression](#ad-impression)
  - [Ad revenue](#ad-revenue)
  - [Ad creative](#ad-creative)
  - [User ad summary](#user-ad-summary)
- [Automatic collect ad revenue](#automatic-collect-ad-revenue)
- [Custom collect ad revenue](#custom-collect-ad-revenue)
***

CleverAdsSolutions enables you to access detailed information for each impression through the impressions callback APIs. The information includes, for example, which demand source served the ad, the expected or exact revenue associated with it. In addition, it contains granular details to allow you to analyze and, ultimately, optimize user acquisition strategies. 

## Ad Impression
`CASImpression` (`id<CASStatusHandler>` for Objective-C) is an interface for getting detailed information about the current ad impression, such as revenue and ad creative details.  

Each ad format has a callback to receive an `AdImpression` about the current impression.  
The code below demonstrates how to handle impression events for Interstitial ad and Banner ad:
<details open><summary>Swift</summary>

```swift
class AnyViewController: UIViewController, CASPaidCallback, CASBannerDelegate {
    @IBOutlet var bannerView: CASBannerView
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Set CASBannerDelegate to CASBannerView
        bannerView.adDelegate = self
    }

    func presentInterstitial() {
        // Present Interstitial ads with CASPaidCallback parameter 
        let manager: CASMediationManager = AppDelegate.getMediationManager()
        manager.presentInterstitial(fromRootViewController: self, callback: self)
    }
    
    func presentRewarded() {
        // Present Rewarded ads with CASPaidCallback parameter 
        let manager: CASMediationManager = AppDelegate.getMediationManager()
        manager.presentRewarded(fromRootViewController: self, callback: self)
    }

    // MARK: CASPaidCallback implementation
    
    func didPayRevenue(for ad: CASImpression) {
        // Get ad details using ad parameter
        let impression: CASImpression = ad
    }

    // MARK: CASBannerDelegate implementation
    
    func bannerAdView(_ adView: CASBannerView, willPresent impression: CASImpression) {
        // Get ad details using impression parameter
    }
}
```
</details>

<details><summary>Objective-C</summary>

```objc
@interface AnyViewController : UIViewController<CASPaidCallback, CASBannerDelegate>
@property (strong, nonatomic) IBOutlet CASBannerView *bannerView;
@end

@implementation AnyViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Set CASBannerDelegate to CASBannerView
    [self.bannerView setAdDelegate:self];
}

- (IBAction)presentInterstitial:(id)sender {
    // Present Interstitial ads with CASPaidCallback parameter 
    CASMediationManager* manager = [AppDelegate getMediationManager];
    [manager presentInterstitialFromRootViewController:self callback:self];
}

- (IBAction)presentRewarded:(id)sender {  
    // Present Rewarded ads with CASPaidCallback parameter
    CASMediationManager* manager = [AppDelegate getMediationManager];
    [manager presentRewardedAdFromRootViewController:self callback:self];
}

#pragma mark CASPaidCallback implementation

- (void)didPayRevenueFor:(id<CASStatusHandler>)ad{
    // Get ad details using ad parameter
}

#pragma mark CASBannerDelegate implementation

- (void)bannerAdView:(CASBannerView *)adView willPresent:(id<CASStatusHandler>)impression {
    // Get ad details using impression parameter
}

@end
```
</details>


### Ad revenue
Use the `cpm` property to get a revenue estimate for the current impression.  
The value of the `cpm` property is Cost Per Mille estimated impressions. To earn per impression revenue, follow these steps: 
```swift
let cpm: Double = impression.cpm
```
You can also check the precision estimate for the `cpm` value, as shown in the following example:
```swift
let precision: CASPriceAccuracy = impression.priceAccuracy
if (precision == CASPriceAccuracy.floor) {
    // The value is minimum eCPM, obtained from the ad network waterfall configuration.
} else if (precision == CASPriceAccuracy.bid) {
    // The value is exact and committed per 1000 impressions
} else{
    // The value is not disclosed by the demand source. cpm will return 0. 
}
```

### Ad creative
You can also retrieve information about the current ad (such as its mediated network and creative ID), and you will be able to report creative issues for that ad to our Ad review team.
```swift
let placementType: CASType = impression.adType
let creativeId: String? = impression.creativeIdentifier
let networkName: String = impression.network
let networkSDKVersion: String = impression.versionInfo
let casUnitId: String = impression.identifier
```

> [!WARNING]  
> `impression.creativeIdentifier` may return nil.

A list of all supported networks can be found in `AdNetwork` class. For example:
```swift
if (networkName == CASNetwork.vungle) {
    // Impression from Vungle network.
}
```

### User ad summary 
CAS count the number of ad impressions and the total revenue of all formats at the time of a new impression. 
```swift
let totalImpressions: Int = impression.impressionDepth
let totalRevenue: Double = impression.lifetimeRevenue
```

> [!NOTE]  
> Progress is saved between sessions until the user clears your app's data.

## Automatic collect ad revenue
The CAS SDK have features to automatically collect ad revenue to Google Analytics and Tenjin Analytics. Contact your account manager for details of enabling automatic events.
#### Google Analytics
If you haven't already, make sure to complete the following tasks:
1. Set up your project and app as described in [Get Started with Analytics](https://firebase.google.com/docs/analytics/get-started).
2. Make sure that you've [linked your Firebase project to a Google Analytics account.](https://support.google.com/firebase/answer/9289399#linkga)
3. Ensure that you've included in your app the CAS SDK 3.5.0+.

To measure ad revenue, CAS SDK log [`ad_impression` events](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#public-static-final-string-ad_impression) whenever your user sees an advertisement in your app. These events contain details such as the ad platform, source, currency, and value. Optionally, the alternative event name can be `CAS_Impression`.  

#### Tenjin
If you haven't already, make sure to complete the following tasks:
1. Set up your project and app as described in [Get Started with Analytics](https://docs.tenjin.com/docs/android-sdk#basic-integration).
2. Make sure that you've [initialize tenjin session](https://docs.tenjin.com/docs/android-sdk#app-initialization).
3. Ensure that you've included in your app the CAS SDK 3.7.2+.


## Custom collect ad revenue
The following code shows an implementation example for log `AD_IMPRESSION` event to Google Analytics.
```swift
if impression.priceAccuracy == .undisclosed { return }
        
let revenue: Double = impression.cpm / 1000.0

Analytics.logEvent(
   AnalyticsEventAdImpression,
   parameters: [
       AnalyticsParameterAdPlatform: "CAS",
       AnalyticsParameterAdSource: impression.network,
       AnalyticsParameterAdFormat: impression.adType.description,
       AnalyticsParameterAdUnitName: impression.identifier,
       AnalyticsParameterValue: revenue,
       // All CAS revenue is sent in USD 
       AnalyticsParameterCurrency: "USD",
   ])
```