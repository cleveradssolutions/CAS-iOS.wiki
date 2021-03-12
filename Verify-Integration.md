The CAS SDK provides an easy way to verify that you’ve successfully integrated any additional adapters; it also makes sure all required dependencies and frameworks were added for the various mediated ad networks.  
After you have finished your integration, call the following static method and confirm that all networks you have implemented are marked as VERIFIED:
```swift
CAS.validateIntegration()
```

Find log information by tag: **CASIntegrationHelper**  

Once you’ve successfully verified your integration, please remember to **remove the integration helper from your code**.  

The Integration Helper tool reviews everything, including ad networks you may have intentionally chosen NOT to include in your application. These will appear as MISSING and there is no reason for concern. In the case the ad network’s integration has not been completed successfully, it will be marked as NOT VERIFIED.