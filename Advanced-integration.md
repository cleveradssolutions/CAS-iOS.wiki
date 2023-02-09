Advanced integration makes it possible to choose any variations of mediation networks. Feel free not to use ready-made (`Optional` or `Families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `Podfile`: 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When you are not using a ready-made solution, you must add a `CleverAdsSolutions-Base` dependency.   
> Adapter versions must always match, so a single variable is used to determine the version. 

All adapters for supported networks are found in the `CleverAdsSolutions-SDK` pod group, and do not require additional SDK dependencies to be added.
```ruby
  pod 'CleverAdsSolutions-Base', $casVersion
  pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion
  pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion
  pod 'CleverAdsSolutions-SDK/AppLovin', $casVersion
  pod 'CleverAdsSolutions-SDK/InMobi', $casVersion
  pod 'CleverAdsSolutions-SDK/AdColony', $casVersion
  pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion
  pod 'CleverAdsSolutions-SDK/Vungle', $casVersion
  pod 'CleverAdsSolutions-SDK/Pangle', $casVersion
  pod 'CleverAdsSolutions-SDK/Tapjoy', $casVersion
  pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion
  pod 'CleverAdsSolutions-SDK/IronSource', $casVersion
  pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion
  pod 'CleverAdsSolutions-SDK/AudienceNetwork', $casVersion
  pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion
  pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion
  pod 'CleverAdsSolutions-SDK/DigitalTurbine', $casVersion
```
After any change to `Podfile`, you need to run a terminal command to apply the changes:
```
pod update
```

## Ad networks available only for children's audience
The following networks are also certified Google Designed for Families, and cannot monetize applications that are not included children audience.
```ruby
  pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion
```

[//]: # (## Ad Networks in Closed beta)
[//]: # (Access to the monetization of the following ad networks is closed. )
[//]: # (These ad networks are being tested and may be available to everyone soon.  )
[//]: # (If you would like to work with one of these ad networks, please contact your account manager.)
***
> 🔗 **Done! What’s Next?**  
>
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.