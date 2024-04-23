### Kindly notification support in handover

First provide the SDK with the FCM token using:

```Kotlin
KindlySDK.saveNotificationToken(token = "firebase_token")
```

### When a push notification is received

Forward the notification to SDK using

```Kotlin
KindlySDK.handleNotification(remoteMessage = remoteMessage)
```

The SDK will double-check if notification type is a Kindly notification before handling it

