## Overview ##  
The implementation of geo-replication for the Azure SQL Database, coupled with thorough testing of failover and failback mechanisms, was driven by the need to enhance the resilience and availability of the production environment. By setting up a synchronized replica in a secondary region, the strategy aimed to ensure data redundancy and continuity in the face of unforeseen disruptions or regional outages. The subsequent testing of failover mechanisms provided valuable insights into the system's responsiveness, validating its ability to maintain continuous data availability and minimize downtime during planned or unplanned events. The benefits of these measures lie in the increased reliability of the production environment, offering a robust failover strategy that safeguards against potential disruptions and maintains data integrity through seamless transitions between regions. This proactive approach ensures business continuity and mitigates the impact of unforeseen events on critical operations.  
  
## Steps Taken ##  
1. Setting up Geo-replication for the Azure SQL Database
- I first selected the database I wanted to replicate (Production-database-restored) through my **Azure SQL Database** dashboard.
- I then clicked on **Replicas** under **Data Management** and clicked **Create replica**.
- I then clicked **Create new** under **Server** to create a new server located in (US) EAST US, which became the secondary region where the database will be replicated. 
- I then provisioned the SQL log-in credentials for my new replication server for SQL authentication.  
![replication server](https://github.com/5hivani0/azure-database-migration809/assets/149093767/34d4c183-11a8-41b2-94a3-d96bea86139e)
  
- Then I selected **Review + create** and then **Create** to initiate the replication process.  
    
2. Testing Failover and Failback
- I navigated to the SQL server associated with my primary database, then selected **Failover groups** under **Data management** and selected **Add group** to create a new failover group.
- I then selected my secondary server which I had just created, and left the rest of the setting as default and clicked **Create**.  
![failover group](https://github.com/5hivani0/azure-database-migration809/assets/149093767/e8630afe-b584-419c-b9eb-0484bc19cd9d)
  
- Then I navigated to my **Azure SQL Server** where my secondary/ replication database resides, and accessed my failover group page.
- To initiate a planned failover (without data loss), I clicked the **Failover** button from the task pane to fail over my failover group containing my database and then clicked **Yes**.   
![failover map](https://github.com/5hivani0/azure-database-migration809/assets/149093767/caa7548b-5723-43e8-9f5b-2691c9acd0a9)
  
- Verified the failover had been successful, that the primary and secondary roles of my two servers had swapped and the database had been transferred over with no issues.  
![switch failover](https://github.com/5hivani0/azure-database-migration809/assets/149093767/5dc6516e-c398-4404-a71a-bca3b96cb4a8)
  
- I then performed a tailback to the primary region, by selecting **Failover** again so that the servers are back to their original roles, and to demonstrate the cyclical nature of my failover strategy.