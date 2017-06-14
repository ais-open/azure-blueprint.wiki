#### NIST Controls
AU-8.a, AU-8.b, AU-8 (1).a, AU-8 (1).b

## Implementation and Configuration

Time sync is done by leveraging Azure's Custom Script Extension for Windows. The time sync script is run on every machine within the domain. 

The time zone utility tzutil.exe is used to set the time zone for all the machines to UTC. This will also ensure that the time synchronization is maintained.

You can view the script [here](https://raw.githubusercontent.com/AppliedIS/azure-blueprint/master/postdeploy/settimezonelogsize.ps1). 

Once the running of the custom script extension is complete, to verify do the below

1)Log into each virtual machine where extension is installed.

2)Once logged in, from the bottom right of the virtual machine screen- check if time zone is "UTC"

## Compliance Documentation

**AU-8.a: The information system uses internal system clocks to generate time stamps for audit records.**

Resources deployed by this Azure Blueprint Solution use internal system clocks to generate time stamps for audit records.

NOTE: Need to address all components that generate audit records.

**AU-8.b: The information system records time stamps for audit records that can be mapped to Coordinated Universal Time (UTC) or Greenwich Mean Time (GMT) and meets [Assignment: organization-defined granularity of time measurement (one second)].**

Resources deployed by this Azure Blueprint Solution use internal system clocks to generate time stamps for audit records. Time stamps are recorded in UTC.

NOTE: Need to address all components that generate audit records.

**AU-8 (1).a: The information system compares the internal information system clocks [Assignment: at least hourly] with [Assignment: http://tf.nist.gov/tf-cgi/servers.cgi].**

Resources deployed by this Azure Blueprint Solution use internal system clocks to generate time stamps for audit records. Internal system clocks are configured to sync with an authoritative time source each hour.

 NOTE: Need to address all components that generate audit records.

**AU-8 (1).b: The information system synchronizes the internal system clocks to the authoritative time source when the time difference is greater than [Assignment: organization-defined time period]**

Resources deployed by this Azure Blueprint Solution use internal system clocks to generate time stamps for audit records. Internal system clocks are configured to sync with an authoritative time source each hour.] NOTE: Need to address all components that generate audit records.
