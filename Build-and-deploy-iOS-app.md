Please note that in order to build an iOS app you must have a modern Mac computer - this will not work on Windows. If you want to load it onto a real device or upload it to iTunes Connect so it can go through beta testing or so it can be uploaded to the App Store, you will also need to be a member of the Apple Developer Program, which [costs US$99/year](https://developer.apple.com/support/purchase-activation/).

It is assumed that you have the code repository on your Mac and have configured it according to the [provided instructions](Configure-Front-end). Please follow these instructions:
## 1. Install Xcode
In the Mac App Store, search for ['Xcode'](https://itunes.apple.com/au/app/xcode/id497799835?mt=12), and install it. Once it has installed you will need to open it and follow further prompts to complete its setup.

Because _Back on Track_ uses CocoaPods, you will need to install CocoaPods using the following Terminal command:
```
sudo gem install cocoapods
```

## 2. Install the NativeScript CLI
Follow the [NativeScript instructions](http://docs.nativescript.org/angular/start/quick-setup) to setup its Command Line Interface and all dependencies. Make sure you follow any extra steps listed for iOS development.

## 3. Build using NativeScript
Using the terminal, [navigate](https://stackoverflow.com/a/9547792/5740181) to the directory where you have placed the _Back on Track_ code repository. Navigate inside the 'Frontend' folder, where you should be able to run the app using the iOS simulator using the command:
```
tns run iOS --emulator
```
This should work without being a member of the Apple Developer Program. If you are a member of the Apple Developer program and wish to debug the app on a physical device or upload it to iTunes Connect, run the following command to build the app for releasing:
```
tns build iOS --release
```
If this is successful you should see a 'Build Succeeded' message. Please note that at the time of writing a critical file gets missed from each build - you will need to copy it manually. Find the following file in the repository and copy it:
```
Frontend/node_modules/nativescript-sqlite/platforms/ios/module.modulemap
```
Then paste it into this location:
```
Frontend/platforms/ios/internal/
```
## 4. Open in Xcode
Open the following file using Xcode:
```
Frontend/platforms/ios/Frontend.xcworkspace
```
On selecting the 'Frontend' project at the left of the screen you should be able to set things such as the Bundle Identifier (created in iTunes Connect), version, build, and provisioning profiles.
[[/Resources/ios_01.png]]
By plugging in a device through USB and setting it up in Xcode, you should be able to run the app on a physical device. To upload it to iTunes Connect, select 'Product' -> 'Archive', and follow the prompts.

Please note that there are often issues encountered with these steps, and solving these problems generally requires some knowledge of iOS deployment.