> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

The simplest way to import the SDK into an iOS project is to use [CocoaPods](https://guides.cocoapods.org/using/getting-started). 
1. Open your project's Podfile. 
2. Add the following lines to the beginning of podfile:
```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/cleveradssolutions/CAS-Specs.git'
```
3. Add this line to your app's target:
```ruby
pod 'CleverAdsSolutions-SDK', '~> 2.4.0'
```
4. From the command line run in directory with Podfile:
```ruby
pod install --repo-update
```
5. Open XCode `.xcworkspace` to use cocoa pods in your project.

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-iOS?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-iOS/subscription)

The solution of mediation networks that are always recommended to be used:  
|      Network     |       Banner       |    Interstitial    |      Rewarded      | [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
| SuperAwesome | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |    [superawesome.com](https://www.superawesome.com)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|     Start.io     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.start.io/policy/privacy-policy/) |   [star.io](https://www.start.io)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| Audience Network | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    FairBid    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.fyber.com/privacy-policy/) |    [fyber.com](https://www.fyber.com/)    |
|    Mintegral    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.mintegral.com/en/privacy/) |    [mintegral.com](https://www.mintegral.com/)    |

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Some partners are not included and you can combine general solution with partners dependencies from [Advanced integration](Advanced-integration).
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)