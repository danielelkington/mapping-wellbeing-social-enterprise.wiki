To deploy _Back on Track_, the following steps must be followed:
# Deploy Back-end
## 1. [Setup Azure Resources](Azure-Setup)

An Azure subscription should be setup, and resources should be created for an Azure SQL Database, Blob Storage Account, and App Service, as described [here](Azure-Setup).

## 2. [Run Database setup script](Database-Setup)
A connection should be made to the database, and the DDL setup script to setup tables should be run as described [here](Database-Setup).

## 3. [[Deploy Web Services]]
ASP.net web services should be configured and deployed to Azure using Visual Studio as described [here](Deploy-Web-Services).

# Deploy Front-end
## 4. [Install Nativescript](http://docs.nativescript.org/start/quick-setup)
The NativeScript CLI and its dependencies should be setup so that the app can be built for iOS and Android as described [here](http://docs.nativescript.org/start/quick-setup). If intending to build for iOS these steps will need to be followed on a Mac.

## 5. [[Configure Front-end]]
The backend API URL and a MapBox Token need to be configured in the front-end code as described [here](Configure Front-end).

## 6. [[Build and deploy iOS app]]
Using NativeScript the app can be built for iOS, and it can then be uploaded to iTunes Connect and ultimately the App Store using the steps described [here](Build-and-deploy-iOS-app).

## 7. [[Build and deploy Android app]]
Using Nativescript the app can be built for Android, and it can then be uploaded to the Play Store using the steps described [here](Build-and-deploy-Android-app).