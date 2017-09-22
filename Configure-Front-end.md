The front end of the application must be configured before it can be built and deployed. To configure the front end follow these steps. This steps assume you have already cloned or downloaded the source code, as described [here](Deploy-Web-Services).

## 1. Determine App URL
Sign into your Azure portal and select from the sidebar Resource groups.

[[/Resources/fe_1.png]]

Select the recourse group that matches your application name.

[[/Resources/fe_2.png]]

Select the item that is of type: App Service. 

[[/Resources/fe_3.png]]

Copy the URL.

[[/Resources/fe_4.png]]

## 2. Put URL into front end config file

In the source code under Frontend/app/pages/enterprises/config.ts paste the URL into the apiUrl

[[/Resources/fe_5.png]]
[[/Resources/fe_6.png]]

## 3. Obtain MapBox API Key

Go to (mapbox.com)[https://www.mapbox.com] and either create a new account or sign into an existing one.

[[/Resources/fe_7.png]]

Select My access tokens.

[[/Resources/fe_8.png]]

Select the blue button "Create a new token".

[[/Resources/fe_9.png]]

Name your token, leave the default selections and hit generate. 

[[/Resources/fe_10.png]]

Copy the token.

[[/Resources/fe_11.png]]

## 4. Save key into front end config file

In the source code, navigate to Frontend/app/secretConfigTemplate.txt. Follow the instructions, which involve copying the file elsewhere and renaming it, and pasting in the token.

[[/Resources/fe_12.png]]