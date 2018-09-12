### Export PLogs:    

    PLog.exportLogsForType(ExportType.TODAY)
                        .subscribeOn(Schedulers.io())
                        .observeOn(AndroidSchedulers.mainThread())
                        .subscribeBy(  
                                onNext = {
                                    PLog.logThis(TAG, "exportPLogs", "PLogs Path: $it", LogLevel.INFO)
                                    Toast.makeText(this@MainActivity, "Exported to: $it", Toast.LENGTH_SHORT).show()
                                },
                                onError = {
                                    it.printStackTrace()
                                    PLog.logThis(TAG, "exportPLogs", "Error: " + it.message, LogLevel.ERROR)
                                },
                                onComplete = { }
                        )
                        
### Print PLogs: 

        PLog.printLogsForType(ExportType.TODAY)
                            .subscribeOn(Schedulers.io())
                            .observeOn(AndroidSchedulers.mainThread())
                            .subscribeBy(
                                    onNext = {
                                        Log.i("PLog", "$it")
                                    },
                                    onError = {
                                        it.printStackTrace()
                                        PLog.logThis(TAG, "printLogs", "PLog Error: " + it.message, LogLevel.ERROR)
                                    },
                                    onComplete = { }
                            )
         
                
### Export Data Logs:

               PLog.exportAllDataLogs() 
                        .subscribeOn(Schedulers.io())
                        .observeOn(AndroidSchedulers.mainThread())
                        .subscribeBy(  
                                onNext = {
                                    PLog.logThis(TAG, "exportDataLogs", "DataLog Path: $it", LogLevel.INFO)
                                    Toast.makeText(this@MainActivity, "Exported to: $it", Toast.LENGTH_SHORT).show()
                                },
                                onError = {
                                    it.printStackTrace()
                                    PLog.logThis(TAG, "exportDataLogs", "Error: " + it.message, LogLevel.ERROR)
                                },
                                onComplete = { }
                        )
                        
                                                
### Print Data Logs: 

            PLog.printDataLogsForName(LogType.Location.type)
                                .subscribeOn(Schedulers.io())
                                .observeOn(AndroidSchedulers.mainThread())
                                .subscribeBy(
                                        onNext = {
                                            Log.i("DataLog", "$it")
                                        },
                                        onError = {
                                            it.printStackTrace()
                                            PLog.logThis(TAG, "printLogs", "DataLogger Error: " + it.message, LogLevel.ERROR)
                                        },
                                        onComplete = { }
                                )