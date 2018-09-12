### Enable Encryption

To enable AES encryption, set following fields in 'LogsConfig' builder:

```kotlin
        val logsConfig = LogsConfig(
                        encryptionEnabled = false,
                        encryptionKey = ""
                )
```