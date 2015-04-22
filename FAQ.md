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
Ans : Update your Google Play Service version >= 6.5

===
#####Que : I am getting A SecurityException and app getting crash.
Ans : You miss to write below permission in AndroidManifest.xml file.
```
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
```