## Auto Log System Crashes

Add this to onCreate of Application class to auto catch system crashes. This also works with Crashlytics.
Source Medium Article: [Hide your crashes gracefully (and still report them)](https://proandroiddev.com/hide-your-crashes-gracefully-and-still-report-them-9b1c85b25875)

        class MainApplication : Application() {
        
            override fun onCreate() {
                super.onCreate()
        
                setupCrashHandler()
            }
        
            private fun setupCrashHandler() {
                val systemHandler = Thread.getDefaultUncaughtExceptionHandler()
                
                Thread.setDefaultUncaughtExceptionHandler { t, e -> /* do something here */ }
                
                Fabric.with(this, Crashlytics())
        
                val fabricExceptionHandler = Thread.getDefaultUncaughtExceptionHandler()
                
                Thread.setDefaultUncaughtExceptionHandler(AppExceptionHandler(systemHandler, fabricExceptionHandler, this))
            }
        
        }