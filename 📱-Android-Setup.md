# 📱 For Android 

Document for setup Android Project

### 📔 Maven Central 

``` gradle
repositories {
    google()
    mavenCentral()
}

dependencies {
    //RM SDK 
    implementation("io.revenuemonster.sdk:rm-kotlin-sdk:2.0.0")
    //Coroutine
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.6.4")
    //Kotlinx Datatime
    implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.4.0")
}

```

For SDK you can more specific
``` gradle
implementation("io.revenuemonster.sdk:rm-kotlin-sdk-android:2.0.0")
```




### 📜 For older Android Project (Optional)

For Android, RM-Kotlin-SDK work on Android 5.1 (API 22) or greater.\
If your target Android devices running **lower** than Android 8 (API 26)⚠\
Please config your `build.gradle` as shown below

```bash
android {
  defaultConfig {
      # add this line
      multiDexEnabled = true
  }

  compileOptions {
      # add this line
      coreLibraryDesugaringEnabled = true

      sourceCompatibility = JavaVersion.VERSION_1_8
      targetCompatibility = JavaVersion.VERSION_1_8
  }

  dependencies {
    # add this line
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:1.1.5")
  }
}
```

And make sure your [Android Gradle plugin](https://developer.android.com/studio/releases/gradle-plugin#updating-plugin)
set to 4.2.0 or higher.


### Example
```kotlin

    CoroutineScope(Dispatchers.Main).launch {

        val config = Config(
            clientID = "",
            clientSecret = "",
            privateKey = "",
            sandbox = true
        )

        try {
            val auth = RevenueMonsterAuth(config).getAccessToken()
            val sdk = RevenueMonsterSDK(auth)

            val result = sdk.payment.getTransactions()
            println(result)
        }catch (e: RMException){
            //Raw format
            println(e.message)
            //RM Exception
            println(e.errorCode)
            println(e.errorMessage)
        }catch (e: Throwable){
            e.printStackTrace()
        }

    }

```

