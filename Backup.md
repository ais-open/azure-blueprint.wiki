#### NIST Controls
CP-9.a, CP-9.b, CP-9.d, CP-9 (5)
## Implementation and Configuration
#### Recovery Services Vault
- **Name**: AZ-RCV-01
- **Protected Items**: All VMs
#### Backup Policy
- **Name**: CustomPolicy
- **Backup frequency**: Daily 7:00PM
- **Daily Retention**: 30 Days
- **Weekly Retention**: Sunday for 104 weeks
- **Monthly Retention**: Day based 1st of month for 36 months
- **Yearly Retention**: Day based 1st of January for 5 years
#### Encryption
- Implemented using the **Azure Disk Encryption Extension**
#### System Level Backup
- Implemented using protectedItem resource deployment and **CustomPolicy**
#### User Level Backup
- Implemented using **SQL VM IaaS Extension**
- **Enable**: true, 
- **RetentionPeriod**: 30 
- **EnableEncryption**: true, 
- **BackupScheduleType**: Manual, 
- **FullBackupFrequency**: Weekly, 
- **FullBackupStartTime**: 2, 
- **FullBackupWindowHours**: 2, 
- **LogBackupFrequency**: 60

## Compliance Documentation
**CP-9.a: The organization conducts backups of user-level information contained in the information system.**

This Azure Blueprint Solution deploys Azure Backup for all virtual machines. All deployed storage accounts within this Azure Blueprint Solution implement geo-redundant storage, ensuring six copies of all data are maintained on separate nodes across two data centers.

**CP-9.b: The organization conducts backups of system-level information contained in the information system.**

This Azure Blueprint Solution deploys Azure Backup for all virtual machines. All deployed storage accounts within this Azure Blueprint Solution implement geo-redundant storage, ensuring six copies of all data are maintained on separate nodes across two data centers.

**CP-9.d: The organization protects the confidentiality, integrity, and availability of backup information at storage locations.**

Confidentiality and integrity of all storage blobs deployed by this Azure Blueprint Solution are protected through the use of Azure SSE, which uses 256-bit AES encryption for all data-at-rest.

**CP-9 (5): The organization the organization transfers information system backup information to the alternate storage site at an organization-defined time period and transfer rate consistent with recovery time and recovery point objectives.**
 
All deployed storage accounts within this Azure Blueprint Solution, including those used for backup, implement geo-redundant storage, ensuring six copies of all data are maintained on separate nodes across two data centers.