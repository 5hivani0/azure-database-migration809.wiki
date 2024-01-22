1. Setting up Geo-replication for the Azure SQL Database
    - I set up geo-replication for my production Azure SQL Database by creating a synchronised replica of my primary database, with the creation of a replication server, with a location set to (US) East US, with SQL authentication.
2. Testing Failover and Failback
    - Carried out a planned failover to the secondary region to evaluate the availability and data consistency of the failover database.
    - This was to provide insight into the failover mechanisms and to assess that there will be continous data availability and minimised downtime in the case of unforeseen disruptions.
    - Verified the failover had been successful and the database had been transferred over with no issues.
    - Performed a tailback to the primary region to demonstrate the cyclical nature of my failover strategy.