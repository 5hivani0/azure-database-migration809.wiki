## Overview ##  
The implemented strategy aimed to establish a resilient backup and recovery framework, ensuring the protection of critical production data and facilitating seamless development processes. By generating and storing backups in a secure Blob storage account, it mitigates risks associated with data loss or system failures. The creation of a dedicated development environment further safeguards the production system, allowing for controlled testing and experimentation. Automation of backups to Azure Blob storage enhances efficiency and adheres to best practices, simplifying recovery processes while preserving the integrity of vital production data. Overall, the strategy prioritizes data security, redundancy, and streamlined development workflows.  
  
## Steps Taken ##  
  
1. Backup the On-Premise Database
- In SMSS, I right-clicked my database and selected **Tasks** then **Back Up**.
- In the **Back Up Database** dialogue, I chose to save a full backup of my database in the default location: `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\`, ensuring data preservation.  
![backup](https://github.com/5hivani0/azure-database-migration809/assets/149093767/5fbe1bc1-a912-4eae-b200-d9ef61e00dfc)
  
- I then clicked **OK** and received a message to say the backup had been successful.  
  
2. Creating Blob Storage  
- In my Azure portal, I searched for **Storage accounts** under **Services** and then clicked the **Create** button.
- In the **Create storage account** page, I configured the subscription, resource group, storage account name and region settings.  
![create storage](https://github.com/5hivani0/azure-database-migration809/assets/149093767/27e676b1-1f6f-44d4-9797-856fcb19ca9b)
  
- I then clicked **Review + create** to validate my configuration before clicking **Create**.
- On the **Storage Account Overview** page, I then clicked on **Containers** and then **+ Container**, where I configured appropriate container settings, such as a unique name and access level before clicking **Create**.    
![container](https://github.com/5hivani0/azure-database-migration809/assets/149093767/b3945bb4-a880-4465-9768-68b36452b92c)  
  
3. Uploading Backup to Blob Storage   
- I went to my newly created container and clicked **Upload** and clicked on **Browse for files** button where I then navigated to where my backup file had been stored, selected it and then clicked **Upload**. 
- Once complete, the file was visibly listed on my container page. 
![container 2](https://github.com/5hivani0/azure-database-migration809/assets/149093767/10c84604-7fba-49c5-a9bb-a91682233c9f)
  
  
4. Restoring the Database in the Development Environment
- I followed a similar process to how I created my production VM in Stage 2, to create my development VM.  
![development vm](https://github.com/5hivani0/azure-database-migration809/assets/149093767/d701a7dd-a651-4b1e-9039-8788b86aa3cd)
  
- On the development VM, I installed SQL Server and SSMS to provide the necessary database infrastructure for testing purposes. 
- The backup file stored in the Blob storage container was downloaded and used to restore the database on the development VM, following similar steps to how I previously restored the database on my production VM in Stage 2.  
![restore development](https://github.com/5hivani0/azure-database-migration809/assets/149093767/cb45e56d-f10d-4b7c-870e-adf44d8e22d6)
      
5. Automating Backups for the Development Database  
- In SSMS, in the connected SQL Server instance, I right-clicked **SQL Server Agent** node and then **Start** and **Yes**. This was to enable features such as scheduling, automation, and management of various administrative tasks, jobs, and alerts within SQL Server.
- I then created SQL Server credentials in SSMS to access my storage account. This was done by right-clicking my server name and selecting **new query**, where I then executed an SQL command following this framework:
```SQL
CREATE CREDENTIAL [MyCredentialName]
WITH IDENTITY = '[My Azure Storage Account Name]',
SECRET = 'Access Key';
```  
- The Access Key was a primary access key associated with my storage account and was found by navigating to my storage account in my Azure Portal and under **Security + networking**, **Access keys**.  
![storage keys](https://github.com/5hivani0/azure-database-migration809/assets/149093767/326d57cf-3151-4c30-9c1e-b2fd6a4a9e34)
  
- The SQL credentials were then visible under **credentials** in the **security** node, with the name I provided in the credentials.  
![credentials visible](https://github.com/5hivani0/azure-database-migration809/assets/149093767/fe49b5e1-09cf-4622-b01f-d2887b83585e)
  
- Under the **Management** node, I then right-clicked **Maintenance Plans** and selected **Maintenance Plan Wizard**.
- I then created a maintenance plan that automated regular weekly full backups of my development database to my Azure Blob storage using the credentials I created and then selecting my container. After this, I then kept all other settings as default and clicked **Finish** to create my maintenance plan.  
![maintenance weekly](https://github.com/5hivani0/azure-database-migration809/assets/149093767/f43abb56-e1d3-438f-b7a7-55d9773e2e39)
