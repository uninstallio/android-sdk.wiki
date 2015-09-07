[Uninstall Insights](https://github.com/uninstallio/android-sdk) SDK VERSION DETAILS

===================
##### Que : I am getting a black notification.  
Ans : Add code snippet to your class which gets your GCM message.
```
if (mIntent.getStringExtra("is_notiphi") != null) {
    return;
 }
```     
===
##### Que : App getting crash and generate ResourceNotFoundException for notiphi_app_token or notiphi_app_secret.
Ans : Add notiphi_app_token & notiphi_app_secret in string.xml file.

===
##### Que : Get ClassNotFoundException for com.notikum.notifypassive.UninstallSession or any class inside the package com.notikum.notifypassive.* or com.notikum.notifypassive.*.*
Ans : Right click on Project-->Properties-->Java build path-->Order and Export tab-->Select **UnInstall.io** jar.

===
##### Que : I am getting Exception Caused by: java.lang.ClassNotFoundException: Didn't find class com.google.android.gms.location.LocationServices.
Ans : Uninstall SDK work only with Google play service version > 6.5 & above. Please update your Google Play Service.      
**Note ::** You have concern with Location class, or if you don't want to compile Location services. Kindly contact us.

===
##### Que : I am not getting email id of uninstall devices.
Ans : You miss to write below permission in AndroidManifest.xml file.
```
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
```
**NOTE ::** The above permission is optional for android version 4.0.4, but capturing a system email id we required above permission.

===
#####Que : App is not generating GCM device-token?     
Ans : This could be due to any one of the following reasons:      
* In string.xml file on adding the line <string name="vendor_gcm_sender_id" translatable="false">YOUR_GCM_SENDER_ID</string>
YOUR_GCM_SENDER_ID could have been set incorrectly.      
* The permission has not set properly in the AndroidManifest.xml file. please verify YOUR_PACKAGE_NAME should be replace with you application package name.     

===
#####Que : I am getting Exception **java.lang.NoClassDefFoundError: android/os/AsyncTask**.    
Ans : This is previously known issue of Google.       
If you already have an Application class please add following code snippet to that Application class. 
```
    try {
          Class.forName("android.os.AsyncTask");
    } catch(Throwable ignore) {
         //do nothing
    }
```
If you have not implemented an Application class, create another class MyApplication and implement as mentioned below.     
```
    public class MyApplication extends Application
    {
        @Override
        public void onCreate()
        {
            // begin add
            try {
                Class.forName("android.os.AsyncTask");
            } catch(Throwable ignore) {
            }
            // end add
            super.onCreate();
        }
    }
```
Add the MyApplication class to AndroidManifest.xml file as shown below.
```
    <application
       android:name=".MyApplication" 
       ...
        >...
    </application>
```
===
##### Que : How can I send my GCM device-token to Uninstall server.   
Ans : If you already implemented new implementation of GCM (using InstanceId). Please use our below method to send you GCM device-token.
```
UninstallTokenRegistration.registerPushToken(contex, YOUR_GCM_DEVICE_TOKEN, new PushTokenCallback() {

            @Override
            public void onSuccess() {
                //Perform your action

            }

            @Override
            public void onFailure() {
                //Please send device-token again.

            }
        });
```
====
##### Que : What we do with onSuccess() & OnFailure() method.    
Ans : While sending GCM device-token to Uninstall server, it's always not guarantee to device-token successfully send. There might be some error like device-token is null or empty and may also chance to server may not accept the request. For these we provide a callback method through above method.     
* While successful upload your device-token a callback method on onSuccess().
* While any error during upload of your device-token a callback method on onFailure().
**NOTE : **Kindly schedule to upload your device-token at Uninstall server if you callback method call to onFailure().

