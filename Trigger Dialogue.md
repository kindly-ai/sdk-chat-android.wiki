This displays the chat bot with a pre-defined dialogue.

```kotlin
KindlySDK.launchChat(context = context, triggerDialogueId = "trigger_dialogue_id")
```

You can also trigger a dialogue while the chat bot is displayed using:

```kotlin
KindlySDK.triggerDialog(id = "trigger_dialogue_id", displayChat = true, context = context)
```
