This is the base class for all entity types.

#####Inheritance

######Extended by:

* [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster)
* [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter)
* [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore)
* [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch)
* [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder)
* [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem)
* [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network)
* [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool)
* [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)

#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [name()](#name)
* [vim()](#vim)
* [getType()](#gettype)
* [getView()](#getview)
* [getInventoryPath()](#getinventorypath)
* [getManagedObjectReference()](#getmanagedobjectreference)
* [getManagedObjectId()](#getmanagedobjectid)
* [getParent()](#getparent)
* [getStatus()](#getstatus)
* [refresh()](#refresh)
* [remove()](#remove)
* [rename()](#rename)
* [reload()](#reload)
* [setCustomValue()](#setcustomvalue)
* [getCustomValue()](#getcustomvalue)
* [getAllFaults()](#getallfaults)
* [getLatestFault()](#getlatestfault)
* [getLatestFaultMessage()](#getlatestfaultmessage)
* [addFault()](#addfault)
* [addCustomFault()](#addcustomfault)

_________

###new()

Constructor for [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Entity or the name of the Entity. | Entity identification info | Yes |
| string | Entity type | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) | Success | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###name()

Returns  the name of the entity

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Name |  |

_________________________

###vim()

Returns the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object related to this object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | Connection object | ref |

_________________________

###getType()

Returns the Type of the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Type, i.e. VirtualMachine |  |

_________________________

###getView()

Returns the vSphere API client side object of this entity. Used internally and can be used to extend the functionalities of vEasy.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | Client side object |  |

_________________________

###getInventoryPath()

Returns the full inventory path of the object in vSphere infrastructure.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Path |  |

_________________________

###getManagedObjectReference()

Returns the vSphere API server side object of this entity. Used internally and can be used to extend the functionalities of vEasy.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| MoRef | Server side object |  |

_________________________

###getManagedObjectId()

Returns the unique identifier of the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Unique identifier |  |

_________________________

###getParent()

Returns the parent object of this entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object |  |
| [vEasy::StoragePod](https://github.com/emergy/vEasy/wiki/vEasy::StoragePod) | [vEasy::StoragePod](https://github.com/emergy/vEasy/wiki/vEasy::StoragePod) object | ) |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object |  |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object |  |
| int | No parent | 0 |

_________________________

###getStatus()

Returns the overall status of the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Status | gray/red/yellow/green |

_________________________

###refresh()

Refreshes this object info from the target server.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |

_________________________

###remove()

Removes/deletes the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int |  | 0 |

_________________________

###rename()

Renames the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |
| string | New name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int |  | 0 |

_________________________

###reload()

Reloads the entity info, i.e. manually edited VM config file changes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setCustomValue()

Set vCenter custom value to the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |
| string | Name of custom value field | Yes |
| string | Value for the custom field | Yes |
| global | Global custom fields can be assigned to all entity types, default is not global | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | custom_value_mgr->setEntityCustomValue($self, $name, $value) |
|  |  | 0 |

_________________________

###getCustomValue()

Returns the value in vCenter custom field.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |
| name |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | custom_value_mgr->getEntityCustomValue($self, $name) |
|  |  | 0 |

_________________________

###getAllFaults()

Returns an array reference that contains all [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) objects that have happened to this object. Faults that happen when creating new vEasy objects are here.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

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
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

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
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |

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
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |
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
| self | Reference to the [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity) to make the function call. | Yes |
| string | Fault message | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

