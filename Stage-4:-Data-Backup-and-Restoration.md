## Overview ##  
The implemented strategy aimed to establish a resilient backup and recovery framework, ensuring the protection of critical production data and facilitating seamless development processes. By generating and storing backups in a secure Blob storage account, the approach minimizes the risk of data loss and system failures. The creation of a dedicated development environment further safeguards the production system, allowing for controlled testing and experimentation. Automation of backups to Azure Blob storage enhances efficiency and adheres to best practices, simplifying recovery processes while preserving the integrity of vital production data. Overall, the strategy prioritizes data security, redundancy, and streamlined development workflows.  
  
## Steps Taken ##  
  
1. Backup the On-Premise Database
    - In SMSS, I right-clicked my database and selected **Tasks** then **Back Up**.
    - In the **Back Up Database** dialog, I chose to save a full backup of my database in the default location: `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\`, ensuring data preservation.
    - I then clicked **OK** and received a message to say the backup had been successful.  
  
2. Creating Blob Storage  
- A Blob storage account and container will serve as a secure online repository for my database backups, adding an extra layer of protection against potential data loss.    
    - In my Azure portal, I searched for **Storage accounts** under **Services**  and then clicked the **Create** button.
    - In the **Create storage account** page, I configured the subscription, resource group, storage account name and region settings.
    - I then clicked **Review + create** to validate my configuration before clicking **Create**.
    - On the **Storage Account Overview** page, I then clicked on **Containers** and then **+ Container**, where I then configured appropriate container settings, such as a unique name and access level before clicking **Create**.      
  
3. Uploading Backup to Blob Storage  
- I enhanced the backup strategy by storing a copy in an independent location. This redundancy ensures that a recent backup is readily available, mitigating risks associated with data loss or system failures.  
    - I went to my newly created container and clicked **Upload** and clicked on **Browse for files** button where I then navigated to where my backup file had been stored, selected it and then clicked **Upload**. 
    - Once complete, the file was visibly listed on my container page. 
  
4. Restoring the Database on the Development Environment
- To create a safe and controlled development environment for testing, development, and experimentation, I set up a development VM, following a similar process to how I created my production VM in Stage 2. This safeguards the production environment, ensuring its uninterrupted functionality and preserving the data integrity of critical production data.
    - On the development VM, I installed SQL Server and SSMS to provide the necessary database infrastructure for testing purposes. 
    - The backup file stored in the Blob storage container was downloaded and used to restore the database on the development VM, following similar steps to how I previously restored the database on my production VM in Stage 2.    
  
5. Automating Backups for the Development Database  
- This automation ensures consistent protection for evolving work, simplifies recovery of the development environment if needed, and adheres to best practices in data management.  
    - In SSMS, in the connected SQL Server instance, I right clicked **SQL Server Agent** node and then **Start** and **Yes**. This was to enable features such as scheduling, automation, and management of various administrative tasks, jobs, and alerts within SQL Server.
    - I then created SQL Server credentials in SSMS to access my storage account. This was done by right-clicking my server name and selecting new query, where I then executed the a T-SQL command following this framework:
```SQL
CREATE CREDENTIAL [MyCredentialName]
WITH IDENTITY = '[My Azure Storage Account Name]',
SECRET = 'Access Key';
```  
- The Access Key was a primary access key associated with my storage account, and was found by navigating to my storage account in my Azure Portal and found under **Security + networking**, **Access keys**.
    - The SQL credential were then visible under **credentials** in the *security** node, with the name I provided in the credentials.
    - Under the **Management** node, I then right-clicked **Maintenance Plans** and selected **Maintenance Plan Wizard**.
    - I then created a maintenance plan that automated regular weekly full backups of my development database to my Azure Blob storage using the credentials I created and then selecting my container. After this, I then kept all other settings as default and clicked **Finish** to create my maintenance plan.