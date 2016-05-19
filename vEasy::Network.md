Representation of a single VMware vSphere Network.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)

######Extended by:

* [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup)

#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getHosts()](#gethosts)
* [getVirtualMachines()](#getvirtualmachines)

_________

###new()

Constructor for [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Network or the name of the Entity. | Entity identification info | Yes |
| string | Entity type, this is needed for inheritance only. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getHosts()

Function that returns HostSystem related to this Network.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem)[] | Array reference to [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) objects. | ref |

_________________________

###getVirtualMachines()

Function that returns VirtualMachines related to this Network.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

