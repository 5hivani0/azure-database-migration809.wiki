1. Mimicing Data Loss in the Production Environment
    - To mimic data loss, in Data Studio, I simulated data corruption of the Production table in the database by creating a query that updated the top 100 rows of the ProductionDescription column with the value 'n/a'.
    - After running the simulation, I verified the data corruption was present in the Production table.
    - I ran the data corruption simulation at 10:59:24 AM on 21/12/2023.
2. Restoring the Database from the Azure SQL Database Backup
    - In the Azure portal, I used restore on the SQL Database Backup to create a restored version of the database from the point in time of 09:00:00 AM on 21/12/2023, roughly 2 hours before the corruption was made. This version was saved by the name of production-database-restored.
    - Through the connection on Azure Data Studio, I verified this restored database deployment had been successful.
    - Through the Azure portal, I then deleted the previous database which contained the corruption, to make the restored database that contains all the critical information the new production database.