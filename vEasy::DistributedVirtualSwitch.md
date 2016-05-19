Representation of a single VMware vSphere DistributedVirtualSwitch.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getHosts()](#gethosts)
* [getVirtualMachines()](#getvirtualmachines)
* [getDistributedVirtualPortgroups()](#getdistributedvirtualportgroups)
* [getNetworkResourcePoolKeyByName()](#getnetworkresourcepoolkeybyname)
* [getContactPersonName()](#getcontactpersonname)
* [getContactInformation()](#getcontactinformation)
* [getNotes()](#getnotes)
* [getPortAmount()](#getportamount)
* [getMaxPortAmount()](#getmaxportamount)
* [getVersion()](#getversion)
* [getCreationDate()](#getcreationdate)
* [getUuid()](#getuuid)
* [isNetworkIoControlEnabled()](#isnetworkiocontrolenabled)
* [getUsedVlans()](#getusedvlans)
* [checkIfHostIsMemberOfTheDvs()](#checkifhostismemberofthedvs)
* [checkIfHostPhysicalNicIsAddedToTheDvs()](#checkifhostphysicalnicisaddedtothedvs)
* [createDistributedVirtualPortgroup()](#createdistributedvirtualportgroup)
* [createNetworkResourcePool()](#createnetworkresourcepool)
* [removeNetworkResourcePool()](#removenetworkresourcepool)
* [enableNetworkIoControl()](#enablenetworkiocontrol)
* [disableNetworkIoControl()](#disablenetworkiocontrol)
* [updateDvsConfigsToHosts()](#updatedvsconfigstohosts)
* [configure()](#configure)
* [setNotes()](#setnotes)
* [setContactPersonName()](#setcontactpersonname)
* [setContactInformation()](#setcontactinformation)
* [setAmountOfUplinks()](#setamountofuplinks)
* [addHostToDvs()](#addhosttodvs)
* [removeHostFromDvs()](#removehostfromdvs)
* [addHostPhysicalNicToDvs()](#addhostphysicalnictodvs)
* [removeHostPhysicalNicFromDvs()](#removehostphysicalnicfromdvs)

_________

###new()

Constructor for [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a DistributedVirtualSwitch or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getHosts()

Function that returns HostSystem related to this DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem)[] | Array reference to [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) objects. | ref |

_________________________

###getVirtualMachines()

Function that returns VirtualMachines related to this DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

###getDistributedVirtualPortgroups()

Function that returns distributed virtual porthgroups related to the DistributedVirtualSwitch

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup)[] | Array reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

###getNetworkResourcePoolKeyByName()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| name |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | pool[0]->key |
|  |  | 0 |

_________________________

###getContactPersonName()

Returns the value of the name field of Administrator contact information for the distributed virtual switch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Contact name |  |
| boolean | Failure | false |

_________________________

###getContactInformation()

Returns the value of the other details field of Administrator contact information for the distributed virtual switch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getNotes()

Returns the value of the annotation notes of the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getPortAmount()

Returns the current amount of ports in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Port amount |  |

_________________________

###getMaxPortAmount()

Returns the maximum allowed amount of ports in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Port amount |  |

_________________________

###getVersion()

Returns the version of the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Version |  |
| boolean | Failure | false |

_________________________

###getCreationDate()

Returns the date when the DistributedVirtualSwitch was created.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Date |  |

_________________________

###getUuid()

Returns the UUID of the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string |  | UUID |

_________________________

###isNetworkIoControlEnabled()

Checks if network I/O control is enabled in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Enabled | true |
| boolean | Disabled | false |

_________________________

###getUsedVlans()

Returns array reference containing all VLANs used in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int[] | VLAN IDs |  |
| boolean | Failure | false |

_________________________

###checkIfHostIsMemberOfTheDvs()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| DistributedVirtualSwitchHostMemberConfigInfo | API Object | ref |
| boolean | Not a member | false |

_________________________

###checkIfHostPhysicalNicIsAddedToTheDvs()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |
| string | Host Physical NIC | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Is member | true |
| boolean | Not a member | false |

_________________________

###createDistributedVirtualPortgroup()

Function that creates a new DistributedVirtualPortgroup

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Name of the portgroup | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) | [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object | ref |
| boolean | Failure | false |

_________________________

###createNetworkResourcePool()

Creates a new network resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Resourcepool name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###removeNetworkResourcePool()

Removes an existing network resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Resourcepool name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###enableNetworkIoControl()

Enabled network I/O control in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###disableNetworkIoControl()

Disables network I/O control in the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###updateDvsConfigsToHosts()

Updates DistributedVirtualSwitch's configs to host proxy switches.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###configure()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| VMwareDVSConfigSpec | API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setNotes()

Adds annotation notes to the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Note | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setContactPersonName()

Sets administration contact information name to the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Admin name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setContactInformation()

Sets administration contact information Other details value to the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| string | Other details field | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setAmountOfUplinks()

Sets amount host proxy switch uplinks in the DistributedVirtualSwitch

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| int | Amount of uplinks per proxy switch | Yes |
| string | Prefix for the uplink naming (default Uplink) | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###addHostToDvs()

Adds host to the DistributedVirtualSwitch. This function only creates the HostProxySwitch to the host. It does not add any uplink ports or migrate VMs to the DVS.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###removeHostFromDvs()

Removes host from DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###addHostPhysicalNicToDvs()

Adds host's uplink port to the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |
| string | Physical NIC, i.e. vmnic1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###removeHostPhysicalNicFromDvs()

Removes host's uplink port to the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | Yes |
| string | Physical NIC, i.e. vmnic1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

