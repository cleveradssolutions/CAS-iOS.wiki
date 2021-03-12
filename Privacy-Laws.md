> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).
- [GDPR Managing Consent](#GDPR-Managing-Consent)
- [CCPA Compliance](#CCPA-Compliance)
- [COPPA and EEA Compliance](#COPPA-and-EEA-Compliance)
***

This documentation is provided for compliance with various privacy laws. If you are collecting consent from your users, you can make use of APIs discussed below to inform CAS and all downstream consumers of this information.  

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

### GDPR Managing Consent
This documentation is provided for compliance with the European Union's [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679). In order to pass GDPR consent from your users, you should make use of the APIs and methods discussed below to inform CAS and all downstream consumers of this information.  

User consents to behavioral targeting in compliance with GDPR.
```swift
CAS.settings.updateUser(consent: .accepted)
```
User does not consent to behavioral targeting in compliance with GDPR.
```swift
CAS.settings.updateUser(consent: .denied)
```
By default, user consent management is passed on to media networks. For reset state:
```swift
CAS.settings.updateUser(consent: .undefined)
```

<details><summary>Objective-C</summary>
 
User consents to behavioral targeting in compliance with GDPR.
```objc
[CAS.settings updateUserWithConsent: CASConsentStatusAccepted];
```
User does not consent to behavioral targeting in compliance with GDPR.
```objc
[CAS.settings updateUserWithConsent: CASConsentStatusDenied];
```
By default, user consent management is passed on to media networks. For reset state:
```objc
[CAS.settings updateUserWithConsent: CASConsentStatusUndefined];
```
***
</details>
 
### CCPA Compliance
This documentation is provided for compliance with the California Consumer Privacy Act (CCPA). In order to pass CCPA opt-outs from your users, you should make use of the APIs discussed below to inform CAS and all downstream consumers of this information.  

User does not consent to the sale of his or her personal information in compliance with CCPA.
```swift
CAS.settings.updateCCPA(status: .optOutSale)
```
User consents to the sale of his or her personal information in compliance with CCPA.
```swift
CAS.settings.updateCCPA(status: .optInSale)
```
By default, user consent management is passed on to media networks. For reset state:
```swift
CAS.settings.updateCCPA(status: .undefined)
```

<details><summary>Objective-C</summary>
 
User does not consent to the sale of his or her personal information in compliance with CCPA.
```objc
[CAS.settings updateCCPAWithStatus: CASCCPAStatusOptOutSale];
```
User consents to the sale of his or her personal information in compliance with CCPA.
```objc
[CAS.settings updateCCPAWithStatus: CASCCPAStatusOptInSale];
```
By default, user consent management is passed on to media networks. For reset state:
```objc
[CAS.settings updateCCPAWithStatus: CASCCPAStatusUndefined];
```
***
</details>
 
###  COPPA and EEA Compliance
This documentation is provided for additional compliance with the [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy). Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

You can mark your ad requests to receive treatment for users in the European Economic Area (EEA) under the age of consent. This feature is designed to help facilitate compliance with the General Data Protection Regulation (GDPR). Note that you may have other legal obligations under GDPR. Please review the European Union’s guidance and consult with your own legal counsel. Please remember that CAS tools are designed to facilitate compliance and do not relieve any particular publisher of its obligations under the law.
 
Call `CASAudience.children` indicate that user want get content treated as child-directed for purposes of COPPA or receive treatment for users in the European Economic Area (EEA) under the age of consent. 
```swift
CAS.settings.setTagged(audience: .children)
```
Call `CASAudience.notChildren` to indicate that user **don't** want get content treated as child-directed for purposes of COPPA or **not** receive treatment for users in the European Economic Area (EEA) under the age of consent.
```swift
CAS.settings.setTagged(audience: .notChildren)
```
By default, the audience is unknown and the mediation ad network will work as usual. For reset state:
```swift
CAS.settings.setTagged(audience: .undefined)
```

<details><summary>Objective-C</summary>
 
Call `CASAudienceChildren` indicate that user want get content treated as child-directed for purposes of COPPA or receive treatment for users in the European Economic Area (EEA) under the age of consent. 
```objc
[CAS.settings setTaggedWithAudience: CASAudienceChildren];
```
Call `CASAudienceNotChildren` to indicate that user **don't** want get content treated as child-directed for purposes of COPPA or **not** receive treatment for users in the European Economic Area (EEA) under the age of consent.
```objc
[CAS.settings setTaggedWithAudience: CASAudienceNotChildren];
```
By default, the audience is unknown and the mediation ad network will work as usual. For reset state:
```objc
[CAS.settings setTaggedWithAudience: CASAudienceUndefined];
```
***
</details>

> We recommend to set Privacy API before initializing CAS SDK.

***
> **What’s Next?**  
> 
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)