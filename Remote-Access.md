#### NIST Controls
AC-17 (3), SC-7 (3)

## Implementation and Configuration

As part of the blueprint project design, there would be only two public IP addresses which are being specified. One linked to the Application Gateway and the other linked to Bastion host/jumpbox.

All other infrastructure except the Application Gateway and Bastion host/jumpbox should only be accessible from within the Virtual Network and for users with authorized access only.

You can view the script [here](https://raw.githubusercontent.com/AppliedIS/azure-blueprint/master/azuredeploy.json).

For verification post deployment, please do the below.

a) Login to the Azure portal where the blueprint main template is deployed. There should be only 2 public IP addresses as part of the Resource group

b) Verify that the Application Gateway and Bastion host/jumpbox are the ones which are linked to the public IP addresses.

c) Try to RDP into the Application Gateway and Bastion host/jumpbox from outside of Vnet. Connections should be established with valid credentials

d) Try to RDP to the other Web App VM's or SQL Server VMs using RDP from outside of Vnet. Connection should not be allowed

e) Try to RDP to Web App VM's or SQL Server VMs using RDP from inside of Vnet(Try RDP from inside of the Application gateway). Connections should be established with valid credentials



## Compliance Documentation

**AC-17 (3): The information system routes all remote accesses through [Assignment: organization-defined number] managed network access control points.**

Resources deployed by this Azure Blueprint Solution deploys two public IP addresses: one associated with the Application Gateway; one associated with the management bastion host / jumpbox. Remote access outside the VPN is only permitted to through these public IP's. <<Please add if needed>>

**SC-7 (3): The organization limits the number of external network connections to the information system.**

Resources deployed by this Azure Blueprint Solution deploys two public IP addresses: one associated with the Application Gateway; one associated with the management bastion host / jumpbox.


