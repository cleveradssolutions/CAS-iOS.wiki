1. [App Transport Security](#app-transport-security)
2. [URL Schemes](#url-schemes)
3. [Optional permissions](#optional-permissions)
4. [Wireless accessory](#wireless-accessory)
5. [Add own settings file](#add-own-settings-file)
6. [Swift Build Settings](#swift-build-settings)
7. [App-Bound Domains](#app-bound-domains)
***

## App Transport Security
With the release of iOS 9 Apple introduced ATS, which requires apps to make secure network connections via SSL and enforces HTTPS connections through its requirements on the SSL version, encryption cipher, and key length. At this time, CAS highly recommends **disabling ATS** in your application. Please note that, while CAS fully supports HTTPS, some of our advertisers and 3rd party ad tracking providers do not. Therefore enabling ATS may result in a reduction in fill rate.  

#### Option 1: Disable ATS
In order to prevent your ads (and your revenue) from being impacted by ATS, please disable it by adding the following to your info.plist:
```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```
#### Option 2: Keep ATS Enabled & Add ATS Keys
If you still wish to keep ATS enabled with the integration, please add the following keys to your info.plist file:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    <key>NSAllowsLocalNetworking</key>
    <true/>
    <key>NSAllowsArbitraryLoadsForMedia</key>
    <true/>
    <key>NSAllowsArbitraryLoadsInWebContent</key>
    <true/>
</dict>
```
The `NSAllowsArbitraryLoads` exception is required to make sure your ads are not impacted by ATS on iOS 9 devices, while `NSAllowsArbitraryLoadsForMedia` and `NSAllowsArbitraryLoadsInWebContent` are required to make sure your ads are not impacted by ATS on iOS 10 and later devices.

## URL Schemes
With the release of iOS 9, Apple also restricted usage of the canOpenURL: API, which CAS mediation networks uses to make decisions about whether or not we can land users in certain apps from our Dynamic End Cards (DECs).  
 
For example, one of our ad units could be for a new movie, and the associated DEC may present functionality to the user that allows them to send a tweet about it using the Twitter app.  
Note that if the schemes are not added, users will be taken to the app’s website instead, which may result in an undesirable user experience - having to login to the site, for example.  
In order to enable deep-linking for the apps the CAS uses, please add the following entry to your app's plist:
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fb</string>
    <string>instagram</string>
    <string>tumblr</string>
    <string>twitter</string>
</array>
```

## Optional permissions
In iOS 10, Apple has extended the scope of its privacy controls by restricting access to features like the camera, photo library, etc. In order to unlock rich, immersive experiences in the SDK that take advantage of these services, please add the following entry to your apps plist:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Some ad content may require access to the photo library.</string>
<key>NSCameraUsageDescription</key>
<string>Some ad content may access camera to take picture.</string>
<key>NSMotionUsageDescription</key>
<string>Some ad content may require access to accelerometer for interactive ad experience.</string>
```

## Wireless accessory
Apple has introduced privacy settings to access WiFi details from iOS 12 onwards. To boost monetization and relevant user experience, we encourage sharing WiFi details for targeted advertising.
1. Log into you Apple developer account at https://developer.apple.com, and enable Wireless Accessory Configuration for the App ID
2. Go to `Project Settings > Select Your App Target > Signing & Capabilities` tab. 
3. Add capabilities bt clicking the "+" button and select Wireless Accessory Configuration.

## Add own settings file
1. Follow the [link](http://psvpromo.psvgamestudio.com/cas-settings.php) to download a **cas_settings[own_id].json** file.
 - Drop the file to your project.
 - Link the file to **main resources bundle** `Project Settings > Build Phases > Copy Bundle Resources`.

> ⚠️ `[own_id]` is not an identifier of the manager. You enter a manager ID to download settings file.

2. Add your AdMob App ID to your app's **Info.plist** file by adding a `GADApplicationIdentifier` key:
```xml
<!-- Sample AdMob App ID: ca-app-pub-3940256099942544~1458002511 -->
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy</string>
```
  
**Note:** If you haven't created an CAS account and registered an app yet, now's a great time to do so. In a real app, it is important that you use your actual AdMob app ID, not the one listed above. If you're just looking to experiment with the SDK in a Hello World app, though, you can use the sample App ID shown above.  

## Swift Build Settings
To support Swift for iOS versions under 12.2, in the main target of your Xcode project select `File > Build Settings` and set `Always Embed Swift Standard Libraries` to `Yes`.

## App-Bound Domains
In June 2020, Apple introduced [App-Bound Domains](https://webkit.org/blog/10882/app-bound-domains/) as an opt-in feature for developers to limit the domains for all `WKWebView` in an app to 10 or fewer, through the `WKAppBoundDomains` **Info.plist** key.  

⚠️ Currently, the CAS SDK doesn't support this feature.  

If you add the `WKAppBoundDomains` key to your **Info.plist** file, the CAS SDK may fail to load ads.  

***
> **What’s Next?**  
> 
> - Prepare for iOS 14+
>   - [Enable SKAdNetwork](Enable-SKAdNetwork)
> - Integrate mediation frameworks:
>   - [Optimal Ads solution](Optimal-Ads-solution)
>   - [Cross promotion](Cross-promotion)
>   - [Advanced integration](Advanced-integration)