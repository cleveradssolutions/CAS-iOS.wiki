- [Cross promotion](#cross-promotion)
- Third party partners:  
[Google Ads](#google-ads), [Unity Ads](#unity-ads), [IronSource](#ironsource), [AdColony](#adcolony), [Vungle](#vungle), [AppLovin](#applovin), [InMobi](#inmobi), [Yandex Ads](#yandex-ads), [Start Io](#start-io), [MyTarget](#mytarget)  
- Third party mediation SDK in Beta:  
[Tapjoy](#tapjoy)
***

Although the GDPR and CCPA settings are used by all media adapters, you have the option to override these values for a specific network.  
The CAS mediation adapters provides the `AdNetwork` constant keys to customize parameters to be sent to networks SDK.  

The following sample code demonstrates how to pass these parameters to the networks adapter:
```swift
manager = CAS.create(
    managerID: ownIdentifier,
    mediationExtras: extras)
```

## Google Ads
User GDPR consent "1" is accepted and "0" is rejected to Admob.  
User CCPA do not sell data "1" and "0" is use data in ad to Admob.
```java
var extras = [CASNetwork.adMobGDPRConsent: "0",
              CASNetwork.adMobCCPAOptedOut: "1"]
```

## AppLovin
```java
// User GDPR consent "1" is accepted and "0" is rejected to AppLovin
var extras = [CASNetwork.appLovinGDPRConsent: "0",
// User CCPA do not sell data "1" and "0" is use data in ad to AppLovin
              CASNetwork.appLovinCCPAOptedOut: "1",
// Initialize AppLovin with MAX
              CASNetwork.appLovinUseMAX: "1"]
```

## AdColony
```java
// User GDPR consent "1" is accepted and "0" is rejected to AdColony
var extras = [CASNetwork.adColonyGDPRConsent: "0",
// User CCPA do not sell data "1" and "0" is use data in ad to AdColony
              CASNetwork.adColonyCCPAOptedOut: "1"]
```

## Vungle
```java
// User GDPR consent "1" is accepted and "0" is rejected to Vungle
var extras = [CASNetwork.vungleGDPRConsent: "0",
// User CCPA do not sell data "1" and "0" is use data in ad to Vungle
              CASNetwork.vungleCCPAOptedOut: "1",
              // Restrict use of IDFV
              CASNetwork.vunglePublishIDFV: "0"]
```

## IronSource
User GDPR consent "1" is accepted and "0" is rejected to IronSource.  
User CCPA do not sell data "1" and "0" is use data in ad to IronSource. 
```java
var extras = [CASNetwork.ironSourceGDPRConsent: "0",
              CASNetwork.ironSourceCCPAOptedOut: "1"]
```

## Unity Ads
User GDPR consent "1" is accepted and "0" is rejected. 
User CCPA do not sell data "1" and "0" is use data in ad. 
```java
var extras = [CASNetwork.unityAdsGDPRConsent: "0",
              CASNetwork.unityAdsCCPAOptedOut: "1"]
```

## InMobi
User GDPR consent "1" is accepted and "0" is rejected to InMobi
```java
var extras = [CASNetwork.inMobiGDPRConsent: "0",
              CASNetwork.inMobiGDPRIAB: iab_string]
```

## Cross promotion
Enables/disables endless impression Cross promo creative when waterfall have no loaded ad.
```java
var extras = [CASNetwork.crossPromoEndless: "0"]
```

## MyTarget
User GDPR consent "1" is accepted and "0" is rejected to MyTarget
User CCPA do not sell data "1" and "0" is use data in ad to MyTarget
```java
var extras = [CASNetwork.myTargetGDPRConsent: "0",
              CASNetwork.myTargetCCPAOptedOut: "1"]
```

## Start Io
User GDPR consent "1" is accepted and "0" is rejected to Start.Io
```java
var extras = [CASNetwork.startAppGDPRConsent: "0"]
```

## Yandex Ads
User GDPR consent "1" is accepted and "0" is rejected to Yandex Ads
```java
var extras = [CASNetwork.yandexAdsGDPRConsent: "0"]
```

## Tapjoy
User GDPR consent "1" is accepted and "0" is rejected to Tapjoy.
```java
var extras = [CASNetwork.tapjoyGDPRConsent: "0"]
```