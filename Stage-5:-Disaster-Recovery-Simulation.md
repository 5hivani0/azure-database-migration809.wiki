## Overview ##  
The simulation and recovery process were crucial for testing and validating the resilience of the production environment against potential data loss scenarios. By intentionally mimicking data corruption in the Production table, and the subsequent restoration from an Azure SQL Database Backup, created just prior to the simulated corruption, showcased the effectiveness of the recovery strategy in mitigating data loss. This exercise not only confirmed the reliability of the backup and restoration mechanisms but also underscored the importance of timely and comprehensive data recovery protocols. The ability to swiftly restore a database to a pre-corruption state ensures the continuity of critical information and minimizes potential disruptions in the production environment, highlighting the significance of proactive testing and robust recovery procedures in safeguarding data integrity.

## Steps Taken ##  
  
1. Mimicing Data Loss in the Production Environment  
- To mimic data corruption, in Data Studio, I simulated data corruption of the Production table in the database. I did this by creating and executing the following query: 
```SQL
UPDATE TOP(100) Production.ProductDescription
SET [Description] = 'n/a';
```  
- This query updated the top 100 rows of the ProductionDescription column with the value 'n/a'.  
- After running the simulation, I verified the data corruption was present in the Production table by running the following query:  
```SQL
SELECT *
FROM Production.ProductDescription;
```  
- This query allowed me to view the view the ProductionDescription column in the Production table, to see if the top 100 rows have indeed been changed.
- I ran the data corruption simulation at 10:59:24 AM on 21/12/2023.  
  
2. Restoring the Database from the Azure SQL Database Backup
- In the Azure portal, on my **Azure SQL Database** dashboard, I clicked **Restore** on the SQL Database Backup to create a restored version of the database, with a selected **Restore point** time of 09:00:00 AM on 21/12/2023, roughly 2 hours before the corruption was made. This version was saved by the name of production-database-restored.
- Through the connection on Azure Data Studio, I confirmed this restored database deployment had been successful, using the same query mentioned previously to view the ProductionDescription column in the Production table.
- I then deleted the previous database containing the simulated corruption through the Azure portal. This action effectively replaced the corrupted database with the newly restored version, named 'production-database-restored,' ensuring that the production database was reverted to a state where all critical information was intact.