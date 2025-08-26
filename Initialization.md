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

For more details on authentication, see [Using Authentication](https://github.com/kindly-ai/sdk-chat-android/wiki/Using-Authentication).

### Change Language at Runtime

You can change the language after initialization using:

```kotlin
KindlySDK.setLanguage("lt")  // Change to Lithuanian
```

This method will:
- Call the language switch API
- Update the cached settings
- Refresh UI translations
- Notify all UI components of the language change

The language setting will persist across chat sessions until explicitly changed.