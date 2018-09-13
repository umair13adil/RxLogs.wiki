Prerequisites
-------------

Logging is done on storage directory so it's very important to add these permissions to your project's manifest file first.

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

### **Note:** 
**_Min API level supported is 16._**

## Step 1. Add the JitPack repository to your build file

Add it in your root build.gradle at the end of repositories:
```groovy
allprojects {
  repositories {
    maven { url 'https://jitpack.io' }
 }
}
```
## Step 2. Add the dependency

```groovy
dependencies {
   implementation 'com.github.umair13adil:RxLogs:v0.1-beta'
}
```
## Step 3. Initialize the library in your [Application Class](http://developer.android.com/reference/android/app/Application.html):

```kotlin
class MainApplication : Application() {
    
        override fun onCreate() {
            super.onCreate()
    
            setUpPLogger() //Initialize PLogger here
        }

private fun setUpPLogger() {
             val logsPath = Environment.getExternalStorageDirectory().absolutePath + File.separator + "PLogs"
             
                     val logsConfig = LogsConfig(
                             isDebuggable = true,
                             savePath = logsPath,
                             zipFileName = "MyLogs",
                             exportPath = logsPath + File.separator + "PLogsOutput"
                     )

                     PLog.applyConfigurations(logsConfig, saveToFile = true) //Initialize configurations
                   
         }
}
```

## Step 4. Register it in the manifest file

```xml
<application
    android:name=".MainApplication"
    ...
    >
```
That's It. You are all setup.