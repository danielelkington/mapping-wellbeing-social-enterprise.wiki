A database DDL setup script should be run in the Azure SQL database before the Web APIs will be able to work correctly. This can be done using the following steps:

## 1. Setup Firewall
Go to [portal.azure.com](https://portal.azure.com/), sign in using your account details, and find the backontrack SQL database. Make a note of the server name, then click “Set server firewall”, and put in your IP address (or whatever IP address your computer is using).

[[/Resources/ctdb_1.png]]
[[/Resources/ctdb_2.png]]

## 2. SQL Server Management Studio
Download and install SQL Server Management Studio https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms, which will help you to easily connect to the database and run scripts against it.

## 3. Connect to database
Open it, and connect using the following details: 
Server Type: Database Engine
Server Name: The server name you made a note of in step 1.
Authentication: SQL Server Authentication
Login/Password: Initially this will be the SQL Admin username/password you used when setting up the Database in the Azure portal (but is recommended that later you create your own DB users and use those from then on).

[[/Resources/ctdb_3.png]]

## 4. Prepare to execute scripts
Assuming the connection succeeds, expand the “Databases” expandable, right click the Back on Track schema, and click “New Query”. From here you can execute the SQL scripts you want.

[[/Resources/ctdb_4.png]]

## 5. Run Back on Track DDL Setup script
In the _Back on Track_ GitHub repository, copy the contents of the setup script, located at [Database/Setup.sql](https://github.com/danielelkington/mapping-wellbeing-social-enterprise/blob/master/Database/setup.sql). Paste it into SQL Server Management Studio, and press F5 to run it. You should see a number of success messages and no error messages indicating that it was run successfully.