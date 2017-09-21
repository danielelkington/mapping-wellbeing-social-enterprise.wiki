**NOT COMPLETE** 

To configure the front end follow these steps. 

Sign into your Azure portal and select from the sidebar Resource groups.

[[/Resources/fe_1.png]]

Select the recourse group that matches your application name. (Ours being backontrack). 

[[/Resources/fe_2.png]]

Select the item that is type: App Service. 

[[/Resources/fe_3.png]]

Copy the URL. 

[[/Resources/fe_4.png]]

In your GitHub under Frontend/app/pages/enterprises/config.ts paste the URL into the apiUrl

[[/Resources/fe_5.png]]
[[/Resources/fe_6.png]]

Then go to mapbox.com and either create a new account or sign into one. 

[[/Resources/fe_7.png]]

Select My access tokens. 

[[/Resources/fe_8.png]]

Select the blue button Create a new token. 

[[/Resources/fe_9.png]]

Name your token, leave the default selections and hit generate. 

[[/Resources/fe_10.png]]

Copy the token. 

[[/Resources/fe_11.png]]

And under Frontend/app/secretConfigTemplate.txt paste the tokin. 

[[/Resources/fe_12.png]]