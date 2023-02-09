The latest free ad page for your own promotion.  
This ad page will be displayed when there is no paid ad to show or internet availability.  
**Attention!** Impressions and clicks of this ad page will not be billed.  
By default, this page will not be displayed while the ad content is NIL.  
The Last Page Ad Content will be shown as a Banner and Interstitial ads.

```swift
manager.lastPageAdContent = CASLastPageAdContent(
    headline: headline,  // The message that you want users to see.
    adText: adText,      // A description for the app being promoted.
    destinationURL: URL, // The URL that CAS will direct users to when they click the ad.
    imageURL: imageURL,  // The direct URL of the image to be used as the ad file.
    iconURL: iconURL     // The direct URL of the icon or logo (Small square picture).
)
```
<details><summary>Objective-C</summary>

```objc
self.manager.lastPageAdContent =
  [[CASLastPageAdContent alloc]
   initWithHeadline:title // The message that you want users to see.
             adText:txt   // A description for the app being promoted.
     destinationURL:url   // The URL that CAS will direct users to when they click the ad.
           imageURL:img   // The direct URL of the image to be used as the ad file.
            iconURL:icon  // The direct URL of the icon or logo (Small square picture).
  ];
```
</details>

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> `CASLastPageAdContent.destinationURL` is not visible in the ad and should always have a non-empty URL.

Interstitial ad example:  

<img src="https://user-images.githubusercontent.com/22005013/119349526-ebb47f80-bca6-11eb-9253-8e733d01206a.jpg" alt="drawing" width="400"/>

Banner ad example:  

<img src="https://user-images.githubusercontent.com/22005013/119348732-eefb3b80-bca5-11eb-8ba9-59fdb8523158.jpg" alt="drawing" width="350"/>