#### NIST Control(s): 
AC-4

# Implementation and Configuration
This Azure Blueprint solution uses a combination of Network Security Groups and Application Gateway in Web Application Firewall Mode to enforce information flow throughout the architecture.  The following WAF rules and Network configuration is setup:
#### WAF - Application Gateway

+ **WAF**:The solution locks down all subnets with a top-level DenyAll with a weight of 100 by default
+ **WAF**:Deploys Application Gateway with WAF turned on in prevention mode with OWASP rulest 3.0
+ **WAF**:Deploys Application Gateway with WAF turned on to accept incloning requests only on SSL/TLS on Port 443
+ **WAF**:Configures Backend Pools for the Application Gateway to communicate only on Ports 80 and 443 for the ASE ILB IP addresses

#### Network

+ **Azure VNET**: Provisioned with separate subnet for each individual tier
+ **Azure VNET**: Each Subnet is tightly locked down with Network Security Groups (NSG) to only allow traffic from SSL.TLS endpoints from its corresponding tier
+ **Azure VNET**: All Network Security Group Inbound and Outbound rules are protocol and port speficic
+ **Azure VNET**: All default traffic routing within the VNET (between subnets) is blocked by NSG's unless expicitly defined in the inbound or outbound security rules for each subnet
# Compliance Documentation
**AC-4: The information system enforces approved authorizations for controlling the flow of information within the system and between interconnected systems based on [Assignment: organization-defined information flow control policies]. Information flow control regulates where information is allowed to travel within an information system and between information systems (as opposed to who is allowed to access the information) and without explicit regard to subsequent accesses to that information. Flow control restrictions include, for example, blocking outside traffic that claims to be from within the organization, restricting web requests to the Internet that are not from the internal web proxy server. Enforcement occurs, for example, in boundary protection devices (e.g., gateways, routers, guards, encrypted tunnels, firewalls) that employ rule sets or establish configuration settings that restrict information system services, provide a packet-filtering capability based on header information, or message-filtering capability based on message content (e.g., implementing key word searches or using document characteristics).**

This Azure Blueprint Solution enforces information flow restrictions through the deployment and application of the Azure Application Gateway and its Web Application Firewall (WAF) mode.  See the configuration for WAF and Network Security Groups above.