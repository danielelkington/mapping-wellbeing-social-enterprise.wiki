The application's front-end consists of an Android and an iOS app, written in a single codebase using [Telerik's NativeScript](https://www.nativescript.org) framework.
* Microsoft's [TypeScript](https://www.typescriptlang.org) language has been used, which adds static typing to JavaScript, removing a number of possible bugs and errors
* The [Angular](https://angular.io) framework is used to help structure the application, and make it easier to reuse code as part of a web-app in the future
* Automated tests have been written to test some complicated and error-prone functionality

## Overview
The basic flow of the app, involves
* Viewing a list of social enterprises, and selecting one the user is interested in
* This downloads data for the enterprise to the device
* A list of "Participants" from this enterprise is displayed, and the user can select one
* The user is then shown a map with places from this participant's story shown on it
* On selecting a place, media associated with this place (such as photos or audio) is displayed

To improve the application's performance, selecting a social enterprise for the first time will download data associated with the enterprise will be downloaded to the user's device, and store it in a local [SQLite](https://www.sqlite.org) database with a schema similar to the [one in the backend](Database). Similarly, media is stored in a filesystem on the device in a similar way to the [[Cloud storage]] in the backend. Users have the option of turning off the downloading of media, in which case only the structured data is saved to the database.

## Classes
Classes are divided into the following categories:
### Business Objects
These will represent business entities such as "Enterprise", "Participant", and "Place". It will be possible to construct these from the JSON received from the back-end, and it will be possible to retrieve such objects in this format from the device's local database
### Service Objects
One class gives easy access to service calls to the device's backend. Using dependency injection, it will be easy to mock these out for unit testing purposes in the future.
### DataAccess Objects
One class gives easy access to a SQLite database stored locally on the device. This exposes methods that will return Business Objects constructed from this database.
### AppComponents
A number of AppComponents will be written to represent the various pages of the app. Dependencies, such as the need to access files, the local database, or APIs, are injected into these as necessary.

It should be noted that other classes have been created that do not fit into the categories described above. CSS and XML files have also been created to handle the application's appearance.