## Usage

After installing the SDK, you can now use it in your Android application. 

To launch the chat, call `sdk.launchChat(context = context)` in your activity or fragment:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyApplicationTheme {
                Box(modifier = Modifier.fillMaxSize()) {
                    MyButton()
                }
            }
        }
    }


### Initialization

```kotlin
ChatKindlySDK(
    application: Application,
    chatBotKey: String,
    codeLanguage: String = "en",
    getAuthToken: ((chatId: String) -> Deferred<String>)? = null
)
```

This method initializes the Kindly chat SDK

### Launch Chat

Opens the chat bot.

```kotlin
fun launchChat(context: Context)
```

### Close Chat

This method closes the chat.

```kotlin
fun close()
```

### End Chat

Ends the chat. It also emits a `StartOver` event to the `SettingsEventsFlow` and then closes the chat.

```kotlin
fun endChat()
```

### Set New Context

This method sets a new context for the chat. which will be sent when the connect is called in the SDK, or on button tap, or when a message is sent, and this variable will be cleared when a successful result is returned.

```kotlin
fun setNewContext(context: Map<String, String>)
```

### Clear New Context

This method clears the current context that has been set.

```kotlin
fun clearNewContext()
```

### Trigger Dialogue

This message start the chat bot with a pre-defined dialogue.

```kotlin
KindlySDK.launchChat(context=context, triggerDialogueSlug = "trigger_dialogue_id")
```

You can also trigger a dialogue while the chat bot is displayed using:

```kotlin
KindlySDK.triggerDialog("trigger_dialogue_id")
```