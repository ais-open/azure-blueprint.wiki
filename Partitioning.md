#### NIST Controls
SC-2, SC-3, SC-7 (13), SC-7 (21)

## Implementation and Configuration

This Azure Blueprint Solution deploys resources in an architecture with a separate web subnet, database subnet, Active Directory subnet, and management subnet inside of a virtual network. Subnets are logically separated by network security group rules applied to the individual subnets to restrict traffic between subnets to only that necessary for system and management functionality.

See the configuration for [Network Security Groups](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/virtualNetworkNSG.json) deployed with this solution.

Organizations can configure Network Security groups by editing the file above using [this documentation](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-networks-nsg) as a guide.

This solution deploys:
- 1 NSG for Application Gateway (LBNSG)
- 1 NSG for JumpBox (MGTNSG)
- 1 NSG for Primary and Backup Domain Controllers (ADNSG)
- 1 NSG for SQL Servers and File Share Witness (SQLNSG)
- 1 NSG for Web Tier (WEBNSG)


## Compliance Documentation
**SC-2: The information system separates user functionality (including user interface services) from information system management functionality. Information system management functionality includes, for example, functions necessary to administer databases, network components, workstations, or servers, and typically requires privileged user access.**

This Azure Blueprint Solution separates user functionality from system management functionality through enforcement of logical access controls and system architecture. User functionality is limited to customer-deployed web application interfaces through an Application Gateway. Interfaces for system management functionality are separate from user interfaces. All management connectivity is through a secure bastion host (jumpbox) located in a management subnet with network security group rules to limit traffic from outside the virtual network. See the configuration for [Network Security Groups](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/virtualNetworkNSG.json) deployed with this solution.

**SC-3: The information system isolates security functions from nonsecurity functions.** 

This Azure Blueprint Solution deploys resources in an architecture with a separate management subnet for customer deployment of information security tools and support components. Subnets are logically separated by network security group rules.

**SC-7 (13): The organization isolates [Assignment: organization-defined information security tools, mechanisms, and support components] from other internal information system components by implementing physically separate subnetworks with managed interfaces to other components of the system.**

This Azure Blueprint Solution deploys resources in an architecture with a separate management subnet for customer deployment of information security tools and support components. Subnets are logically separated by network security group rules.

**SC-7 (21): The organization employs boundary protection mechanisms to separate organization-defined information system components supporting organization-defined missions and/or business functions.**

This Azure Blueprint Solution deploys resources in an architecture with a separate web subnet, database subnet, Active Directory subnet, and management subnet. Subnets are logically separated by network security group rules applied to the individual subnets to restrict traffic between subnets to only that necessary for system and management functionality. (Also see issue #31.)