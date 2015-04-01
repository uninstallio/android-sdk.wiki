[Uninstall Insights](https://github.com/uninstallio/android-sdk) SDK VERSION DETAILS
===================

####Add UninstallIO_*.jar file dependency in your project:

**STEP 1 :** Select "Project" option from the left corner by default "Android" option is selected

![select_project](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/select_structure.png)     

you got project structure like below image.

![project_structure](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/project_structure.png)

**STEP 2:** Copy your downloaded UninstallIO_*.jar file and paste it to libs folder.

![add_jar](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/add_jar.PNG)

**STEP 3:** Open ''build.gradle'' file which present inside your ''app'' add below code snippet to make available ''jar'' file for project.

```
compile files('libs/UninstallIO_10.0.jar')
```
**NOTE:** Please change the jar file name according to jar available in github repo.    


#### Add Google play services to your project.

Add below code snippet to your ''build.gradle'' file present inside your ''app''.

```
compile 'com.google.android.gms:play-services:6.5.87'
```

Final Structure of ''build.gradle'' file similar to below image.

![final_image](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/final_image.PNG)

**FINAL STEP:** Click "Sync Now" to keep the IDE up to date with project structure changes made to the Gradle files.

![sync_now](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/sync_now.png)