## Logging data to PLogs

To Log data to File simply call this:

```kotlin
    PLog.logThis(TAG, "buttonOnClick", "Log: " + Math.random(), LogLevel.INFO)
```

### Log Exceptions to File:
Both Exceptions & Throwable can be passed to logger.

```kotlin
    PLog.logExc(TAG, "uncaughtException", e)
```

Exceptions & Throwable can be tagged as severe by adding LogLevel.SEVERE:

```kotlin
    PLog.logExc(TAG, "uncaughtException", e, LogLevel.SEVERE)
```

