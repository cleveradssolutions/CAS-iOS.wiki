> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
***

Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.

Start your cross promotion campaign with CAS [here](https://cleveradssolutions.com).  

Open your project's `Podfile` and add this line to your app's target:
```ruby
pod 'CleverAdsSolutions-SDK/CrossPromo', $casVersion
```
Then from the command line run:
```ruby
pod install --repo-update
```

## Analytics collection
Sets CAS analytics collection is enabled for this app on this device.    
By default it is disabled. This setting is persisted across app sessions. 
```swift
CAS.settings.setAnalyticsCollection(enabled: true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setAnalyticsCollectionWithEnabled:YES];
```
</details>

***
> 🔗 **Done! What’s Next?**  
>
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.