_Back on Track_ requires a SQL Database, Blob Storage and an App Service capable of running ASP.Net web endpoints in its backend. While this could be done on a local server or through other cloud providers, it has only been tested using the Microsoft Azure Cloud Platform, and hence this is what is recommended for use.

Before following these steps, a Microsoft Azure account should be setup and a subscription added. You can begin this [here](https://azure.microsoft.com/en-au/free/).

Once a valid subscription has been added (which could initially be a free trial subscription), the following steps should be followed to setup the necessary resources.
## Database
1. Sign into the [Azure portal](http://portal.azure.com)
2. From the menu on the left, select “SQL databases”

[[/Resources/sup_1.png]] 

3. Select “Add”

[[/Resources/sup_2.png]]
 
4. Configure settings as follows:
* Database name: backontrack
* Subscription: your subscription
* Resource group: Create new one called “backontrack” or a similar name
* Select source: Blank database

[[/Resources/sup_3.png]]
 
Server: Create a new server with details as follows:
* Server name: backontracksql or similar
* Server admin login: backontrackadmin
* Password: your choice
* Location: Australia Southeast
* Allow azure services to access server: true

[[/Resources/sup_4.png]]

[[/Resources/sup_5.png]]

* Want to use SQL elastic pool?: Not now
* Pricing tier: Select “Basic” with 2GB storage, or for a production environment potentially a higher tier.
* Leave Collation as it is.

5. Click “Create”
[[/Resources/sup_6.png]]

## Web Services
1. From the menu on the left, select “App Services”

[[/Resources/sup_7.png]]
 
2. Select “Add”

[[/Resources/sup_8.png]]
 
3. Select “Create” next to the “Mobile App” option

[[/Resources/sup_9.png]]
 
4. Configure settings as follows:
* App name: backontrack or similar
* Subscription: your subscription
* Resource Group: Use existing: backontrack (or whatever name you chose in a previous step)

[[/Resources/sup_10.png]]
 
* App Service plan/Location: Click “Create New”
* App Service plan: backontrack
* Location: Australia Southeast
* Pricing tier: F1 Free, or for a production environment a higher tier.

[[/Resources/sup_11.png]]
 
5. Click “Create”

## Storage
1. From the menu on the left, click “Storage accounts”

[[/Resources/sup_12.png]]
 
2. Click “Add”

[[/Resources/sup_13.png]]
 
3. Configure settings as follows:
* Name: backontrack (or similar)
* Deployment model: Resource manager
* Account kind: Blob storage
* Performance: Standard
* Replication: Locally-redundant storage (LRS)
* Access tier: Hot
* Storage service encryption: Enabled
* Secure transfer required: Enabled
* Subscription: your subscription
* Resource group: Use existing: backontrack
* Location: Australia Southeast

[[/Resources/sup_14.png]]

[[/Resources/sup_15.png]]
 
4. Click “Create”

If attempting to deploy the entire backend, you should now proceed to [setting up the database schema](Database-Setup).