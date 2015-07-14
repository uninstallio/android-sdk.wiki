[Uninstall Insights](http://uninstall.io) UNITY SDK
===================

[Uninstall SDK](http://uninstall.io) helps you understand the reasons for your app uninstalls, reduce the uninstall rate using a powerful predictive engine and also get app Re-installs through a unique actionable channel (Android version 2.3.3 and above). 

This guide will provide you step by step details on how to integrate the SDK in few minutes. Following steps outline the integration process in detail.


### Steps to integrate the sdk to your Android project.

1. [Create Android library project](#Create android library project).        
2. [Clone the github repository or download the zipped file\.](#clone-the-github-repository-or-download-the-zipped-file)     
3. [Add Unity classes.jar file to Android library project\.](#add-unity-classesjar-to-android-library-project)       
4. [Set the SDK “Token and Secret” in your project's string.xml file.](#set-the-sdk-token-and-secret-in-your-projects-stringxml-file)
5. [Configure SDK settings in the your project's AndroidManifest.xml file.](#configure-sdk-settings-in-the-your-projects-androidmanifestxml-file)     
6. [Add Application class to initialize the SDK\.](#add-application-class-to-initialize-the-sdk)


####Create Android library project.
Create an Android library project within the Android studio or Eclipse.

####Clone the github repository or download the zipped file.

Clone the github repository

```
git hub link
```

or download the zipped file.

```
git hub link
```

Unzip the "android-sdk-master.zip" file. 


#### Add UninstallIO_11.*.jar SDK file to project.

If you are using Eclipse, then follow the below steps to add the jar file.      
        [How to add a jar file](http://www.wikihow.com/Add-JARs-to-Project-Build-Paths-in-Eclipse-(Java))         
         
If you are using Android Studio, then follow the below steps to add the jar file.        
        [How to add a jar file](http://stackoverflow.com/questions/16608135/android-studio-add-jar-as-library)

####Add Unity classes.jar file to Android library project.
Copy Unity Android integration **classes.jar** (which is located in Unity-directory/Editor/Data/PlaybackEngines/androidplayer/release/bin) to the libs folder of the Android.

####Set the SDK “Token and Secret” in your project's string.xml file.

In eclipse, goto project's root folder --> res folder --> values folder --> strings.xml file. Add the following lines in the file.

```
<string name="notiphi_app_token">TOKEN_GIVEN_BY_UNINSTALL_SEPARATELY</string>
<string name="notiphi_app_secret">APP_SECRET_GIVEN_BY_UNINSTALL_SEPARATELY</string>
```
Note: If you do not have the token and secret then please drop a mail with name and email to android-dev-support@uninstall.io to get these credentials for your app. 

####Configure SDK settings in the Your project's AndroidManifest.xml file.

After adding the JAR into your project, modify your AndroidManifest.xml file as mentioned below:

1) Android Version: Set the minimum android SDK version to 10 or higher. 

```
<uses-sdk android:minSdkVersion="10" />
```
2) Permissions: Add the following permissions in the file and replace **YOUR_PACKAGE_NAME** with your application's package name. 

```
<permission android:name="YOUR_PACKAGE_NAME.permission.C2D_MESSAGE"
     android:protectionLevel="signature" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
<uses-permission android:name="YOUR_PACKAGE_NAME.permission.C2D_MESSAGE" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```


3) Uninstall Service and Receivers: Add the following xml code inside "application" tag and replace **YOUR_PACKAGE_NAME** with your application’s package name

```
<receiver
    android:name="com.notikum.notifypassive.receivers.NotiphiGCMBroadCastReceiver"
    android:permission="com.google.android.c2dm.permission.SEND" >
    <intent-filter>				
	<action android:name="com.google.android.c2dm.intent.RECEIVE" />
	<category android:name="YOUR_PACKAGE_NAME" />
    </intent-filter>
</receiver>
<receiver android:name="com.notikum.notifypassive.receivers.NetworkStateChangeReceiver">
    <intent-filter >
       <action android:name="android.net.conn.CONNECTIVITY_CHANGE"/>
    </intent-filter>
</receiver>
<receiver
    android:name="com.notikum.notifypassive.receivers.InstallReferrerReceiver"
    android:exported="true" >
    <intent-filter>
	<action android:name="com.android.vending.INSTALL_REFERRER" />
    </intent-filter>
</receiver>

<service android:name="com.notikum.notifypassive.services.GCMInformService" />
<service android:name="com.notikum.notifypassive.services.NotiphiGCMIntentService" />
<service android:name="com.notikum.notifypassive.services.NotificationInformService" />
```

4) Google Play Services Library Configuration .      
     a) [Add Google Play Services to Eclipse.](http://hmkcode.com/adding-google-play-services-library-to-your-android-app)   
     b) [Add Google Play Services to Android Studio.](http://developer.android.com/google/play-services/setup.html)

Note:: Google Play Services must be compiled against version 6.5 or above.
	
5) Add Meta data for Google play service : Add below meta data tag into your AndroidManifest.xml file inside the "application" tag.

```
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
```

####Add Application class to initialize the SDK.

a) Add the below import statement in your Launcher Activity of your application

```
import com.notikum.notifypassive.UninstallSession;
```

b) Add the below code inside the onCreate method of your Launcher Activity

```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        
        UninstallSession.init(context, 1);
    }
}   
``` 


