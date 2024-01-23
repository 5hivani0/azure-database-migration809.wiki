## Overview ##
Established a secure, well-configured, and fully-equipped production environment, providing a solid foundation for effective database management and ensuring the seamless handling of real-world scenarios.

## Steps Taken ##
1. Virtual Machine Creation  
A Windows Virtual Machine (VM) was created in its own dedicated resource group, ensuring isolation and optimal resource allocation for the production environment.
    - On the Azure portal, I went to Virtual machine and clicked **Create** to start the process.
    - I selected the subscription I was using and chose to create a new resource group for my VM.
    - I then named the VM as my production VM, selected the nearest region, chose my operating system and size.
    - As I was using a Windows VM, I chose to go with Password-based authentication, and created credentials for that.
  
2. Network Configuration
Network configurations were carefully set up to guarantee secure communication, with a specific focus on enabling the Remote Desktop Protocol (RDP) for secure remote connections.
    - Ensured that the RDP port (port 3389) is allowed in the NSG inbound rules for the VM.
<img width="792" alt="WindowsInboundRules" src="https://github.com/5hivani0/azure-database-migration809/assets/149093767/dd0cbf00-76b7-4e3b-87dd-996c80a9f2d8">  
  
Then ticked **I confirm I have an eligible Windows 10/11 license with multi-tenant hosting rights** and clicked the **Review + create** button. Once validation was completed, I clicked **Create**  
  
3. Remote Connection  
Initiated a remote connection to the VM using [Microsoft Remote Desktop](https://apps.microsoft.com/detail/9WZDNCRFJ3PS?hl=en-US&gl=US) , ensuring seamless and secure access to the production environment.
    - Once VM was created, on the resource page, under the **Connect** panel for **RDP** connection, I downloaded the RDP File to my local machine, which I then opened using Microsoft Remote Desktop, using the credentials I had made previously.
  
4. SQL Server and SSMS Installation
    - To establish the database server, [SQL Server](https://www.microsoft.com/en-gb/sql-server/sql-server-downloads) was installed on the VM, providing the foundation for storing and managing data. Additionally, [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) was installed, serving as a crucial tool for efficient database administration. These installations are fundamental for database management, allowing users to perform various tasks related to database creation, modification, and optimization.
    - I launched SSMS, and when prompted with the **Connect to server** window, I ensured it would connect to my production environment and filled out the necessary credentials for my VM that was needed for Windows Authentication.
    - Then clicked **Connect** to initiate the connection to the SQL Server instance.
  
5. AdventureWorks Database Restoration
To populate the database server with sample data, the AdventureWorks database restoration process was executed. This involved obtaining a backup file of the [AdventureWorks database](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) and restoring it on the production server.
    - I first downloaded the file locally on my VM, and saved it to `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup`
    - Then in my SSMS which is already connected to my SQ Server instance, I clicked on the **Databases** node in the Object Explorer, and then choose **Restore Database**
    - In the **Restore Database** window, I chose **Device** and clicked on `...`  to then select the file I previously downloaded.
    - Then clicked the **Add** button and selected full backup, then clicked **OK** to perform the restoration.
    - Once restoration has completed, I was met with the message: **Database restored successfully** and the database is available to view.  
  
The AdventureWorks database serves as a valuable sample database, simulating the operations of a fictional manufacturing company. This step aids in testing and development, ensuring that the database environment is both functional and capable of handling real-world scenarios. Overall, these steps were undertaken to establish a secure, well-configured, and fully equipped production environment for effective database management.