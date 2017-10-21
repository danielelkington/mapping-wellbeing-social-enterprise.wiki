# High-level Summary
_Back on Track_ is a **multi-tiered** application, with **Android and iOS** mobile app front-ends written in a single codebase using NativeScript, **API endpoints** in a back-end cloud service that the mobile apps communicate with, a **SQL Azure Database** in the cloud to store structured data, complemented by **Cloud Storage** buckets to store unstructured data.

[[/Resources/high-level-architecture.png]]

To facilitate the best user experience, data for different social enterprises is stored in application's back-end, and when a user selects a social enterprise the data is downloaded to their device (depending on the user's settings). From then on they can access this social enterprise without needing to download additional data to their device. This results in the user not having to download data for enterprises they are not interested in, new enterprises will be able to be added without requiring app updates, and once an enterprise has been added performance will be speedy.

The various tiers can be summarised as follows:
## Storage Layer
Data associated with the app can be categorised as either _structured_ or _unstructured_ data. Structured data includes things such as
* Enterprise details
* Participant details
* Place details
* Media meta-data

This is stored in a [SQL Azure Database](Database), in the Cloud.

Unstructured data includes binary files such as images, videos, and audio. This is stored in a [[Cloud Storage]] service. Files placed in here are accessible through simple URLs, which are stored in the SQL Database.

## Web Services Layer
For a number of good reasons, mobile applications should not directly access backend databases. To control access to data, [Web APIs](Back-end) have been created in ASP.Net, and will be deployed to a Cloud Service. The same APIs will be reused for all front-ends.

## Front-end Layer
The [front-end](Front-end) allows the user to interact with the app using their mobile device. Native applications instead of a web app result in a superior user experience and more easily enable the user of device sensors such as GPS abilities. The [Telerik Nativescript](https://www.nativescript.org) framework allows native iOS and Android applications to be easily created in a single codebase.