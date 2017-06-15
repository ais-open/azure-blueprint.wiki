#### NIST Controls
AU-5.a, AU-5.b, AU-5 (2)

## Implementation and Configuration
Auditing for system failure with actions and alerts is primarily handled by the [Operational Management Suite (OMS)](https://docs.microsoft.com/en-us/azure/operations-management-suite/).

See the deployment templates for [provisioning OMS](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/provisioningAutoAccOMSWorkspace) and the [OMS Monitoring Agent](https://github.com/AppliedIS/azure-blueprint/blob/master/nestedtemplates/pprovisioningOMSMonitoring.json)

## Compliance Documentation

AU-5.a: The information system alerts organization-defined personnel or roles in the event of an audit processing failure.

Microsoft’s Operation Management Suite (OMS) is used in conjunction with the Security and Audit solution to alert organization defined personnel of audit processing failures.

AU-5.b: The information system takes the following additional actions: [Assignment: organization-defined actions to be taken (overwrite oldest audit records)].

AU-5 (2): The information system provides an alert in real-time to organization-defined personnel, roles, and/or locations when the following audit failure organization-defined audit failure events requiring real-time alerts]. [need implementation details]

Microsoft’s Operation Management Suite (OMS) can be used with the Security and Audit solution to alert organization defined personnel within organization defined period of time that audit record storage has reached an organization defined percentage of the maximum repository volume.
