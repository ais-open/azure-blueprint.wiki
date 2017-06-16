#### NIST Controls
CP-6.a, CP-6.b, CP-6 (1), CP-6 (2)

## Implementation and Configuration

This Azure Blueprint project ensures storage redundancy by enabling the geo-redundant storage (GRS) on all the storage accounts deployed as part of the infrastructure.

This is achieved by using Standard_GRS storage types for all storage accounts. Storage account types for all storage accounts can be configured by editing the default values for storage account types in the parameters section of [azuredeploy.json](https://github.com/AppliedIS/azure-blueprint/blob/master/azuredeploy.json)

To verify if the Storage account is geo-redundant:

1) Login to the Azure Portal

2) Goto the Storage Account

3)  In the storage dashboard, verify that the **Replication** is set to 'Geo-redundant storage (GRS)'


## Compliance Documentation

**CP-6.a: The organization establishes an alternate storage site including necessary agreements to permit the storage and retrieval of information system backup information**

All storage accounts deployed by this Azure Blueprint Solution are replicated to ensure high availability using geo-redundant storage (GRS). GRS ensures that data is replicated to a secondary region.

**CP-6.b: The organization ensures that the alternate storage site provides information security safeguards equivalent to that of the primary site.**

All storage accounts deployed by this Azure Blueprint Solution are replicated to ensure high availability using geo-redundant storage (GRS). Physical security controls are implemented uniformly across Azure datacenters.

**CP-6 (1): The organization identifies an alternate storage site that is separated from the primary storage site to reduce susceptibility to the same threats.**

All storage accounts deployed by this Azure Blueprint Solution are replicated to ensure high availability using geo-redundant storage (GRS). GRS ensures that data is replicated to a secondary region. Primary and secondary regions are paired to ensure necessary distance between datacenters to ensure availability in the event of an area-wide outage or disaster.

**CP-6 (2): The organization configures the alternate storage site to facilitate recovery operations in accordance with recovery time and recovery point objectives.**

All storage accounts deployed by this Azure Blueprint Solution are replicated to ensure high availability using geo-redundant storage (GRS). GRS ensures that data is replicated to a secondary region.