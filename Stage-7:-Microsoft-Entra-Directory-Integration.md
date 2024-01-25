## Overview ##  
The adoption of Microsoft Entra ID authentication for the Azure SQL Database and the creation of a read-only user is crucial for bolstering security and maintaining data integrity within the production environment. By configuring Microsoft Entra ID, the system integrates a trusted identity provider, offering a more secure and manageable authentication mechanism. Designating an admin with privileged permissions ensures controlled user management and access, enhancing overall security measures. The creation of a read-only user is imperative for safeguarding the accuracy and consistency of critical data. Restricting access to read-only privileges minimises the risk of unintended data modifications, a key consideration in environments where data integrity is paramount. This approach allows team members to derive necessary insights without compromising the stability and reliability of the production environment. Fine-grained access control, as validated through verification processes, ensures that users can only perform tasks for which they have explicit permissions, reinforcing the importance of robust security measures in maintaining a trustworthy and resilient database infrastructure.  

## Steps Taken ##  
  
1. Configuring Microsoft Entra ID for Azure SQL Database
- I enabled Microsoft Entra ID authentication by going to my SQL Server hosting my Azure SQL production database and under **Security**, I clicked **Microsoft Entra**.
- I then clicked **Set admin** and designated myself as the Microsoft Entra admin with privileged permissions for user management and access control  
![microsoft entra](https://github.com/5hivani0/azure-database-migration809/assets/149093767/b073d202-0f1f-43aa-ac43-ffdabb55c293)
  
- I then tested my ability to connect to the production database using my Microsoft Entra credentials in Azure Data Studio.  
![connect using admin](https://github.com/5hivani0/azure-database-migration809/assets/149093767/283814b8-b822-4a6f-a53a-b85af608ab08)
  
  
2. Creating a Read-Only User
- I created a new user in Microsoft Entra ID.  
![db reader](https://github.com/5hivani0/azure-database-migration809/assets/149093767/c64f7a9f-ec43-47de-9fb9-6060f46af757)
     
- After connecting to the production database using my Microsoft Entra Admin credentials, I assigned the `db_datareader` role to the new user I created, so that they are granted read-only privileges.
- This was done by executing the following query:  
```SQL
CREATE USER [DB_Reader_Shivani@aicoreusers.onmicrosoft.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [DB_Reader_Shivani@aicoreusers.onmicrosoft.com];
```  
- Verified the assigned role given to the user by reconnecting to the production database using Azure Data Studio and the new read-only user credentials, to then test that the user can only perform tasks that they have been permitted to do.  
![db reader connect](https://github.com/5hivani0/azure-database-migration809/assets/149093767/31fd047b-df8f-4f3c-9ff3-8810ab388308)
  
- For example, the read-only user was able to execute the following query to read table data:  
![db reader read](https://github.com/5hivani0/azure-database-migration809/assets/149093767/f116014d-79d2-449a-a0a0-f1259abdf1c5)
  
- But was unable to execute queries that would modify the data, such as the following query:  
![dbreader denied modification](https://github.com/5hivani0/azure-database-migration809/assets/149093767/5290fc1a-3666-4679-9e5a-4cf877b7b8c4)

