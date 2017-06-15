#### NIST Controls
AC-17 (3), SC-7 (3)

## Implementation and Configuration

As part of this solution, users can only access machines inside a Virtual Network through an Application Gateway and a JumpBox VM. All other infrastructures except the Application Gateway and Bastion host/jumpbox are only accessible from within the Virtual Network for users with authorized access only.

## Compliance Documentation

**AC-17 (3): The information system routes all remote accesses through [Assignment: organization-defined number] managed network access control points.**

This Azure Blueprint Solution deploys two public IP addresses: one associated with the Application Gateway and one associated with the management bastion host / jumpbox. Remote access outside the VPN is only permitted to through these public IP's.

**SC-7 (3): The organization limits the number of external network connections to the information system.**

Resources deployed by this Azure Blueprint Solution deploys two public IP addresses: one associated with the Application Gateway; one associated with the management bastion host / jumpbox.


