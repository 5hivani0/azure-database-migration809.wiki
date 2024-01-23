## Overview  
Establish a secure and well-managed SQL database environment, incorporating measures for security, efficient migration, and comprehensive validation to guarantee the integrity of the data and configurations.  
  
## Steps Taken  
1. SQL Database Setup
- An SQL Database was set up within a designated resource group on a specified server, ensuring efficient database handling. This step is fundamental in laying the groundwork for effective data storage and retrieval.  
  
2. Configuring SQL Firewall Rules  
- To enhance security, firewall rules for SQL Server were configured. This configuration ensures that only the designated VM can securely connect to the SQL Server, bolstering the overall security of the database environment.
    - I added a specific firewall rule that restricted access to SQL Server by specifying the VM's IP address as both the start and end IP addresses.
    - Then ensured that the VM can securely connect to the SQL Server.  
  
3. Azure Data Studio Installation  
- [Azure Data Studio](https://azure.microsoft.com/en-gb/products/data-studio) was installed on the production Windows VM, facilitating database administration
- I established a connection to the existing on-premise database using Azure Data Studio.
    - I clicked **Server** in the activity bar, and selecting **New Connection**.
    - In the connection dialog, I selected Microsoft SQL Server as server type, and entered the necessary connection details, such as server name (in this case `localhost`), authentication type (Windows Authentication), and login credentials.
    - When selecting my database, I was prompted with the following:
<img width="966" alt="ConnectionError" src="https://github.com/5hivani0/azure-database-migration809/assets/149093767/d9d3514b-aff3-42d0-8ea8-b1886e8abbe9">  
  
- Enabling the Trust server certificate option signifies that you trust the certificate provided by the SQL Server. By doing so, you allow Azure Data Studio to establish a secure connection with the server, and any data sent or received during your interactions with the database remains encrypted and protected from unauthorized access.   
    - I clicked **Enable Trust server certificate** and was then able to select the database AdventureWorks database I had previously established. Then i clicked **Connect** and **Enable Trust server certificate** again, and was then able to access the database. 
  
- I then established a connection to the newly created Azure SQL Database, enabling seamless interaction and management of databases. 
    - I clicked **Server** in the activity bar, and selecting **New Connection**.
    - In the connection dialog, I selected Microsoft SQL Server as server type, and entered necessary connection details, such as server name (copied from the SQL Database Overview page in he Azure Portal), authentication type (SQL Login), and login credentials (the ones I previously set up when I first provisioned the Azure SQL Server). 
    - I then was able to select my desired Azure SQL Database from the **Database** pane, and clicked **Connect**.

  
4. Installing SQL Server Schema Compare Extension  
- I installed the SQL Server Schema Compare extension within Azure Data Studio, and used this extension to compare and migrate the schema from the on-premise database to the Azure SQL Database. This step helps set the foundation for further steps in the database migration process. 
    - After installation, I right clicked the database and chose **Schema Compare**
    - Then clicked the `...` button and chose the source connection to my local SQL Server database and the target connection to my Azure SQL Database
    - Then clicked **OK** and the **Compare** button at the top of the Schema Compare page. 
    - I selected the specific schema changes you want to apply to the Azure SQL Database project (in this case, all changes).
    - Then clicked the **Apply** button at the top of the **Schema Compare** page and then clicked **Yes**, to synchronize the schema between the local database and the Azure SQL Database. 
    - Once completed successfully, I received the message: **Apply schema compare changes succeeded**, and the new schema in the established Azure SQL connection should be visible once refreshed.
  
5. Installing Azure SQL Migration Extension and Creating an Azure Database Migration Service  
- To streamline the migration process, the SQL Server Schema Compare extension was installed within Azure Data Studio. This extension was utilised to compare and migrate the schema from the on-premise database to the Azure SQL Database, ensuring consistency and integrity in the database structure.  
- Furthermore, the Azure SQL Migration extension was installed within Azure Data Studio, providing a dedicated tool for the migration of data from the on-premise database to the Azure SQL Database. This step ensures a smooth and efficient transfer of data, minimizing downtime and potential disruptions.  
    - I created an **Azure Database Migration Service** by navigating to the Azure portal to **Azure Database Migration Services** and clicking **Create** and used the default configurations.
    - I then clicked **Select** where I then chose a descriptive name for my service and selected the same resource group and location as my VM.
    - Once both the SQL Server Schema Compare and Azure SQL Migration extension were installed on Azure Data Studio, I right-clicked on my local SQL Server database and selected **Manage**
    - In the opened window, under **General** I clicked on **Azure SQL Migration**, and then the **Migrate to Azure SQL** button.
    - This opened the Migration Wizard where I selected my database (AdventureWorks) which I wanted to migrate.
    - I confirmed and configured my selected my target (**Azure SQL Database**), by filling out the details of the target, such as subscription, resource group, SQL Database Server, and provide login credentials to connect to this server, and was then able to select my target database.
    - I then downloaded and installed [Integration Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=39717), to handle connectivity between the source and target during migration.
   - I then copied and pasted a key provided by Azure Data Studio into integration runtime and clicked **Register**, then **Launch Configuration Manager**.
   - Back in Azure Data Studio, I then proceeded to the next step of providing the necessary credentials for Windows authentication to my local SQL Server.
    - In **Edit**, under **Select tables** tab, I then selected all the tables I wanted to migrate, then clicked **Update**.
   - Then I clicked the **Run Validation** button to ensure the migration settings are correct and to help identify and resolve any potential issues that could occur in the migration process, ensuring the migrations runs smoothly without errors.
   - Once validation was successful, I clicked **Start migration** and waited until my migration status turned from **Creating** to **Succeeded**.
  
6. Database Migration Validation  
- This validation process ensured that the migration adhered to principles of data integrity and that the database on Azure mirrored the on-premise database accurately.
    - Confirmed the success of the migration process through inspecting the migrated database, including data, schema, and configurations.
    - One example of a check, was selecting the top 1000 rows of tables to ensure that data had been stored in the Azure SQL Database.