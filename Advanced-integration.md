Advanced integration makes it possible to choose any variations of mediation networks. Feel free not to use ready-made (`Optimal` or `Families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `Podfile`: 

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When you are not using a ready-made solution, you must add a `CleverAdsSolutions-Base` dependency.   
> Adapters pod always have a version that matches the CAS Base version for compatibility.

All adapters for supported networks are found in the `CleverAdsSolutions-SDK` pod group, and do not require additional SDK dependencies to be added.
```ruby
  pod 'CleverAdsSolutions-Base', $casVersion
  
  # The following ad pods are available for monetization to everyone
  pod 'CleverAdsSolutions-SDK/GoogleAds', $casVersion
  pod 'CleverAdsSolutions-SDK/UnityAds', $casVersion
  pod 'CleverAdsSolutions-SDK/IronSource', $casVersion
  pod 'CleverAdsSolutions-SDK/LiftoffMonetize', $casVersion
  pod 'CleverAdsSolutions-SDK/InMobi', $casVersion
  pod 'CleverAdsSolutions-SDK/AdColony', $casVersion
  pod 'CleverAdsSolutions-SDK/Kidoz', $casVersion
  pod 'CleverAdsSolutions-SDK/SuperAwesome', $casVersion
  pod 'CleverAdsSolutions-SDK/Mintegral', $casVersion
  pod 'CleverAdsSolutions-SDK/DTExchange', $casVersion
  pod 'CleverAdsSolutions-SDK/Chartboost', $casVersion

  # The following ad pods do NOT provide monetization 
  # for Children audience.
  pod 'CleverAdsSolutions-SDK/AppLovin', $casVersion
  pod 'CleverAdsSolutions-SDK/Pangle', $casVersion
  pod 'CleverAdsSolutions-SDK/AudienceNetwork', $casVersion
  pod 'CleverAdsSolutions-SDK/MyTarget', $casVersion

  # The following ad pods do NOT provide monitization 
  # in COPPA protected regions
  pod 'CleverAdsSolutions-SDK/YandexAds', $casVersion
```
After any change to `Podfile`, you need to run a terminal command to apply the changes:
```
pod update
```

## Closed beta ad SDKs
> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```ruby
  pod 'CleverAdsSolutions-SDK/Bigo', $casVersion
  pod 'CleverAdsSolutions-SDK/HyprMX', $casVersion
  pod 'CleverAdsSolutions-SDK/Smaato', $casVersion
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> - The HyprMX is focused on the USA and Canada regions only and your apps must be approved for monetization.
> - The Smaato is support Banner ads only.

***
> 🔗 **Done! What’s Next?**  
>
> - Follow additional steps to integrate some ad networks if used:
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
> - Get started implementation with [Initialize CAS](Initialize-CAS)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.