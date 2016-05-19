Representation of a single VMware vSphere Folder.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)

######Extended by:

* [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster)

#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getChildEntities()](#getchildentities)
* [getValidChildTypes()](#getvalidchildtypes)
* [checkIfSubEntityExists()](#checkifsubentityexists)
* [isEntityValidChildType()](#isentityvalidchildtype)
* [createVirtualMachine()](#createvirtualmachine)
* [createDatacenter()](#createdatacenter)
* [createFolder()](#createfolder)
* [createCluster()](#createcluster)
* [addHost()](#addhost)
* [createDatastoreCluster()](#createdatastorecluster)
* [createDistributedVirtualSwitch()](#createdistributedvirtualswitch)
* [moveEntityToFolder()](#moveentitytofolder)

_________

###new()

Constructor for [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Folder or the name of the Entity. | Entity identification info | Yes |
| string | Entity type, this is needed for inheritance only. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Successfully created object. | ref |
| boolean | Failure | false |

_________________________

###DESTROY()

Destructor for [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getChildEntities()

Returns array reference that contains vEasy objects to the child entities of the folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)[] | Array reference | ref |

_________________________

###getValidChildTypes()

Returns valid child entity types that can be created into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string[] | Array reference of strings |  |
| int | Information not available | 0 |

_________________________

###checkIfSubEntityExists()

Checks if this folder has child entity with particular name.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| string | Name of the child entity | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) | [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) object | ref |
| int | Not found | 0 |

_________________________

###isEntityValidChildType()

Checks if some entity type can be placed in to this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| type | Entity type | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Valid type | 1 |
| int | Invalid type | 0 |

_________________________

###createVirtualMachine()

Creates a new virtual machine into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| string | Name of the new VM | Yes |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object | Yes |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object |  |
| boolean | Failure | false |

_________________________

###createDatacenter()

Creates a new datacenter into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| string | Name of the new DC | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) | [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) object |  |
| boolean | Failure | false |

_________________________

###createFolder()

Creates a new sub folder into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| string | Name of the new sub folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object |  |
| boolean | Failure | false |

_________________________

###createCluster()

Creates a new cluster into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| string | Name of the new cluster | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object |  |
| boolean | Failure | false |

_________________________

###addHost()

Adds new hostsystem into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| sting | FQDN/IP of the HostSystem | Yes |
| string | Username | Yes |
| sting | Password | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

###createDatastoreCluster()

Creates a new datastore cluster into the folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the function call. | Yes |
| string | Name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) | [vEasy::DatastoreCluster](https://github.com/emergy/vEasy/wiki/vEasy::DatastoreCluster) object |  |
| boolean | Failure | false |

_________________________

###createDistributedVirtualSwitch()

Creates a new DistributedVirtualSwitch into the folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the function call. | Yes |
| string | Name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) | [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) object |  |
| boolean | Failure | false |

_________________________

###moveEntityToFolder()

Moves entity into this folder.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) to make the fuction call. | Yes |
| [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) | [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

