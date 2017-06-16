#### NIST Controls
CM-5 (3), CM-6.a, CM-6.b, CM-6.d, CM-6 (1), CM-6 (2), CM-7.a, CM-7.b, SC-7 (12), SI-2.c

## Implementation and Configuration 

Baseline configurations for all machines are set through a combination of VM agents, Desired State Config (DSC) configurations, and Custom Script Extensions. 

The Update Management solution from Microsoft Operations Management Suite (OMS) also manages Windows update. The OMS Monitoring agent extension deployed to all Windows virtual machines and a scheduled scan is performed every 24 hours. Each virtual machine is directly connected to the OMS workspace and is configured as a Hybrid Runbook Worker to support the patching runbooks. Patching runbook preforms the Microsoft Update or Windows Server Update Services on all Windows virtual machines daily. 

The Microsoft Operations Management Suite (OMS)'s alerting feature create alerts based on the missing security or other updates.

## Compliance Documentation

**CM-5 (3): The information system prevents the installation of organization-defined software and firmware components without verification that the component has been digitally signed using a certificate that is recognized and approved by the organization. Software and firmware components prevented from installation unless signed with recognized and approved certificates include, for example, software and firmware version updates, patches, service packs, device drivers, and basic input output system (BIOS) updates. Digital signatures and organizational verification of such signatures, is a method of code authentication.**

A group policy object (GPO) is applied to all Windows virtual machines deployed by this Azure Blueprint Solution. The group policy object is using AppLocker to enforce whitelisting and limit software installation. The Update Management solution in OMS is used to manage windows update. BIOs is not accessible by end users. 

**CM-6.a: The organization establishes and documents configuration settings for information technology products employed within the information system using [Assignment: USGCB, CIS, or organizaiton-defined] that reflect the most restrictive mode consistent with operational requirements.**

This Azure Blueprint Solution deploys Azure Automation DSC and group policy object (GPO) to ensure machine configurations with the most restrictive mode consistent based on the operational requirements.
 
 NOTE: For consideration: https://docs.microsoft.com/en-us/windows/device-security/windows-security-baselines

**CM-6.b: The organization implements the configuration settings.**

This Azure Blueprint Solution deploys Azure Automation DSC. The automation DSC ensures machine configurations with the specific organization-defined configuration.

NOTE: For consideration: https://docs.microsoft.com/en-us/windows/device-security/windows-security-baselines (Also see issue #22.)

**CM-6.d: The organization monitors and controls changes to the configuration settings in accordance with organizational policies and procedures.**

This Azure Blueprint Solution deploys Azure Automation DSC. Automation DSC aligns machine configurations with a specific organization-defined configuration.

**CM-6 (1): The organization employs automated mechanisms to centrally manage, apply, and verify configuration settings for [Assignment: organization-defined information system components].**

This Azure Blueprint Solution deploys Azure Automation DSC. Automation DSC aligns machine configurations with a specific organization-defined configuration and continually monitors for changes.

**CM-6 (2): The organization employs [Assignment: organization-defined security safeguards] to respond to unauthorized changes to [Assignment: organization-defined configuration settings].**

[This Azure Blueprint Solution deploys Azure Automation DSC. Part of Azure's Operations Management Suite (OMS), Automation DSC can be configured to generate an alert or to remedy misconfigurations when detected.]

**CM-7.a: The organization configures the information system to provide only essential capabilities.**

[The resources deployed by this Azure Blueprint Solution are configured to provide the least functionality for their intended purpose.] NOTE: This requirement extends beyond operating systems; should I create a separate issue to track? (Also see issue #22.)

**CM-7.b: The organization prohibits or restricts the use of the following functions, ports, protocols, and/or services: [Assignment: organization-defined prohibited or restricted functions, ports, protocols, and/or services].**

The resources deployed by this Azure Blueprint Solution are configured to restrict the use of functions, ports, protocols, and services to provide only the functionality intended. Azure Application Gateway and network security groups are deployed to restrict the use of ports and protocols to only those necessary. The WAF component of the Application Gateway is configured to only accept HTTPS/TLS.

Ports are allowed:
* Dynamic Ports Range: 49152-65535
* TCP Ports: 443,80,445,25,3389,53,636,3286,3269,88,135,5722,123,464
* UDP Ports: 389,88,123,464,138,9389,67,2535,137,139

Port denied by default

NOTE: This requirement extends beyond operating systems (also see above). (Also see issue #22.)

**SC-7 (12): The organization implements [Assignment: organization-defined host-based boundary protection mechanisms] at [Assignment: organization-defined information system components].**

Virtual machines deployed by this Azure Blueprint Solution are configured with a host-based firewall enabled. Network security group (NSG) contains a list of security rules that allow or deny network traffic to resources connected to Azure Virtual Networks. Individual network interfaces (NIC) attached to each virtual machines. 

 (Also see issue #31.)

**SI-2.c: The organization installs security-relevant software and firmware updates within [Assignment: 30 days] of the release of the updates.**

Windows virtual machines deployed by this Azure Blueprint Solution are configured by default to receive automatic updates from Windows Update Service. This solution also deploys the OMS Automation & Control solution through which Update Deployments can be created to deploy patches to Windows servers when needed. (Also see issue #23.)
