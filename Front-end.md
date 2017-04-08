The application's front-end, at least initially, will consist of an Android and an iOS app, written in a single codebase using [Telerik's NativeScript](https://www.nativescript.org) framework.
* Microsoft's [TypeScript](https://www.typescriptlang.org) language will be used, which adds static typing to JavaScript, removing a number of possible bugs and errors
* The [Angular](https://angular.io) framework will be used to help structure the application, and make it easier to reuse code as part of a web-app in the future
* Automated tests will be written to extensively test all JavaScript-related functionality

## Overview
The basic flow of the app, at least initially, involves
* Viewing a list of social enterprises, and selecting one the user is interested in
* This downloads data for the enterprise to the device
* A list of "Participants" from this enterprise is displayed, and the user can select one
* The user is then shown a map with places from this participant's story shown on it
* On selecting a place, media associated with this place (such as photos or audio) is displayed

To improve the application's performance, selecting a social enterprise for the first time will download data associated with the enterprise will be downloaded to the user's device, and store it in a local [SQLite](https://www.sqlite.org) database with a schema similar to the [one in the backend](Database). Similarly, media will be stored in a filesystem on the device in a similar way to the [Cloud storage](Cloud Storage) in the backend.

## Classes
Classes will be divided into the following categories:
### Business Objects
These will represent business entities such as "Enterprise", "Participant", and "Place". It will be possible to construct these from the JSON received from the back-end, and it will be possible to retrieve such objects in this format from the device's local database
### APIClient Objects
One or more classes will give easy access to service calls to the device's backend. Using dependency injection, it will be easy to mock these out for unit testing purposes.
### DataAccess Objects
One or more classes will give easy access to a SQLite database stored locally on the device. This will expose methods that will return Business Objects constructed from this database.
### FileAccess Objects
One or more classes will simplify access to files on the device.
### AppComponents
A number of AppComponents will be written to represent the various pages of the app. Dependencies, such as the need to access files, the local database, or APIs, will be injected into these as necessary.

It should be noted that other classes may need to be created that do not fit into the categories described above. CSS and XML files will also be created to handle the application's appearance.