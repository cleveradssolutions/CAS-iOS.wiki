> :zap: Before you start  
> Make sure you have correctly [Initialize CAS](Initialize-CAS). 
***

This guide explains how to enable test ads in your ads integration. It's important to enable test ads during development so that you can click on them without charging CAS advertisers.

⚠️ **Warning: If you test with live traffic**, some networks might flag this as fraudulent activity. You might also experience issues getting filled due to your waterfall configuration or the network’s targeting parameters. We strongly suggest that you test with live ads when you validate the integration.

## There are two ways to get test ads:
- [Enable test ad mode](#enable-test-ad-mode).
- Disable test ad mode and [enable test devices](#enable-test-devices).

## Enable test ad mode
The quickest way to enable testing is to use test ad mode. The test ad mode are not associated with your CAS account, so there's no risk of your account generating invalid traffic when using these test ad mode.

> ⚠️ Key Point: Make sure you disable test ad mode and replace test manager ID with your own ad manager ID before publishing your app!

The easiest way to load test ads is to use:
```swift
CAS.buildManager().withTestAdMode(true).create(withCasId: casID)
```

## Enable test devices
If you want to do more rigorous testing with production-looking ads, you can now configure your device as a test device and use your own manager id. Test devices can either be added programmatically.

Follow the steps below to add your device as a test device.
1. Run an app configured with the CAS on device.
2. Check the console or logcat output for a message that looks like this:
```
To get test ads on this device, set "12345678901234567890123456789012"
```
3. Copy your alphanumeric test device ID to your clipboard.
4. Modify your code to set the test device ID through add `TestDeviceIDs` before CAS manager initialize.

```swift
CAS.settings.setTestDevice(["12345678901234567890123456789012"])
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setTestDeviceWithIds:@[@"12345678901234567890123456789012"]];
```
</details>
 
 > ❕ Be sure to remove the code that sets these test devices before you release your app.  

5. Re-run your app. 
6. Well done, ads on this device are safe to click. Requests, impressions, and clicks on ads in test mode will not show up in your account's reports.

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to Test the integration:
>   - [Verify Integration](Verify-Integration)
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)