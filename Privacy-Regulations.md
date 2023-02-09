> :zap: Before you start  
> Make sure you have correctly [update app Info.plist](Update-app-Info.plist).

- [Prohibition on Personal Information from Children](#prohibition-on-personal-information-from-children)
- [Consent Flags in GDPR and Other Regions](#consent-flags-in-dgpr-and-other-regions)
- [California Consumer Privacy Act (CCPA)](#california-consumer-privacy-act)
***

When you use the CAS SDK, CleverAdsSolutions requires you to correctly set flags that indicate whether users located in certain geographic areas, including in the European Union, European Economic Area, United Kingdom, and Switzerland (collectively, the "European Countries"), have provided opt-in consent for the collection and use of personal data for interest-based advertising. CAS also requires you to set flags indicating whether users are in an age-restricted category or if California users have opted out of sale of their information.

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> We recommend to set Privacy Settings before initializing CAS Framework.

## Prohibition on Personal Information from Children
Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Please remember that CAS tools are designed to facilitate compliance and do not relieve any particular publisher of its obligations under the law.  
> 
> Read more about [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy)

### CASAudience.children
If you know that the user falls within an age-restricted category (i.e., under the age of 16), you must set the `children` audience flag:
```swift
CAS.settings.setTagged(audience: .children)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings setTaggedWithAudience: CASAudienceChildren];
```
</details>

It also allows application to comply with the Google Play Families Policy requirements:
 - Ads displayed to those users do not involve interest-based advertising or remarketing;
 - Ads displayed to those users present content that is appropriate for children;
 - Ads displayed to those users follow the Families ad format requirements;
 - Compliance with all applicable legal regulations and industry standards relating to advertising to children.
 
### CASAudience.notChildren
If you know that the user does not fall within an age-restricted category, you must set the `NotChildren` audience flag:
```swift
CAS.settings.setTagged(audience: .notChildren)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings setTaggedWithAudience: CASAudienceNotChildren];
```
</details>

### CASAudience.undefined
The user's age has not been determined.
```swift
CAS.settings.setTagged(audience: .undefined)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings setTaggedWithAudience: CASAudienceUndefined];
```
</details>

If your app's target age groups include both children and older audiences, any ads that may be shown to children must comply with Google Play's Families Ads Program.  
A neutral age screen must be implemented so that any ads not suitable for children are only shown to older audiences.  
A neutral age screen is a mechanism to verify a user's age in a way that doesn't encourage them to falsify their age and gain access to areas of your app that aren't designed for children, for example, an age gate.

## Consent Flags in GDPR and Other Regions
The following instructions apply if you are using your own or a third-party party consent mechanism.  

If the user consents to interest-based advertising, set the user consent `accepted` flag:
```swift
CAS.settings.updateUser(consent: .accepted)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings updateUserWithConsent: CASConsentStatusAccepted];
```
</details>

If the user does NOT consent to interest-based advertising, set the user consent `denied` flag:
```swift
CAS.settings.updateUser(consent: .denied)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings updateUserWithConsent: CASConsentStatusDenied];
```
</details>

Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

## California Consumer Privacy Act
California law may require you to display a “Do Not Sell My Personal Information” link or provide other options to users located in the State of California. If so, you must set a flag that indicates whether a California-based user has opted out of interest-based advertising. 

If a user does NOT opt out of interest-based advertising, set the `optInSale` flag: 
```swift
CAS.settings.updateCCPA(status: .optInSale)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings updateCCPAWithStatus: CASCCPAStatusOptInSale];
```
</details>

If a user does opt out of interest-based advertising, set the `optOutSale` flag:
```swift
CAS.settings.updateCCPA(status: .optOutSale)
```
<details><summary>Objective-C</summary>

```objc
[CAS.settings updateCCPAWithStatus: CASCCPAStatusOptOutSale];
```
</details>

You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

CAS supports your handling of CCPA opt-out values on behalf of supported mediation partners. CAS shares these set consent values via adapters.  
For those networks on whose behalf CAS does not support your handling of CCPA opt-out values, you must work directly with the network to determine any support those networks may provide for purposes of your obligations for CCPA compliance.  

### Meta Audience Network Data Processing Options for Users in California
To learn how to implement Meta Audience Network’s “Limited Data Use” flag, read the [Additional Meta AudienceNetwork steps](Additional-Meta-AudienceNetwork-steps).

***
> 🔗 **Done! What’s Next?**  
>
> - Implement [App Tracking transparency request](App-Tracking-Transparency) to allow use IDFA in mediation and increase your revenue.