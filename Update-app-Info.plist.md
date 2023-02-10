> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [SKAdNetwork Support](#skadnetwork-support)
- [App Transport Security](#app-transport-security)
- [User Tracking Usage description](#user-tracking-usage-description)
***

Open `Info.plist` file in the XCode Project navigator and follow all the steps below.

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> For more information on editing the property list, see the [Xcode documentation](https://help.apple.com/xcode/mac/current/#/dev3f399a2a6).
>
>If you are using Xcode 14+ and Swift UI in your app, then you can notice that there is no `Info.plist` in project navigator by default.  
>You need to go to *Target → Info tab → Custom iOS Target Properties* and make any changes to it by simply adding an empty line so the Info.plist file shows up in your project navigator.

## SKAdNetwork Support
iOS versions 14+ require that you include the `SKAdNetworkIdentifier` for all of mediated ad networks in the `Info.plist`. For more information, see "SKAdNetwork: Configuring the Participating Apps" in [Apple’s StoreKit Developer documentation](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).

1. An up-to-date list of SKAdNetwork partners can be found in the repository: [SKAdNetworkItems.xml](https://github.com/cleveradssolutions/CAS-iOS/blob/master/SKAdNetworkItems.xml)
2. Copy the `<key>SKAdNetworkItems</key><array>...</array>` tags from the `SKAdNetworkItems.xml`.
3. Open `Info.plist` file as Source Code.
4. Paste the content at the end of the file before `</dict></plist>`

🌟 **Last updated:** [![SKAdNetworksID](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/cleveradssolutions/CAS-iOS/master/SKAdNetowrksShield.json)](https://github.com/cleveradssolutions/CAS-iOS/blob/master/SKAdNetworkItems.xml)  
Additional `SKAdNetworkIdentifier` values may be added in the future. We recommend checking back on this page for updates.

## App Transport Security
[App Transport Security (ATS)](https://developer.apple.com/documentation/bundleresources/information_property_list/nsapptransportsecurity) is a privacy feature introduced in iOS 9. It's enabled by default for new apps and enforces secure connections.   
To ensure your ads are not impacted by ATS, add the `NSAllowsArbitraryLoads` exception to disable ATS restrictions:

| Key | Type | Value |
|---|:---:|---|
| Information Property List | Dictionary | |
| ▼ App Transport Security Settings | Dictionary | |
| - Allow Arbitrary Loads | Boolean | YES |

Or, open plist as source code:
```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Make sure that your info.plist does not contain any other exceptions besides `NSAllowsArbitraryLoads`, as this might create a conflict.

## User Tracking Usage description
Before display the [App Tracking Transparency authorization request](https://developer.apple.com/app-store/user-privacy-and-data-use/) for accessing the IDFA, update your `Info.plist` to add the `NSUserTrackingUsageDescription` key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized ads to you.</string>
```
Some examples include:
- Your data will be used to provide you a better and personalized ad experience.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use.
- We try to show ads for apps and products that will be most interesting to you based on the apps you use, the device you are on, and the country you are in.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Don't forget to implement [App Tracking transparency request](App-Tracking-Transparency) to allow use IDFA in mediation and increase your revenue.

***
> 🔗 **Done! What’s Next?**  
>
> - [Link the project](Link-the-project) with CAS service