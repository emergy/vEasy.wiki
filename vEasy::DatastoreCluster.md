Representation of a single VMware vSphere Datastore Cluster.

#####Inheritance

######Extends:

* [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getTotalCapacity()](#gettotalcapacity)
* [getFreeCapacity()](#getfreecapacity)
* [getUsedCapacity()](#getusedcapacity)
* [getSpaceUtilizationThreshold()](#getspaceutilizationthreshold)
* [getMinimumSpaceUtilizationDifference()](#getminimumspaceutilizationdifference)
* [getIoLatencyThreshold()](#getiolatencythreshold)
* [getIoLoadImbalanceThreshold()](#getioloadimbalancethreshold)
* [isStorageDrsEnabled()](#isstoragedrsenabled)
* [isIoLoadBalancingEnabled()](#isioloadbalancingenabled)
* [getStorageDrsAutomationLevel()](#getstoragedrsautomationlevel)
* [addDatastore()](#adddatastore)
* [configure()](#configure)
* [enableStorageDrs()](#enablestoragedrs)
* [disableStorageDrs()](#disablestoragedrs)
* [enableIoLoadBalancing()](#enableioloadbalancing)
* [disableIoLoadBalancing()](#disableioloadbalancing)
* [setStorageDrsAutomationLevelToAutomated()](#setstoragedrsautomationleveltoautomated)
* [setStorageDrsAutomationLevelToManual()](#setstoragedrsautomationleveltomanual)
* [keepVirtualMachineDisksOnSameDatastore()](#keepvirtualmachinedisksonsamedatastore)
* [dontKeepVirtualMachinesDisksOnSameDatastore()](#dontkeepvirtualmachinesdisksonsamedatastore)
* [setLoadBalanceInterval()](#setloadbalanceinterval)
* [setMinimumSpaceUtilizationDifference()](#setminimumspaceutilizationdifference)
* [setSpaceUtilizationThreshold()](#setspaceutilizationthreshold)
* [setIoLatencyThreshold()](#setiolatencythreshold)
* [setIoLoadImbalanceThreshold()](#setioloadimbalancethreshold)

_________

###new()

Constructor for [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a StoragePod or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getTotalCapacity()

Returns total capacity of all the datastores in the datastore cluster in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| boolean | Failure | 0 |

_________________________

###getFreeCapacity()

Returns total free capacity on all the datastores in the datastore cluster in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| boolean | Failure | 0 |

_________________________

###getUsedCapacity()

Returns total used capacity on all the datastores in the datastore cluster in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| boolean | Failure | 0 |

_________________________

###getSpaceUtilizationThreshold()

Returns datastore clusters space utilization threshold. Storage DRS makes storage migration recommendations if space utilization on one (or more) of the datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Percentage |  |
| boolean | Failure | 0 |

_________________________

###getMinimumSpaceUtilizationDifference()

Returns datastore cluster's minimum space utilization difference which tells that Storage DRS considers making storage migration recommendations if the difference in space utilization between the source and destination datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Percentage |  |
| boolean | Failure | 0 |

_________________________

###getIoLatencyThreshold()

Returns datastore cluster's I/O latency threshold which tells that Storage DRS makes storage migration recommendations if I/O latency on one (or more) of the datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Milliseconds |  |
| boolean | Failure | 0 |

_________________________

###getIoLoadImbalanceThreshold()

Returns datastore cluster's I/O load imbalance threshold which tells that Storage DRS makes storage migration recommendations if I/O load imbalance level is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Milliseconds |  |
| boolean | Failure | 0 |

_________________________

###isStorageDrsEnabled()

Checks if Storage DRS is enabled in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Enabled | 1 |
| boolean | Disabled | 0 |

_________________________

###isIoLoadBalancingEnabled()

Checks if I/O load balancing is enabled in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Enabled | 1 |
| boolean | Disabled | 0 |

_________________________

###getStorageDrsAutomationLevel()

Returns the level of automation used in virtual machine migration between datastores.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Level | automated/manual |
| boolean | Failure | 0 |

_________________________

###addDatastore()

Adds a new datastore to the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | 1 |
| boolean | Failure | 0 |

_________________________

###configure()

Function used internally to reconfigure datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| StorageDrsConfigSpec | VMware API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###enableStorageDrs()

Enables Storage DRS in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###disableStorageDrs()

Disables Storage DRS in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###enableIoLoadBalancing()

Enables I/O load balancing in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###disableIoLoadBalancing()

Disable I/O load balancing in the datastore cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setStorageDrsAutomationLevelToAutomated()

Sets Storage DRS level to automated.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setStorageDrsAutomationLevelToManual()

Sets Storage DRS level to manual.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###keepVirtualMachineDisksOnSameDatastore()

Storage DRS should move entire virtual machines when doing capacity load balancing.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###dontKeepVirtualMachinesDisksOnSameDatastore()

Storage DRS can move individual virtual disks when doing capacity load balancing.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setLoadBalanceInterval()

Specify the interval that storage DRS runs to load balance the datastore cluster

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| int | Time interval | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setMinimumSpaceUtilizationDifference()

Changes datastore cluster's minimum space utilization difference which tells that Storage DRS considers making storage migration recommendations if the difference in space utilization between the source and destination datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| int | Percentage 1-50% | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setSpaceUtilizationThreshold()

Changes datastore clusters space utilization threshold. Storage DRS makes storage migration recommendations if space utilization on one (or more) of the datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| int | Percentage 50-100% | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setIoLatencyThreshold()

Changes datastore cluster's I/O latency threshold which tells that Storage DRS makes storage migration recommendations if I/O latency on one (or more) of the datastores is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| int | Milliseconds, 5-100 ms | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

###setIoLoadImbalanceThreshold()

Changes datastore cluster's I/O load imbalance threshold which tells that Storage DRS makes storage migration recommendations if I/O load imbalance level is higher than the specified threshold.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) to make the function call. | Yes |
| int | Value between 1-25, 1 = agressive, 25 = conservative | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | 0 |

_________________________

