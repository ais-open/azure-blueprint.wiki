#### NIST Controls
IA-5.b, IA-5.e, IA-5 (1).a, IA-5 (1).b, IA-5 (1).c, IA-5 (1).d, IA-5 (1).e, IA-5 (1).f, IA-5 (4), IA-5 (7)

## Implementation and Configuration
Password Restriction controls are met by applying a domain Group Policy that is applied to every computer in the domain. 

The domain Group Policy is applied by a PowerShell script deployed through a Windows Azure Custom Script Extension. The script can be found [here](https://github.com/AppliedIS/azure-blueprint/blob/master/postdeploy/setPasswordPolicy.ps1). This provides a set of restrictions for any profiles created after deployment.

Validation is done for admin account creation through an PowerShell script that can be found [here](https://github.com/AppliedIS/azure-blueprint/blob/master/predeploy/Orchestration_InitialSetup.ps1).

### Group Domain Policy
- Configurations to the Group Domain Policy must be made in [setPasswordPolicy.ps1](https://github.com/AppliedIS/azure-blueprint/blob/master/postdeploy/setPasswordPolicy.ps1)).

Restrictions applied:
- Minimum lifetime (1 day)
- Maximum lifetime (60 days)
- Complexity (14 char. length, at least one of each: upper case, lower case, number, special char.)
- Reuse restrictions (24 generations)
- Storage/transmission encryption
- Strong initial password
- Password strength enforcement
- [RDP connection encryption (high)](https://technet.microsoft.com/en-us/library/ff458357.aspx)

### Initial Admin Account
- Configurations to initial admin account password restrictions can be made in [checkPassword.ps1](https://github.com/AppliedIS/azure-blueprint/blob/master/checkPassword.ps1).

\* Password change entropy is not applied

### Initial admin user accounts.
- Complexity (14 char. length, at least one of each: upper case, lower case, number, special char.)
- No blank passwords
- No spaces

## Compliance Documentation

**A-5.b: The organization manages information system authenticators by establishing initial authenticator content for authenticators defined by the organization (i.e., initial passwords must meet all complexity requirements).**

All initial authenticator content for accounts created by this Azure Blueprint Solution meet the requirements stated in IA-5 (1).

**IA-5.e: The organization manages information system authenticators by changing default content of authenticators prior to information system installation.**

All authenticators for components of this Azure Blueprint Solution have been changed from their defaults. Authenticators are customer-specified during deployment of this solution.

**IA-5 (1).a: The information system, for password-based authentication, enforces minimum password complexity of case sensitive, minimum of 14 characters, and at least one 1 each of upper-case letters, lower-case letters, numbers, and special characters.**

A group policy object (GPO) is applied to all Windows virtual machines deployed by this Azure Blueprint Solution. The group policy object is customized to enforce password complexity requirements for local accounts and AD accounts.

**IA-5 (1).b: The information system, for password-based authentication, enforces at least the following number of changed characters when new passwords are created: [Assignment: at least 50%].**
 
*Change entropy is not supported. *

**IA-5 (1).c: The information system, for password-based authentication, stores and transmits only cryptographically protected passwords.**

Azure Directory is used to ensure that all passwords are cryptographically protected while stored and transmitted. Passwords stored by Active Directory and locally on deployed Windows virtual machines are automatically hashed as part of built-in security functionality. All authentication sessions (e.g., RDP) protect authenticator content when transmitted.

**IA-5 (1).d: The information system, for password-based authentication, enforces password minimum and maximum lifetime restrictions of one-day minimum, sixty-day maximum.** 

A group policy object (GPO) is applied to all Windows virtual machines deployed by this Azure Blueprint Solution. The group policy object is customized to enforce restrictions on passwords that enforce minimum (1 day) and maximum (60 days) lifetime restrictions for local accounts and AD accounts.

**IA-5 (1).e: The information system, for password-based authentication, prohibits password reuse for 24 generations.**

A group policy object (GPO) is applied to all Windows virtual machines deployed by this Azure Blueprint Solution. The group policy object is customized to enforce restrictions on reuse conditions (24 passwords) for local accounts and AD accounts.

**IA-5 (1).f: The information system, for password-based authentication, allows the use of a temporary password for system logins with an immediate change to a permanent password.**
 
This solution does not implement the use of temporary passwords.  Although Active Directory does allow the administrator to enforce the user to change password on next logon when updating/creating passwords for the user.

**IA-5 (4): The organization employs automated tools to determine if password authenticators are sufficiently strong to satisfy organization-defined requirements. This control enhancement focuses on the creation of strong passwords and the characteristics of such passwords (e.g., complexity) prior to use.** 

User accounts deployed with this Azure Blueprint Solution include AD and local user accounts. Both of these provide mechanisms that force compliance with established password requirements in order to create an initial password and during password changes.

**IA-5 (7): The organization ensures that unencrypted static authenticators are not embedded in applications or access scripts or stored on function keys.**

There is no use of unencrypted static authenticators embedded in applications, access scripts, or function keys deployed by this Azure Blueprint Solution. Any script or application that uses an authenticator makes a call to an Azure Key Vault container prior to each use. Access to Azure Key Vault containers is audited, which allows detection of violations of this prohibition if a service account is used to access a system without a corresponding call to the Azure Key Vault container. (Also see issue #9.)