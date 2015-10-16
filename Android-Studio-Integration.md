Please do following steps in order to integrate our SDK in a Android Studio project.

####Add UninstallIO_XX.jar file dependency in your project:

* Select "Project" option from the left corner. By default "Android" option is selected.

![select_project](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/select_structure.png)     

You should see a project structure like image below.

![project_structure](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/project_structure.png)

* Copy the UninstallIO_XX.jar file and paste it to libs folder.

![add_jar](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/add_jar.PNG)

* Open ''build.gradle'' file which present should be present inside your ''app''. Add snippet below to make the ''jar'' file available for your project.

```
compile files('libs/UninstallIO_XX.jar')
```

#### Add Google play services to your project.

Add snippet given below to your ''build.gradle'' file present inside your ''app''.

```
compile 'com.google.android.gms:play-services:6.5.87'
```

Final Structure of ''build.gradle'' file should be similar to the image shown below.

![final_image](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/final_image.PNG)

* Click "Sync Now" to keep the IDE up to date with project structure changes made to the Gradle files.

![sync_now](https://github.com/rajpriy1629/Image/blob/master/Android_Studio/sync_now.png)

XX indicates version number of the SDK jar file.