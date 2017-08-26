1. Sign into the Azure portal
2. From the menu on the left, select “SQL databases”
[[/Resources/sup_1.png]] 

3. Select “Add”

[[/Resources/sup_2.png]]
 
4. Configure settings as follows:
* Database name: backontrack
* Subscription: starts with 54e22dbb…
* Resource group: Create new one called “backontrack”
* Select source: Blank database

[[/Resources/sup_3.png]]
 
Server: Create a new server with details as follows:
* Server name: backontracksql
* Server admin login: backontrackadmin
* Password: see email
* Location: Australia Southeast
* Allow azure services to access server: true

[[/Resources/sup_4.png]]
 
Want to use SQL elastic pool?: Not now
Pricing tier: Select “Basic” with 2GB storage

[[/Resources/sup_5.png]]
 
Leave Collation as it is.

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
App name: backontrack
Subscription: starts with 54e22dbb…
Resource Group: Use existing: backontrack

[[/Resources/sup_10.png]]
 
App Service plan/Location: Click “Create New”
App Service plan: backontrack
Location: Australia Southeast
Pricing tier: ##F1 Free

[[/Resources/sup_11.png]]
 
5. Click “Create”

## Storage
1. From the menu on the left, click “Storage accounts”

[[/Resources/sup_12.png]]
 
2. Click “Add”

[[/Resources/sup_13.png]]
 
3. Configure settings as follows:
* Name: backontrack
* Deployment model: Resource manager
* Account kind: Blob storage
* Performance: Standard
* Replication: Locally-redundant storage (LRS)
* Access tier: Hot
* Storage service encryption: Enabled
* Secure transfer required: Enabled
* Subscription: starts with 54e22dbb…
* Resource group: Use existing: backontrack
* Location: Australia Southeast

[[/Resources/sup_14.png]]

[[/Resources/sup_15.png]]
 
 
4. Click “Create”

