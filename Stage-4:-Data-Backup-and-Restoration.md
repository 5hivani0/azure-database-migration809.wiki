1. Backup the On-Premise Database
    - Generated a full backup of the production database on my production VM.
2. Creating Blob Storage
    - Configured a Blob storage account and container to serve as a secure online repository for my database backups.
3. Uploading Backup to Blob Storage
    - Uploaded the previously created backup file to my Blob storage container, to provide an extra layer of backup protection
4. Restoring the Database on the Development Environment
    - Created a development VM for the purpose of testing, developing, and experimenting. This safeguards the production environment, ensuring its uninterrupted functionality and preserving the data integrity of critical production data.
    - Installed SQL Server and SSMS to provide necessary database infrastructure.
    - Downloaded the backup file stored previously in my Blob storage container.
    - Restored the database on my development VM.
5. Automating Backups for the Development Database
    - Created credentials to access my storage account from SSMS.
    - Created a maintenance plan in SSMS that automated regular weekly backups of my development database to my Azure Blob storage, ensuring consistent protection for my evolving work and simplifying recovery of my development environment if needed.