## Overview ##  
The adoption of Microsoft Entra ID authentication for the Azure SQL Database and the creation of a read-only user are crucial for bolstering security and maintaining data integrity within the production environment. By configuring Microsoft Entra ID, the system integrates a trusted identity provider, offering a more secure and manageable authentication mechanism. Designating an admin with privileged permissions ensures controlled user management and access, enhancing overall security measures. The creation of a read-only user is imperative for safeguarding the accuracy and consistency of critical data. Restricting access to read-only privileges minimises the risk of unintended data modifications, a key consideration in environments where data integrity is paramount. This approach allows team members to derive necessary insights without compromising the stability and reliability of the production environment. Fine-grained access control, as validated through verification processes, ensures that users can only perform tasks for which they have explicit permissions, reinforcing the importance of robust security measures in maintaining a trustworthy and resilient database infrastructure.  

## Steps Taken ##  
  
1. Configuring Microsoft Entra ID for Azure SQL Database
- I enabled Microsoft Entra ID authentication by going to my SQL Server hosting my Azure SQL production database and under **Security**, I clicked **Microsoft Entra**.
- I then clicked **Set admin** and designated myself as the Microsoft Entra admin with privileged permissions for user management and access control
- I then tested my ability to connect to the production database using my Microsoft Entra credentials in Azure Data Studio.  
  
2. Creating a Read-Only User
- I created a new user in Microsoft Entra ID.     
- After connecting to the production database using my Microsoft Entra Admin credentials, I assigned the `db_datareader` role to the new user I created, so that they are granted read-only privileges.
- This was done by executing the the following query template, filled with the necessary information:  
```SQL
CREATE USER [DB_Reader_Username@mydomain.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [DB_Reader_Username@ymydomain.com];
```  
- Verified the assigned role given to the user by reconnecting to the production database using Azure Data Studio and the new read-only user credentials, to then test that the user can only perform tasks that they have been permitted to do.  
- For example the read-only user being able to execute the following query:  
```SQL
SELECT TOP (1000)
FROM Production;
```  
- But being unable to execute queries that modify the data, such as the following query:
```SQL
DELETE TOP (1)
FROM Production;
```  
