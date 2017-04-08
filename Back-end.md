The back-end "Business Logic" layer will use cloud web services, providing APIs callable by the mobile application to give it access to the app's data. Data will be transmitted between the client and the server using the JSON format. It is expected that this will be written in C# using ASP.Net.

# Methods
Initially the web services will be very simple, with just two API methods needed:
* GetEnterprises
* GetEnterprise

These can be summarised as follows:
## GetEnterprises
This parameter-free GET-request method retrieves a list of all social enterprises in the app, including meta-data such as their name, the date when they were last modified, the URL of an image, and whether they have passwords.

## GetEnterprise
This GET-request method takes two parameters - The Id of an enterprise to fetch, and (optionally) a password. If the enterprise has no password or the password is correct, the method returns details of the requested enterprise, including all participant and place details, along with URLs of any media.

# Object structure
Given the simplicity of the back-end at this stage, it is expected that only a few classes will be needed. Classes needed will include
* DataAccess classes: These will contain embedded SQL, will connect to the database, and retrieve requested information
* API classes: These will define the API calls, and make the relevant calls to the DataAccess classes
* Data Transfer Objects: These will represent business entities such as Enterprises, Participants, and Places, and will be serialised into JSON so that data can be transmitted to the client.