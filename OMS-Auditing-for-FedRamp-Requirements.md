#### NIST Controls
##### FedRamp Requirements
AC-2.g, AC-2 (1), AC-2 (4), AC-2 (7).b, AC-2 (12).a, AC-2 (12).b, AC-6 (9), AC-17 (1), AU-2.a, AU-2.d, AU-3, AU-12.a, AU-12.b, AU-12.c, CM-5 (1)

##### Audit Storage Capacity
AU-4, AU-4 (1), AU-5 (1), AU-11

##### Restrictions on audit configuration / tools (who can configure / view)
 AU-9, AU-9 (3)

##### Offload to Log Analytics
AU-6 (3), AU-6 (4), AU-7.a, AU-7.b, AU-7 (1), AU-9 (2), AU-11, AU-12 (1), SC-7.a

## Implementation and Configuration

See the deployment templates for [provisioning OMS](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/provisioningAutoAccOMSWorkspace.json) and the [OMS Monitoring Agent](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/provisioningOMSMonitoring.json).

OMS can be configured by the following properties:
- **omsWorkspaceRegion** - Azure region of new resource
- **serviceTier** - Free, Per-Node (default), or Standalone [read more...](https://azure.microsoft.com/en-us/pricing/details/log-analytics/?v=17.23h) 
- **dataRetention** - Auditing retention period. (Not supported; user must update this in OMS settings after deployment to 1 year. Default is 36)
- omsAutomationAccountName - name of new OMS Automation Account

Read more about [Federal Compliance with OMS](https://docs.microsoft.com/en-us/azure/azure-government/documentation-government-plan-compliance).

## Known Issues

- Auditing retention period must be set manually after deployment to 1 year. Automatic configuration through ARM template is unavailable. 

## Compliance Documentation

### FedRamp Requirements
**AC-2.g: The organization monitors the use of information system accounts.**  

This Azure Blueprint Solution implements the OMS Security and Audit Solution's Identity and Access Dashboard. This dashboard enables account managers to monitor access and use of events on all deployed resources. Read more [here](https://docs.microsoft.com/en-us/azure/operations-management-suite/oms-security-monitoring-resources).

**AC-2 (1): The organization employs automated mechanisms to support the management of information system accounts. The use of automated mechanisms can include, for example: using email or text messaging to automatically notify account managers when users are terminated or transferred; using the information system to monitor account usage, and using telephonic notification to report atypical system account usage.**

This solution employs mechanisms by leveraging an Azure Automation Account to automate manual processes and enforce configurations for virtual machines across information system accounts. The dashboard implemented as a part of this solution also enables account managers to monitor access attempts against deployed resources. This solution can be configured to send alerts when atypical activity is suspected or other predefined events occur.

**AC-2 (4); The information system automatically audits account creation, modification, enabling, disabling, and removal actions, and notifies organization-defined personnel or roles.**

This Azure Blueprint Solution implements the following system account types: Azure Active Directory users and OS-level users. Azure Active Directory account management actions generate an event in the Azure Activity Log, while OS-level account management actions generate an event in the system log -- these logs are sent to OMS.

**AC-2 (7).b: The organization monitors privileged role assignments.**

This Azure Blueprint Solution implements Azure Active Directory Privileged Identity Management. Privileged Identity Management enables account managers to manage, control, and monitor privileged access.

**Not yet available in Azure Gov*

**AC-2 (12).a: The organization monitors information system accounts for organization-defined atypical usage.**

This Azure Blueprint Solution implements the OMS Security and Audit Solution's Identity and Access Dashboard. This dashboard enables account managers to monitor access attempts against deployed resources.

**AC-2 (12).b: The organization reports atypical usage of information system accounts to organization-defined personnel or roles.**

This Azure Blueprint Solution implements the OMS Security and Audit Solution's Identity and Access Dashboard. This dashboard enable account managers to monitor access attempts against deployed resources. This solution can be configured to send alerts when atypical activity is suspected or other predefined events occur

**AC-6 (9): The information system audits the execution of privileged functions.**

This Azure Blueprint Solution implements Azure Active Directory Privileged Identity Management. Privileged Identity Management enables account managers to manage, control, and monitor privileged access.

**Not yet available in Azure Gov*

**AC-17 (1): The information system monitors and controls remote access methods.**

This Azure Blueprint Solution provides remote access to the information system through the Azure portal, through remote desktop connection via a jumpbox, and through a customer-implemented web application. Accesses through the Azure portal and remote desktop sessions are audited and can be monitored through OMS.

**AU-2.a: The organization determines that the information system is capable of auditing the following events: successful and unsuccessful account logon events, account management events, object access, policy change, privilege functions, process tracking, and system events. For web applications: all administrator activity, authentication checks, authorization checks, data deletions, data access, data changes, and permission changes.**

Audit capability for this Azure Blueprint Solution is provided by Microsoft’s Operation Management Suite (OMS) in conjunction with the Security and Audit and Log Analytics solutions.

**AU-2.d: The organization determines that the following organization-defined audited events (the subset of the auditable events defined in AU-2.a) along with the frequency of (or situation requiring) auditing for each identified event.**

Audit capability for this Azure Blueprint Solution is provided by Microsoft’s Operation Management Suite (OMS) in conjunction with the Security and Audit and Log Analytics solutions. OMS is capable of monitoring: successful and unsuccessful account logon events, account management events, object access, policy change, privilege functions, process tracking, and system events. For web applications: all administrator activity, authentication checks, authorization checks, data deletions, data access, data changes, and permission changes.


**AU-3: The information system generates audit records containing information that establishes what type of event occurred, when the event occurred, where the event occurred, the source of the event, the outcome of the event, and the identity of any individuals or subjects associated with the event.**

This is generally built-in capability. This Azure Blueprint Solution relies on built-in audit capabilities of Windows Server, SQL Database, and Azure. These audit solutions capture audit records with sufficient detail to satisfy the requirements of this control.

**AU-12.a: The information system provides audit record generation capability for the auditable events defined in AU-2 a.**

Microsoft’s Operation Management Suite (OMS) is used with the Security and Audit solution to collect the auditable events defined in AU-02 from information system components. OMS’s Security and Audit solution is used by organization-defined personnel to define which auditable events are collected from specific devices.

**AU-12.b: The information system allows organization-defined personnel to select which auditable events are to be audited by specific components of the information system.**

Microsoft’s Operation Management Suite (OMS) is used with the Security and Audit solution to collect the auditable events defined in AU-02 from information system components. OMS’s Security and Audit solution is used by organization-defined personnel to define which auditable events are collected from specific devices.

**AU-12.c: The information system generates audit records for the events defined in AU-2 d. with the content defined in AU-3.**

Microsoft’s Operation Management Suite (OMS) is used with the Security and Audit solution to collect the auditable events defined in AU-02 from information system components. OMS’s Security and Audit solution is used by organization-defined personnel to define which auditable events are collected from specific devices.

**CM-5 (1): The information system enforces access restrictions and supports auditing of the enforcement actions.**

Microsoft’s Operation Management Suite (OMS) is used with the Security and Audit solution and Active Directory to enforce logical access restrictions via security group memberships. Actions performed by these security groups are audited by OMS.

### Audit Storage Capacity
**AU-4: The organization allocates audit record storage capacity in accordance with organization-defined audit record storage requirements.** 

This control is related to AU-11, which requires audit records be retained for 1 year. This is accomplished by offloading audit data to OMS for that retention period. Local audit storage capacity is configured accordingly; OMS audit storage capacity can be configured to retain for a minimum of 1 year. (Also see issue #16.)

**AU-4 (1): The information system off-loads audit records at an organization-defined frequency onto a different system or media than the system being audited.**
 
This Azure Blueprint Solution forwards audit records to OMS (Also see issue #16.)

**AU-5 (1): The information system provides a warning to organization-defined personnel, roles, and/or locations within an organization-defined time period (real-time) when allocated audit record storage volume reaches an organization-defined percentage (90%) of repository maximum audit record storage capacity.** 

Microsoft’s Operation Management Suite (OMS) is used with the Security and Audit solution to alert organization defined personnel of audit processing failures. (Also see issue #16.)

**AU-11: The organization retains audit records for [Assignment: at least one year] to provide support for after-the-fact investigations of security incidents and to meet regulatory and organizational information retention requirements.**

This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. Once collected, the data retained for one year per Log Analytics configuration (Also see issue #16.)

### Restrictions on audit configuration / tools (who can configure / view)

**AU-9: The information system protects audit information and audit tools from unauthorized access, modification, and deletion.**

Managed access controls are used to protect audit information and tools from unauthorized access, modification, and deletion. Azure Active Directory enforces approved logical access to users using a layer approach of access authorizations and logical controls using Active Directory policies, and role-based group memberships. The ability to view audit information and use auditing tools is limited to users that require these permissions.(Also see issues #14, #19.)

**AU-9 (3): The information system implements cryptographic mechanisms to protect the integrity of audit information and audit tools.**

Logical access controls are used to protect audit information and tools within this Azure Blueprint Solution from unauthorized access, modification, and deletion. Azure Active Directory enforces approved logical access using Active Directory policies and role-based group memberships. The ability to view audit information and use auditing tools is limited to users that require these permissions. Azure Active Directory restricts the management of audit functionality to members of the appropriate security groups. Only personnel with a specific need to access the management of audit functionality are granted these permissions.

### Offload to Log Analytics

**AU-11: The organization retains audit records for [Assignment: at least one year] to provide support for after-the-fact investigations of security incidents and to meet regulatory and organizational information retention requirements.**
 
This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. Once collected, the data retained for one year per Log Analytics configuration (Also see issue #11).

**AU-12 (1): The information system compiles audit records from all network, data storage, and computing devices into a system-wide audit trail that is time-correlated to within an organization-defined level of tolerance for the relationship between time stamps of individual records in the audit trail. 

This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. Audit record time stamps are not altered, therefore the audit trail is time-correlated.

**SC-7.a: The information system monitors and controls communications at the external boundary of the system and at key internal boundaries within the system.**

This Azure Blueprint Solution deploys an Application Gateway, load balancer, and configures network security group rules to control commutations at external boundaries and between internal subnets. Application Gateway, load balancer, and network security group event and diagnostic logs are collected by OMS Log Analytics to allow customer monitoring. (Also see issue #31.)

**AU-9 (2): The information system backs up audit records at least weekly onto a physically different system or system component than the system or component being audited.**

This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository that is separate from the components being audited. Data is collected by OMS in near real-time.

**AU-7.b: The information system provides an audit reduction and report generation capability that does not alter the original content or time ordering of audit records.**

This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. The content and time ordering of audit records are not altered.

**AU-7 (1): The information system provides the capability to process audit records for events of interest based on organization-defined audit fields within audit records.**
 
This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. Once collected, the data is available for alerting, analysis, and export. Log Analytics includes a powerful query language to extract data stored in the repository.

**AU-7.a: The information system provides an audit reduction and report generation capability that supports on-demand audit review, analysis, and reporting requirements and after-the-fact investigations of security incidents.**

This Azure Blueprint Solution implements OMS Log Analytics. Log Analytics provides monitoring services for OMS by collecting data from managed resources into a central repository. Once collected, the data is available for alerting, analysis, and export.

**AU-6 (3): The organization analyzes and correlates audit records across different repositories to gain organization-wide situational awareness.**

This Azure Blueprint Solution implements OMS Log Analytics to centralize audit data across deployed resources, supporting organization-wide situational awareness.

**AU-6 (4): The information system provides the capability to centrally review and analyze audit records from multiple components within the system.**

This Azure Blueprint Solution implements OMS Log Analytics to centralize audit data across deployed resources, supporting centralized review, analysis, and reporting.

