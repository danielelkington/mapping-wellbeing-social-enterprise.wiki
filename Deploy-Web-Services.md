_Back on Track_ relies on web services being present that it can call. These instructions should be followed to upload the latest version of the web services to the cloud. It is assumed you have already created a Web Services resource in Azure using [these steps](Azure-Setup).
## 1. Install Visual Studio 2017
The easiest way to deploy the _Back on Track_ ASP.net web services is using Visual Studio 2017 on a Windows computer. If you do not have Visual Studio 2017, download and install it from [here](https://www.visualstudio.com/downloads/). Please note that as of September 2017 it is not possible to deploy web services using Visual Studio for Mac, or Visual Studio Code. While deployment has been tested using Visual Studio Enterprise 2017, it should also work with the free Visual Studio Community 2017.

## 2. Download and compile code
Clone the _master_ branch of [this git repository](https://github.com/danielelkington/mapping-wellbeing-social-enterprise.git), or another branch of your choosing. If you do not have git installed on your computer or are unfamiliar with using git you could [download the repository as a zip file](https://github.com/danielelkington/mapping-wellbeing-social-enterprise/archive/master.zip) or [use SourceTree](https://www.sourcetreeapp.com).

Once the repository is on your computer, open the Backend solution located in the Backend folder in Visual Studio 2017.

[[/Resources/web-services_01.png]] 

Once the project has loaded, click 'Build Solution' from the 'Build' menu.

[[/Resources/web-services_02.png]] 

If this is successful you should see a success message in the Output window.

[[/Resources/web-services_03.png]]

It is advised that you run tests before uploading the web services to ensure that the latest version of the code is working correctly. To do this, select 'Test' -> 'Run' -> 'All Tests'.

[[/Resources/web-services_04.png]] 

You should be able to easily see if all tests pass from the tests window.

[[/Resources/web-services_05.png]] 

## 3. Configure database settings and upload
In the Solution Explorer (usually on the right of the Visual Studio window), right click the Backend.WebServices project and click 'Publish'.

[[/Resources/web-services_06.png]] 

In the Publish tab, select 'Microsoft Azure App Service', 'Select Existing', and 'Publish'.

[[/Resources/web-services_07.png]] 

Sign into your Azure account, and select the Back on Track web service resource you created.

[[/Resources/web-services_08.png]] 

While at this point the app may automatically deploy, the deployed application will not work properly because it cannot access your Azure database. To provide database credentials, click 'Settings'.

[[/Resources/web-services_09.png]] 

In the Settings tab, click the three dots in the Databases area.

[[/Resources/web-services_10.png]] 

You can find the database server name in the Azure portal - enter this and select 'SQL Server Authentication'. Enter a username and password of a database account that has read and write permissions to the app. While you could use the root administrator password you entered in the Azure portal, it is strongly recommended that you create a separate database user with its own password for the web app. Under 'Select or enter a database name', select 'backontrack'.

[[/Resources/web-services_11.png]] 

Then click 'Test Connection' to ensure that all details have been entered correctly and the credentials you have entered can be used to access the database. (Note that firewall issues may prevent this test from being successful - if so follow step 1 [here](Database-Setup).

[[/Resources/web-services_12.png]]

Click 'Save' to save your database settings. You will not need to do this the next time you deploy as it will be saved as a Publish Profile. (If you ever commit the project into a source control repository, be careful not to commit the Publish Profile as it contains the database connection string, including the password, in plain text.)

[[/Resources/web-services_13.png]]

Finally, click 'Publish' to deploy the web services to Azure. A web browser will be opened once this is completed.
[[/Resources/web-services_14.png]]

## 4. Test
To check that the APIs are live in Azure, you can send a GET request to [App URL]/api/enterprise, which will return a JSON list of all enterprises. The App URL can be found in Azure. For example, the full path might be https://backontrack.azurewebsites.net/api/enterprise.

This might not work in a web browser, so it is recommended that you use a client such as [Postman](https://www.getpostman.com/) to easily call the API.

[[/Resources/web-services_15.png]]