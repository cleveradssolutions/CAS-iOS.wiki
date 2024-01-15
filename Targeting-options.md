> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS).
***

## Targeting options

You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according
to the segment the user belongs to.

## User Age

Set user age. Limitation: 1-99 and 0 is 'unknown'.

```swift
CAS.targetingOptions.setAge(12)
```

## User Gender

Set user gender.

```swift
CAS.targetingOptions.setGender(CASTargetingOptions.Gender.male)
```

## User Location

Set the user's current location. Location data is not used to CAS; however, it may be used by third
party ad networks.

```swift
CAS.targetingOptions.setLocation(latitude: userLatitude, longitude: userLongitude)
```

The SDK can automatically collect location data if the user allowed the app to track the location.
Disabled by default.

```swift
CAS.settings.setTrackLocation(enabled:true)
```

> [!WARNING]  
> Do not use Location just for advertising. Your app should have a valid use case for it as well.

## App Keywords

Set a list of keywords, interests, or intents related to your application. Words or phrases describe
the current activity of the user for targeting purposes.

```swift
CAS.targetingOptions.setKeywords(keywords)
```

## App Content URL

Set the content URL for a website whose content matches the app's primary content. This website
content is used for targeting and brand safety purposes. Limitation: max URL length 512.

```swift
CAS.targetingOptions.setContentUrl(contentUrl)
```