[vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) is used to form a connection to a vCenter Server or a Host.

#####Inheritance


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getDatacenters()](#getdatacenters)
* [getClusters()](#getclusters)
* [getServiceContent()](#getservicecontent)
* [getConnectionObject()](#getconnectionobject)
* [checkIfConnectedToVcenter()](#checkifconnectedtovcenter)
* [checkIfConnectedToHost()](#checkifconnectedtohost)
* [getRootFolder()](#getrootfolder)
* [findView()](#findview)
* [findViews()](#findviews)
* [getViewFromMoRef()](#getviewfrommoref)
* [getCluster()](#getcluster)
* [getDatacenter()](#getdatacenter)
* [getDatastore()](#getdatastore)
* [getDistributedVirtualPortgroup()](#getdistributedvirtualportgroup)
* [getDistributedVirtualSwitch()](#getdistributedvirtualswitch)
* [getFolder()](#getfolder)
* [getHostSystem()](#gethostsystem)
* [getNetwork()](#getnetwork)
* [getResourcePool()](#getresourcepool)
* [getStoragePod()](#getstoragepod)
* [getVirtualApp()](#getvirtualapp)
* [getVirtualMachine()](#getvirtualmachine)
* [getAllFaults()](#getallfaults)
* [getLatestFault()](#getlatestfault)
* [getLatestFaultMessage()](#getlatestfaultmessage)
* [addFault()](#addfault)
* [addCustomFault()](#addcustomfault)

_________

###new()

Constructor for [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| string | FQDN/IP of the vcenter/host | Yes |
| string | Username | Yes |
| string | Password | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | Success: Returns [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object. | ref |
| int | Failure | 0 |

_________________________

###getDatacenters()

Constructor for [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) | Success: Returns [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) object. | ref |
| int | Failure | 0 |

_________________________

###getClusters()

Constructor for [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | Success: Returns [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getServiceContent()

Returns view to a vSphere API service content object. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | View to ServiceContent |  |

_________________________

###getConnectionObject()

Returns vSphere SDK for Perl connection object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| object |  | ref |

_________________________

###checkIfConnectedToVcenter()

Check if target system is a vcenter or a host

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | vCenter | 1 |
| int | Not a vCenter.. is Host | 0 |

_________________________

###checkIfConnectedToHost()

Check if target system is a HostSystem

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | HostSystem | 1 |
| int | Not a HostSystem.. is vCenter | 0 |

_________________________

###getRootFolder()

Get the root object of the inventory.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Returns [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object. | ref |

_________________________

###findView()

Function used mostly internally to get a client side object from entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string | Type of the entity | Yes |
| hash ref | Hash of filter properties | Yes |
| hash ref | Hash of property values | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | Entity view | ref |

_________________________

###findViews()

Function used mostly internally to get multiple client side objects from entities.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string | Type of the entity | Yes |
| hash ref | Hash of filter properties | Yes |
| hash ref | Hash of property values | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | Entity view | ref |

_________________________

###getViewFromMoRef()

Function used mostly internally to get a client side object frin server side object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| ref | API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | Entity view | ref |

_________________________

###getCluster()

Returns reference to [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getDatacenter()

Returns reference to [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getDatastore()

Returns reference to [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getDistributedVirtualPortgroup()

Returns reference to [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getDistributedVirtualSwitch()

Returns reference to [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getFolder()

Returns reference to [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getHostSystem()

Returns reference to [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getNetwork()

Returns reference to [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getResourcePool()

Returns reference to [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getStoragePod()

Returns reference to [vEasy::StoragePod](https://github.com/emergy/vEasy/wiki/vEasy::StoragePod) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::StoragePod](https://github.com/emergy/vEasy/wiki/vEasy::StoragePod) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getVirtualApp()

Returns reference to [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getVirtualMachine()

Returns reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string/ref | ManagedObjectReference or view to a ClusterComputeResource or name of the Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) | Success: vEasy object. |  |
| int | Failure: returns 0. | 0 |

_________________________

###getAllFaults()

Returns an array reference that contains all [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) objects that have happened to this object. Faults that happen when creating new vEasy objects are here.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault)[] | Array reference of faults | ref |

_________________________

###getLatestFault()

Returns latest [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) | [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) object. |  |
| int | No faults | 0 |

_________________________

###getLatestFaultMessage()

Returns the message string of latest [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Fault message string |  |
| int |  | 0 |

_________________________

###addFault()

Adds new [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) to the object. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) | Add new fault to this entity | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###addCustomFault()

Adds new custom [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) to the object. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) to make the function call. | Yes |
| string | Fault message | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

