Follow these steps to create a .apk file, which is a complete Android application. Once an .apk file has been obtained, one can deploy it through any means desired, such as through the Google Playstore, or even [through email](https://developer.android.com/distribute/marketing-tools/alternative-distribution.html).

## 1. Install the NativeScript CLI
Follow the [NativeScript instructions](http://docs.nativescript.org/angular/start/quick-setup) to setup its Command Line Interface and all dependencies. Make sure you follow any extra steps listed for Android development.

## 2. Run in an emulator
Using the terminal, [navigate](https://stackoverflow.com/a/9547792/5740181) to the directory where you have placed the _Back on Track_ code repository. Navigate inside the 'Frontend' folder, where you should be able to run the app using an Android emulator using the command:
```
tns run android
```
From here you can debug the application and ensure it is working as expected.

## 3. Generate releasable apk
Follow [these steps](https://docs.nativescript.org/publishing/publishing-android-apps) to create an Android keystore and build the app into a releasable APK.