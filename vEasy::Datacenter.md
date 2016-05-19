Representation of a single VMware vSphere Datacenter.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getHostFolder()](#gethostfolder)
* [getVmFolder()](#getvmfolder)
* [getDatastoreFolder()](#getdatastorefolder)
* [getNetworkFolder()](#getnetworkfolder)
* [createChildFolder()](#createchildfolder)
* [createVmFolder()](#createvmfolder)
* [createHostFolder()](#createhostfolder)
* [createDatastoreFolder()](#createdatastorefolder)
* [createNetworkFolder()](#createnetworkfolder)
* [createCluster()](#createcluster)

_________

###new()

Constructor for [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Datacenter or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) | Successfully created object. | ref |
| boolean | Failure | false |

_________________________

###DESTROY()

Destructor for [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getHostFolder()

Returns Datacenters root folder in Hosts and Clusters view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###getVmFolder()

Returns Datacenters root folder in Virtual Machines and Templates view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###getDatastoreFolder()

Returns Datacenters root folder in Datastores and Datastore Clusters view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###getNetworkFolder()

Returns Datacenters root folder in Networks view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createChildFolder()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object | Yes |
| string | Name of the folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createVmFolder()

Creates a child folder under Virtual Machines and Templates view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| name | Name of the new folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createHostFolder()

Creates a child folder under Hosts and Clusters view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| name | Name of the new folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createDatastoreFolder()

Creates a child folder under Datastores and Datastore Clusters view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| name | Name of the new folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createNetworkFolder()

Creates a child folder under Networks view.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| name | Name of the new folder | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

###createCluster()

Creates a new Cluster to the Datacenter.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Datacenter](https://github.com/emergy/vEasy/wiki/vEasy::Datacenter) to make the function call. | Yes |
| string | Name of the cluster | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | Success: vEasy object. |  |
| boolean | Failure | false |

_________________________

