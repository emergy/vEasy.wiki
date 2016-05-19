Representation of a single VMware vSphere Datastore.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getHosts()](#gethosts)
* [getVirtualMachines()](#getvirtualmachines)
* [getTotalCapacity()](#gettotalcapacity)
* [getFreeCapacity()](#getfreecapacity)
* [getUsedCapacity()](#getusedcapacity)
* [getAllocatedCapacity()](#getallocatedcapacity)
* [getFilesystemType()](#getfilesystemtype)
* [getVmfsVersion()](#getvmfsversion)
* [getVmfsUuid()](#getvmfsuuid)
* [getDiskNames()](#getdisknames)
* [getNfsAddress()](#getnfsaddress)
* [getNfsPath()](#getnfspath)
* [getNfsUser()](#getnfsuser)
* [refreshStorageInfo()](#refreshstorageinfo)
* [remove()](#remove)
* [expand()](#expand)

_________

###new()

Constructor for [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Datastore or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | Successfully created object. | ref |
| boolean | Failure | false |

_________________________

###DESTROY()

Destructor for [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getHosts()

Function that returns HostSystem related to this Datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem)[] | Array reference to [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) objects. |  |

_________________________

###getVirtualMachines()

Function that returns VirtualMachines related to this Datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) objects. |  |

_________________________

###getTotalCapacity()

Returns datastore's total capacity in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getFreeCapacity()

Returns datastore's free capacity in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getUsedCapacity()

Returns datastore's used capacity in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getAllocatedCapacity()

Returns the total amount of capacity allocated for VMs (non-thin provisioned maximum).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getFilesystemType()

Returns datastores filesystem type, i.e. VMFS/NFS

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Type of the filesystem |  |

_________________________

###getVmfsVersion()

Returns the major version of VMFS filesystem

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | VMFS version |  |
| int | Not a VMFS datastore | 0 |

_________________________

###getVmfsUuid()

Returns the UUID of the VMFS datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | UUID |  |
| boolean | Failure | false |

_________________________

###getDiskNames()

Returns the names of the extents used in the datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Extent name. i.e. naa.1234abcdef |  |
| boolean | Failure | false |

_________________________

###getNfsAddress()

Returns NFS datastore's IP/FQDN.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | IP/FQDN/Hostname |  |
| int | Not a NFS Datastore | 0 |

_________________________

###getNfsPath()

Returns the used filesystem path in the NFS server.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Filesystem path. |  |
| int | Not a NFS Datastore | 0 |

_________________________

###getNfsUser()

Returns the username used when connecting to the NFS datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | username |  |
| int | Not a NFS Datastore | 0 |

_________________________

###refreshStorageInfo()

Refreshes all information related to the datastore.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###remove()

Removes datastore. Use with caution.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###expand()

Expands the datastore if the underlying extent has been extended.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

