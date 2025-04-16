### Initialize the SDK

The first step to use the Kindly SDK is to initialize it with your bot key:

```kotlin
KindlySDK.start(
    application = application, 
    botKey = "YOUR_BOT_KEY", 
    languageCode = "en"
)
```

You can also provide an authentication callback if your bot requires authentication:

```kotlin
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    languageCode = "en",
    authTokenCallback = { chatId, promise ->
        // Generate JWT token
        // On success, call
        promise.fulfill("JWT_TOKEN")
        // On error
        promise.reject(error)
    }
)
```

For more details on authentication, see [Using Authentication](https://github.com/kindly-ai/kindly-chat-sdk-android/wiki/Using-Authentication). 