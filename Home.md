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
}

@Composable
fun MyButton() {
    val context = LocalContext.current
    Button(onClick = {
        sdk.launchChat(context = context)
                     },
        ) {
        Text(text = "Click Here")
    }
}
```

## 