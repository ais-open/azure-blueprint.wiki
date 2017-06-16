#### NIST Controls
CP-7.a, CP-7.b, CP-7.c, CP-7 (1), CP-7 (3)

# Implementation and Configuration
Azure Site Recovery Services for Azure Government only works for On-Premise machines and not Azure VMs.  

To configure an alternate processing site configuration you will need to:
1. Deploy two identical solutions (from this repository) in two different regions. 
2. Deploy and configure a [Traffic Manager](https://docs.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview) to sit in front of the two application gateways provisioned in step 1.
3. Connect the two solutions with a [VNET to VNET connection resource](https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-vnet-vnet-resource-manager-portal).