## Overview  
Migrating the database was undertaken to optimise database management by leveraging a fully managed, platform-as-a-service (PaaS) solution, which would reduce administrative overhead, ensuring scalability, and taking advantage of built-in features for high availability, security, and performance optimization. In the process of migrating a database from an on-premise environment to Azure, several crucial steps were undertaken. First, the establishment of an SQL Database within a designated resource group and the creation of a server set the foundation for effective data storage and retrieval, ensuring efficient database handling. Configuring SQL Firewall Rules added an essential layer of security by restricting access to the SQL Server to only the designated Virtual Machine (VM). The installation of Azure Data Studio on the production Windows VM facilitated database administration, enabling secure connections and interactions with the database. The utilisation of the SQL Server Schema Compare extension within Azure Data Studio helped compare and migrate the schema from the on-premise database to the Azure SQL Database, laying the groundwork for subsequent migration steps. The installation of the Azure SQL Migration extension streamlined the migration process, ensuring consistency and integrity in the database structure. The creation of an Azure Database Migration Service further enhanced efficiency by providing a dedicated tool for data migration, minimising downtime and potential disruptions. The validation process post-migration confirmed adherence to data integrity principles, ensuring the Azure database accurately mirrored the on-premise database, with specific checks, such as inspecting data, schema, and configurations, confirming the success of the migration process  
  
## Steps Taken  
1. SQL Database Setup
- An SQL Database was set up within a designated resource group and new server.  
![create sql database](https://github.com/5hivani0/azure-database-migration809/assets/149093767/f0a12efb-33d9-4979-a377-5ade8d056f17)  
![create server](https://github.com/5hivani0/azure-database-migration809/assets/149093767/16d91db0-9789-4970-82be-0295c8a3389d)
  
2. Configuring SQL Firewall Rules  
- I configured firewall rules for my SQL Server that restricted access to my SQL Server by specifying the VM's IP address as both the start and end IP addresses.  
![firewall rule](https://github.com/5hivani0/azure-database-migration809/assets/149093767/64753ba1-00cc-4c44-931c-4bf1732bda97)
  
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
  
- I then established a connection to the newly created Azure SQL Database.
    - I clicked **Server** in the activity bar, and selecting **New Connection**.
    - In the connection dialog, I selected Microsoft SQL Server as server type, and entered necessary connection details, such as server name (copied from the SQL Database Overview page in he Azure Portal), authentication type (SQL Login), and login credentials (the ones I previously set up when I first provisioned the Azure SQL Server). 
    - I then was able to select my desired Azure SQL Database from the **Database** pane, and clicked **Connect**.
![datastudio connect to sql database server](https://github.com/5hivani0/azure-database-migration809/assets/149093767/ebaf6afc-35cd-49d9-b70b-966130140c79)
  

  
4. Installing SQL Server Schema Compare Extension  
- I installed the SQL Server Schema Compare extension within Azure Data Studio, and used this extension to compare and migrate the schema from the on-premise database to the Azure SQL Database. This step helps set the foundation for further steps in the database migration process. 
    - After installation, I right clicked the database and chose **Schema Compare**
    - Then clicked the `...` button and chose the source connection to my local SQL Server database and the target connection to my Azure SQL Database.  
![schema compare](https://github.com/5hivani0/azure-database-migration809/assets/149093767/704c2605-07f5-47e2-8640-85202b3d7ae0)
  
    - Then clicked **OK** and the **Compare** button at the top of the Schema Compare page. 
    - I selected the specific schema changes you want to apply to the Azure SQL Database project (in this case, all changes).
    - Then clicked the **Apply** button at the top of the **Schema Compare** page and then clicked **Yes**, to synchronize the schema between the local database and the Azure SQL Database. 
    - Once completed successfully, I received the message: **Apply schema compare changes succeeded**, and the new schema in the established Azure SQL connection should be visible once refreshed.
  
5. Installing Azure SQL Migration Extension and Creating an Azure Database Migration Service  
- The SQL Server Schema Compare extension was installed within Azure Data Studio. This extension was utilised to compare and migrate the schema from the on-premise database to the Azure SQL Database, ensuring consistency and integrity in the database structure.  
- Furthermore, the Azure SQL Migration extension was installed within Azure Data Studio, providing a dedicated tool for the migration of data from the on-premise database to the Azure SQL Database. This step ensures a smooth and efficient transfer of data, minimizing downtime and potential disruptions.  
    - I created an **Azure Database Migration Service** by navigating to the Azure portal to **Azure Database Migration Services** and clicking **Create** and used the default configurations.
    - I then clicked **Select** where I then chose a descriptive name for my service and selected the same resource group and location as my VM.  
![migration service 2](https://github.com/5hivani0/azure-database-migration809/assets/149093767/fdde8263-2d19-4982-bf69-bf151d1f0134)
  
    - Once both the SQL Server Schema Compare and Azure SQL Migration extension were installed on Azure Data Studio, I right-clicked on my local SQL Server database and selected **Manage**
    - In the opened window, under **General** I clicked on **Azure SQL Migration**, and then the **Migrate to Azure SQL** button.
    - This opened the Migration Wizard where I selected my database (AdventureWorks) which I wanted to migrate.  
![migrate 1](https://github.com/5hivani0/azure-database-migration809/assets/149093767/63a9f598-75d8-4ef2-a396-c1cdc526105e)
  
    - I confirmed and configured my selected my target (**Azure SQL Database**), by filling out the details of the target, such as subscription, resource group, SQL Database Server, and provide login credentials to connect to this server, and was then able to select my target database, and my migration service.  
![migrate 3](https://github.com/5hivani0/azure-database-migration809/assets/149093767/9ebf0b55-54ce-47f7-aa17-95cebf5002e1)
  
    - I then downloaded and installed [Integration Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=39717), to handle connectivity between the source and target during migration.
   - I then copied and pasted a key provided by Azure Data Studio into integration runtime and clicked **Register**.  
![integration runtime](https://github.com/5hivani0/azure-database-migration809/assets/149093767/42a8e63e-78d8-4232-90d2-0ddad6a8032f)
  
   - Back in Azure Data Studio, I then proceeded to the next step of providing the necessary credentials for Windows authentication to my local SQL Server.
    - In **Edit**, under **Select tables** tab, I then selected all the tables I wanted to migrate, then clicked **Update**.  
![select tables to migrate](https://github.com/5hivani0/azure-database-migration809/assets/149093767/ddceaf51-ae05-4ae1-ba59-84bb91f03938)
  
   - Then I clicked the **Run Validation** button to ensure the migration settings are correct and to help identify and resolve any potential issues that could occur in the migration process, ensuring the migrations runs smoothly without errors.  
![validate](https://github.com/5hivani0/azure-database-migration809/assets/149093767/b64b4d55-7ef2-474d-9692-b2ed74d55c17)
  
   - Once validation was successful, I clicked **Start migration** and waited until my migration status turned from **Creating** to **Succeeded**.  
![migration succeeded](https://github.com/5hivani0/azure-database-migration809/assets/149093767/0553c49e-b621-4d16-ac44-6ba709cfcffa)  
  
6. Database Migration Validation  
    - Confirmed the success of the migration process through inspecting the migrated database, including data, schema, and configurations.
    - One example of a check, was selecting the top 1000 rows of tables to ensure that data had been stored in the Azure SQL Database.  
![check migration](https://github.com/5hivani0/azure-database-migration809/assets/149093767/6260bc8d-a265-4b91-a095-1e8854331df6)
