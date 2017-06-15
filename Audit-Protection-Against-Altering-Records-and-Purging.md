#### NIST Controls
 AU-9, AU-9 (3)

## Implementation and Configuration

See the deployment templates for [provisioning OMS](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/provisioningAutoAccOMSWorkspace) and the [OMS Monitoring Agent](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/pprovisioningOMSMonitoring.json).

Also, read more about [Federal Compliance with OMS](https://docs.microsoft.com/en-us/azure/azure-government/documentation-government-plan-compliance).

## Compliance Documentation

**AU-9: The information system protects audit information and audit tools from unauthorized access, modification, and deletion.**

Managed access controls are used to protect audit information and tools from unauthorized access, modification, and deletion. Azure Active Directory enforces approved logical access to users using a layer approach of access authorizations and logical controls using Active Directory policies, and role-based group memberships. The ability to view audit information and use auditing tools is limited to users that require these permissions.(Also see issues #14, #19.)

Logical access controls are used to protect audit information and tools within this Azure Blueprint Solution from unauthorized access, modification, and deletion. Azure Active Directory enforces approved logical access using Active Directory policies and role-based group memberships. The ability to view audit information and use auditing tools is limited to users that require these permissions. Azure Active Directory restricts the management of audit functionality to members of the appropriate security groups. Only personnel with a specific need to access the management of audit functionality are granted these permissions.

**AU-9 (3): The information system implements cryptographic mechanisms to protect the integrity of audit information and audit tools.**

Logical access controls are used to protect audit information and tools within this Azure Blueprint Solution from unauthorized access, modification, and deletion. Azure Active Directory enforces approved logical access using Active Directory policies and role-based group memberships. The ability to view audit information and use auditing tools is limited to users that require these permissions. Azure Active Directory restricts the management of audit functionality to members of the appropriate security groups. Only personnel with a specific need to access the management of audit functionality are granted these permissions.
