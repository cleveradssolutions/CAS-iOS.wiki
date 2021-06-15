You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.
```swift
// Set user age. Limitation: 1-99 and 0 is 'unknown'
CAS.targetingOptions.setAge(12)
// Set user gender
CAS.targetingOptions.setGender(CASTargetingOptions.Gender.male)
// The user's current location.
// Location data is not used to CAS; however, it may be used by 3rd party ad networks.
// Do not use Location just for advertising.
// Your app should have a valid use case for it as well.
CAS.targetingOptions.setLocation(latitude: userLatitude, longitude: userLongitude)
```

## Track Location
The SDK automatically collects location data if the user allowed the app to track the location.  
Enables or disables collecting location data.  
Disabled by default.
```swift
CAS.settings.setTrackLocation(enabled:true)
```
<details><summary>Objective-C</summary>

```objc
[[CAS settings] setTrackLocationWithEnabled:YES];
```
</details>