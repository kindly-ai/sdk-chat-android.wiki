# WebView Behavior

The Kindly SDK supports a WebView-based display mode that renders the chat interface using the same web-based UI as your website. This provides a consistent cross-platform experience while maintaining seamless integration with your Android app.

## Overview

When using WebView behavior (`BehaviorType.WEB`), the SDK:
- Displays the chat interface in an Android `WebView` with Jetpack Compose
- Automatically opens the chat when displayed
- Handles chat closure events to dismiss the WebView
- Provides JavaScript bridge for seamless communication
- Supports all Kindly widget events and functionality

## Initialization

To use WebView behavior, specify `behaviorType = BehaviorType.WEB` when initializing the SDK:

```kotlin
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY", 
    languageCode = "en", 
    behaviorType = BehaviorType.WEB
)
```

## Features

### Automatic Chat Management
- **Auto-Open**: Chat automatically opens when the WebView is displayed
- **Auto-Close**: WebView dismisses when the chat is closed from within the interface
- **Smart State Monitoring**: Efficient polling system that monitors chat state changes

### JavaScript Bridge
- **Two-Way Communication**: Native code can communicate with the web chat
- **Event System**: All Kindly widget events are forwarded to native code
- **State Synchronization**: Chat state is synchronized between web and native layers

### Event Support
The WebView implementation supports all standard Kindly widget events:
- `kindly:load` - Settings and configuration loaded
- `kindly:message` - New messages sent/received
- `kindly:buttonclick` - Button interactions
- `kindly:ui` - UI actions (open, close, end chat)
- `kindly:globalicon` - Global icon interactions

## Technical Implementation

### WebView Configuration
The WebView is configured with:
- JavaScript enabled
- DOM storage enabled
- Mixed content mode set to always allow
- Cache mode set to default
- Custom user agent for Kindly integration

### Smart Polling System
- **Resource Efficient**: Only monitors when chat is active
- **Fast Response**: 100ms polling interval for near-instant updates
- **Auto-Stop**: Stops monitoring when chat closes to save resources

### Jetpack Compose Integration
- **Modern UI**: Built with Jetpack Compose for modern Android development
- **Lifecycle Aware**: Properly handles Android activity lifecycle
- **State Management**: Uses Compose state management for WebView status
- **Back Handler**: Handles back button presses for proper navigation

### Security
- **Trusted Domains**: WebView loads from trusted Kindly domains
- **Secure Bridge**: JavaScript bridge uses `@JavascriptInterface` for secure communication

## Differences from Native Behavior

| Feature | Native Behavior | WebView Behavior |
|---------|----------------|------------------|
| **UI Framework** | Jetpack Compose | Web-based UI in WebView |
| **Performance** | Optimal native performance | Good web performance |
| **Customization** | Full Material Design theming | Web-based styling |
| **Offline Support** | Limited offline features | Web-dependent |
| **Integration** | Deep Android integration | Web-consistent experience |
| **File Access** | Native file pickers | Web file inputs |
| **Memory Usage** | Lower memory footprint | Higher due to WebView |

## When to Use WebView Behavior

### Recommended For:
- **Cross-Platform Consistency**: Same UI across web, iOS, and Android
- **Rapid Development**: Leverage existing web chat configuration
- **Custom Web Features**: Using advanced web-specific chat features
- **Brand Consistency**: Maintaining exact brand appearance from website

### Consider Native For:
- **Maximum Performance**: Apps requiring optimal performance
- **Deep Integration**: Apps needing tight Android integration
- **Offline Features**: Apps requiring offline chat capabilities
- **Material Design**: Apps prioritizing Material Design guidelines
- **Memory Optimization**: Apps with strict memory requirements

## Troubleshooting

### Common Issues

**WebView Not Displaying**
- Verify internet connection
- Check bot key configuration
- Ensure WebView server is accessible
- Verify network security config allows HTTP if needed

**Chat Not Auto-Opening**
- Check JavaScript console for errors
- Verify Kindly widget loads correctly
- Ensure event listeners are properly set up
- Check WebView JavaScript settings

**Events Not Firing**
- Confirm JavaScript bridge is initialized
- Check `@JavascriptInterface` method setup
- Verify event listener registration
- Check Logcat for JavaScript errors

### Debug Mode

For debugging WebView behavior, check Android Logcat:

```kotlin
// WebView logs are automatically logged with tag "WebViewScreen"
Log.d("WebViewScreen", "WebView debugging information")
```

Enable WebView debugging in debug builds:
```kotlin
if (BuildConfig.DEBUG) {
    WebView.setWebContentsDebuggingEnabled(true)
}
```

## Compose Integration

### WebViewScreen Usage
The WebView is implemented as a Compose screen:

```kotlin
@Composable
fun WebViewScreen(onDismiss: () -> Unit) {
    // WebView implementation with:
    // - Back button handling
    // - Lifecycle management
    // - Auto-open/dismiss logic
    // - JavaScript bridge
}
```

### State Management
```kotlin
// Local state management
var isLoading by remember { mutableStateOf(true) }
var hasAttemptedAutoOpen by remember { mutableStateOf(false) }

// Reset state on each display
LaunchedEffect(Unit) {
    hasAttemptedAutoOpen = false
}
```

## Best Practices

1. **Memory Management**: Monitor WebView memory usage in production
2. **Lifecycle Handling**: Properly handle Android activity lifecycle
3. **Network Conditions**: Consider network conditions for WebView loading
4. **Error Handling**: Implement proper error handling for WebView failures
5. **Performance Testing**: Test on various Android devices and versions
6. **Compose Integration**: Follow Compose best practices for WebView integration

## Migration

### From Native to WebView
```kotlin
// Old initialization
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.NATIVE
)

// New initialization
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.WEB
)
```

### From WebView to Native
```kotlin
// Old initialization  
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.WEB
)

// New initialization
KindlySDK.start(
    application = application,
    botKey = "YOUR_BOT_KEY",
    behaviorType = BehaviorType.NATIVE
)
```

**Note**: Behavior type changes require app restart as it cannot be changed at runtime.

## Architecture

The WebView implementation follows the MVVM pattern with:
- **Model**: `KindlyWebEventModel` for JavaScript events
- **View**: `WebViewScreen` Compose function
- **Bridge**: `KindlyWebView` class with JavaScript interface
- **Navigation**: Integration with `ChatSDKActivity`
