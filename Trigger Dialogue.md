This displays the chat bot and triggers the dialogId provided

```kotlin
KindlySDK.launchChat(context = context, triggerDialogueId = "trigger_dialogue_id")
```

You can also trigger a dialogue manually using:

```kotlin
KindlySDK.triggerDialogue(id = "trigger_dialogue_id")
```
