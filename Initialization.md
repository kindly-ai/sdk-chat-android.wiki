### Initialize the SDK

The first step to use the Kindly SDK is to initialize it with your bot key:

```kotlin
KindlySDK.start(
    application = application, 
    botKey = "YOUR_BOT_KEY", 
    languageCode = "en"
)
```

You can also specify the behavior type to choose between native UI and web-based UI:

```kotlin
// Use native Android UI (default)
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    languageCode = "en",
    behaviorType = BehaviorType.NATIVE
)

// Use web-based UI in a WebView
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    languageCode = "en",
    behaviorType = BehaviorType.WEB
)
```

You can also provide an authentication callback if your bot requires authentication:

```kotlin
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    languageCode = "en",
    behaviorType = BehaviorType.NATIVE,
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

### Behavior Types

The SDK supports two display modes:

#### Native Behavior (Default)
- Uses native Android UI with Jetpack Compose
- Fully integrated with Material Design patterns
- Optimal performance and user experience
- Full feature support including themes and customization

#### Web Behavior
- Displays the chat interface in a WebView
- Uses the same web-based chat interface as your website
- Consistent cross-platform appearance
- Automatic chat opening and closing
- JavaScript bridge for seamless integration

```kotlin
// Native behavior (recommended for most apps)
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.NATIVE
)

// Web behavior (for consistent web experience)
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.WEB
)
```

**Note:** The behavior type can only be set during SDK initialization and cannot be changed at runtime.