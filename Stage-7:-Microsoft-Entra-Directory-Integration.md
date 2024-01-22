1. Configuring Microsoft Entra ID for Azure SQL Database
    - Enabled Microsoft Entra ID authentication for the SQL Server hosting my Azure SQL production database to integrate it as a trusted identity provider.
    - Designated myself as the Microsoft Entra admin with privileged permissions for user management and access control, ensuring the ability to connect to the production database using Microsoft Entra credentials in Azure Data Studio.
2. Creating a Read-Only User
    - Created a new user in Microsoft Entra ID.
    - After connecting to the production database using my Microsoft Entra Admin credentials, I assigned the db_datareader role to the new user I created, so that they are granted read-only privileges.
    - This is important as it is vital that the production environment remains accurate and consistent, and so restriciting access ensures other users, such as fellow team members, can still derive necessary insight without the risk of unintended data modification.
    - Verified the assigned role given to the user by reconnecting to the production database using Azure Data Studio and the new read-only user credentials, to then test that the user can only perform tasks that they have been permitted to do.