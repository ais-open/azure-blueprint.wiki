This Azure Blueprint solution automatically deploys a multi-tier web application architecture with pre-configured security controls to help customers achieve compliance with FedRAMP requirements. The solution consists of Azure Resource Manager (ARM) templates and PowerShell scripts that guide resource deployment and configuration. An accompanying Blueprint compliance matrix is provided, showing security control inheritance from Azure and where deployed resources and configurations align with NIST SP 800-53 security controls, thereby enabling organizations to fast-track compliance obligations.

## Architecture

This solution deploys a notional architecture for a web application with a database backend. The architecture includes a web tier, data tier, Active Directory infrastructure, application gateway and load balancer. Virtual machines deployed to the web and data tiers are configured in an availability set and SQL Servers are configured in an Always On availability group for high availability. A management jumpbox (bastion host) provides a secure connection for administrators to access deployed resources.

![alt text](https://github.com/AppliedIS/azure-blueprint/blob/master/docs/n-tier-diagram.png?raw=true "Azure Blueprint FedRAMP three-tier web-based application compliance architecture")

The architecture includes the following Azure products:
* **Virtual Machines**
	- (1) Management/Bastion (Windows Server 2016 Datacenter)
	- (2) Active Directory Domain Controller (Windows Server 2016 Datacenter)
	- (2) SQL Server Cluster Node (Windows Server 2012 R2)
	- (1) SQL Server Witness (Windows Server 2016 Datacenter)
	- (2) Web/IIS (Windows Server 2016 Datacenter)
* **AvailabilitySets**
	- (1) Active Directory Domain Controllers
	- (1) SQL Cluster Nodes and Witness
* **Virtual Network**
	- (1) /16 VNet
	- (5) /24 Subnets
	- DNS Settings are set to both Domain Controllers
* **Load Balancer**
	- (1) SQL Loadbalancer
* **Application Gateway**
	- (1) WAF Application Gateway
	-- Enabled
	-- Firewall Mode: Prevention
	-- Rule set: OWASP 3.0
	-- Listener: Port 443
* **Storage**
* **Backup**
* **Key Vault**
	- (1) keyVault
	-- (3) Access Policies (user, AADServicePrincipal, BackupFairFax)
	-- (7) Secrets (aadClientID, aadClientSecret, adminPassword, azurePassword, azureUserName, keyEncryptionKeyURL, sqlServerServiceAccountPassword)
* **Azure Active Directory**
* **Azure Resource Manager**
* **Application Insights**
* **Log Analytics**
* **Automation**
	- (1) Automation Account
* **Scheduler**
* **Operations Management Suite**
	- (1) OMS Workspace

# NIST Controls Covered
In alphabetical order here are the different areas addressed in this solution and the related NIST controls covered.

## Account Management Principals
**NIST Controls:** AC-2 (3), AC-7.a, AC-7.b, AC-8.a, AC-8.b, AC-10, AC-11.a, AC-11.b, AC-11 (1), AC-12, AC-12 (1).a, AC-12 (1).b, IA-4.e
## Alternate Processing Site
**NIST Controls:** CP-7.a, CP-7.b, CP-7.c, CP-7 (1), CP-7 (3)
## Anti Malware
**NIST Controls:** SI-3.a, SI-3.b, SI-3.c, SI-3 (1), SI-3 (2), SI-3 (7)
## Application Configuration (e.g. SQL Server)
**NIST Controls:** CM-6.b, CM-7.a, CM-7.b, SC-28 (1)
## Audit Protection Against Altering Records and Purging
**NIST Controls:** AU-9, AU-9 (3)
## Auditing System Failure
**NIST Controls:** AU-5.a, AU-5.b, AU-5 (2)
## Backup
**NIST Controls:** CP-9.a, CP-9.b, CP-9.d, CP-9 (5)
## Boundary Protection
**NIST Controls:** AC-17 (3), SC-5, SC-7.a, SC-7.b, SC-7.c, SC-7 (3), SC-7 (5), SC-7 (11), SC-7 (12)
## Communication Protection
**NIST Controls:** AC-17 (2), SC-8, SC-8 (1), SC-23, SC-23 (1), SC-23 (3)
## Establish User Account Types
**NIST Controls:** AC-2.a
## ExpressRoute (premium v2 feature)
**NIST Controls:** AC-17 (3), SC-7 (3)
## Information at Rest
**NIST Controls:** SC-28, SC-28 (1)
## Information Flow Enforcement
**NIST Controls:** AC-4
## Information Flow Enforcement
**NIST Controls:**