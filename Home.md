## Getting Started
Follow the steps below to get your Android application ready to receive pushes.

1. Include the following Maven repository URL in project's ### build.gradle:

> ### build.gradle
````
 allprojects {
    repositories {
        jcenter ()
        google()
        maven { url 'https://jitpack.io' }
    } 
}

````

2. Add foxpanda and android support library dependencies into your application's ### build.gradle:

> ### build.gradle
````
implementation 'com.github.fox-panda:foxpanda-android-sdk:v1.0'

````

3. Open your project in Android Studio. Go Tools > Firebase > Cloud Messaging and click "Set up Firebase Cloud Messaging":

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-13+at+7.25.09+PM.png)

4. Connect your app with Firebase, grant Android Studio access to your Google account (if needed), and create a new Firebase project:

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-13+at+7.25.20+PM.png)

5. Add FCM to your application and accept changes:

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-13+at+7.25.32+PM.png)

6. Goto Firebase Console > Project Setting > Android apps > Download google-services.json:

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-16+at+12.53.42+PM.png)

7. Add google-services.json file inside Android Studio > Project Structure > app directory:

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-16+at+12.52.38+PM.png)

8 . Goto Firebase Console > Project Setting > Cloud Messaging > Copy Server Key

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-16+at+12.54.18+PM.png)

9. Add this line to your build.gradle (Module: app)

````
buildConfigField("String", "FIREBASE_APP_KEY",firebaseAppKey)
````
![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-16+at+1.22.41+PM.png)

10. Add Cloud Messaging server key to gradle.properties:

````
firebaseAppKey="Your Firebase Server Key"
````

![](https://s3-us-west-2.amazonaws.com/foxpanda-documentavion/documentation/android/Screen+Shot+2018-07-16+at+1.27.56+PM.png)


***
SDK setup completed !!! Time to add some code into your MainAcitivity.class
***

1. Create Application Class 

````
public  class MyApplication : Application() {

    companion object {
        var instance = MyApplication()


    }

    override fun onCreate() {
        super.onCreate()
        instance = this
    }

    internal fun instance(): MyApplication {
        return instance
    }
}

````

2. Add Your Application Class to your Manifest.xml

````
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="demo.app.foxpandademo">

    <application
        android:name=".MyApplication" //replace MyApplication with your Application Class Name
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity
            android:name=".ScrollingActivity"
            android:label="@string/app_name"
            android:theme="@style/AppTheme.NoActionBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
````

3. Initialize FoxPanda SDK inside onCreate Function in MainActivity.class

````
 FoxPanda.initialize(this)
 AppBackgroundHelper.init(MyApplication.instance,this)
````
 
