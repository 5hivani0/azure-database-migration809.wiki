1. SQL Database Setup
    - Set up an SQL Database within a designated resource group on a specified server, optimizing database organisation and management.
2. Configuring SQL Firewall Rules
    - Added a firewall rule for SQL Server with the VM's IP address as the start and end IP addresses.
    - Ensured that the VM can securely connect to the SQL Server.
3. Azure Data Studio Installation
    - Set up Azure Data Studio on the production Windows VM.
    - Established a connection to the existing on-premise database using Azure Data Studio.
    - Established a connection to the newly created Azure SQL Database.
4. Installing SQL Server Schema Compare Extension
    - Installed the SQL Server Schema Compare extension within Azure Data Studio.
    - Utilised this extension to compare and migrate the schema from the on-premise database to the Azure SQL Database.
5. Installing Azure SQL Migration Extension
    - Installed the Azure SQL Migration extension within Azure Data Studio.
    - Utilised this extension to facilitate the migration of data from the on-premise database to the Azure SQL Database.
6. Database Migration Validation
    - Confirmed the success of the migration process through comprehensive validation.
    - Thoroughly inspected the migrated database, including data, schema, and configurations, to ensure a successful migration that adheres to principles of data integrity.