# Custom Theming

Customize the appearance of the Kindly chat interface by setting your own color theme. The SDK provides two methods for theme customization:

1. Using a complete `KindlyThemeColors` object
2. Specifying individual colors

## Setting a Complete Theme

Create and configure a custom theme using the provided `CustomKindlyTheme` class:

```kotlin
// Create a custom theme
val darkTheme = CustomKindlyTheme(
    background = Color.Black,
    botMessageBackground = Color(0xFF333333),          // Dark gray
    botMessageText = Color.White,
    buttonBackground = Color(0xFFF44336),              // Red
    buttonText = Color.White, 
    userMessageBackground = Color(0xFF4CAF50),         // Green
    userMessageText = Color.White,
    headerBackground = Color(0xFF1A1A1A),              // Very dark gray
    headerText = Color.White,
    inputBackground = Color(0xFF333333),               // Dark gray
    inputText = Color.White
    // Add other color properties as needed
)

// Apply the custom theme
KindlySDK.setCustomTheme(darkTheme)
```

## Setting Individual Colors

For convenience, you can also specify just the colors you want to customize without creating a complete theme:

```kotlin
KindlySDK.setCustomTheme(
    background = Color.White,
    botMessageBackground = Color(0xFFE8E8E8),          // Light gray
    botMessageText = Color(0xFF333333),                // Dark gray
    buttonBackground = Color(0xFFF44336),              // Red
    buttonText = Color.White,
    userMessageBackground = Color(0xFF4CAF50),         // Green
    userMessageText = Color.White,
    headerBackground = Color(0xFF3F51B5),              // Indigo
    headerText = Color.White
    // Only specify the colors you want to customize
)
```

## Available Theme Properties

The following properties can be customized:

| Property | Description |
|----------|-------------|
| `background` | Main background color of the chat interface |
| `botMessageBackground` | Background color for bot message bubbles |
| `botMessageText` | Text color for bot messages |
| `buttonBackground` | Background color for buttons |
| `buttonOutline` | Outline color for buttons |
| `buttonText` | Text color for buttons |
| `chatLogElements` | Color for chat log elements like timestamps |
| `headerBackground` | Background color for the header |
| `headerText` | Text color for the header |
| `inputBackground` | Background color for the input field |
| `inputText` | Text color for the input field |
| `userMessageBackground` | Background color for user message bubbles |
| `userMessageText` | Text color for user messages |
| `maintenanceHeaderBackground` | Background color for maintenance header |

## Theme Priority

When setting a custom theme:

1. User-defined theme (set via `setCustomTheme`) takes precedence over any other theme
2. If no user theme is set, the theme from Kindly settings (configured in app.kindly.ai) will be used
3. If neither is available, the default SDK theme will be applied

## Clearing Custom Theme

To clear a custom theme and revert to the default or API-provided theme:

```kotlin
KindlySDK.clearCustomTheme()
```

## Implementation in App.kt

Here's an example of applying a custom theme in your application class:

```kotlin
override fun onCreate() {
    super.onCreate()
    
    // Initialize the SDK
    KindlySDK.start(
        application = this,
        botKey = YOUR_BOT_KEY,
        languageCode = "en"
    )
    
    // Apply a custom theme
    KindlySDK.setCustomTheme(
        background = Color.White,
        botMessageBackground = Color(0xFFE8E8E8),
        botMessageText = Color(0xFF333333),
        buttonBackground = Color(0xFFF44336),
        buttonText = Color.White,
        userMessageBackground = Color(0xFF4CAF50),
        userMessageText = Color.White
    )
    
    // Rest of your initialization code
} 