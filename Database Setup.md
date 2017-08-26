## 1.	
Go to portal.azure.com (https://portal.azure.com/#dashboard/private/ea09cde8-1a28-4064-8cfd-afaf5ce4500e ), sign in using your account details, find our backontrack SQL database, click “Set server firewall”, and put in your IP address (or whatever IP address your computer is using). 

[[/Resources/ctdb_1.png]]

## 2.	
Download and install SQL Server Management Studio https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms

[[/Resources/ctdb_2.png]]

## 3.	
Open it, and connect using the following details: 
Server Type: Database Engine
Server Name: backontracksql.database.windows.net
Authentication: SQL Server Authentication

[[/Resources/ctdb_3.png]]

## 4.	
From there, I usually expand the “Databases” bit, right click the schema I’m interested in, and click “New Query”. From there you can execute whatever SQL scripts you want. If you play around with SQL Server Management studio you can also do a lot of stuff in the GUI if you prefer. 

[[/Resources/ctdb_4.png]]
