Representation of a single VMware vSphere VirtualApp.

#####Inheritance

######Extends:

* [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getNetworks()](#getnetworks)
* [getDatastores()](#getdatastores)
* [getParentVirtualApp()](#getparentvirtualapp)
* [getParentFolder()](#getparentfolder)
* [getNotes()](#getnotes)
* [getUuid()](#getuuid)
* [getProductApplicationUrl()](#getproductapplicationurl)
* [getProductFullVersion()](#getproductfullversion)
* [getProductName()](#getproductname)
* [getProductUrl()](#getproducturl)
* [getProductVendor()](#getproductvendor)
* [getProductVendorUrl()](#getproductvendorurl)
* [getProductVersion()](#getproductversion)
* [powerOn()](#poweron)
* [powerOff()](#poweroff)
* [suspend()](#suspend)
* [removeFromInventory()](#removefrominventory)
* [addChildEntity()](#addchildentity)
* [createVirtualMachine()](#createvirtualmachine)
* [configure()](#configure)
* [setNotes()](#setnotes)
* [configureProductSpecs()](#configureproductspecs)
* [setProductFullVersion()](#setproductfullversion)
* [setProductVersion()](#setproductversion)
* [setProductName()](#setproductname)
* [setProductVendor()](#setproductvendor)
* [setProductUrl()](#setproducturl)
* [setProductVendorUrl()](#setproductvendorurl)
* [setProductApplicationUrl()](#setproductapplicationurl)
* [configureChildSpecs()](#configurechildspecs)
* [setChildStartupOrder()](#setchildstartuporder)
* [setChildStartActionToPowerOn()](#setchildstartactiontopoweron)
* [setChildStartActionToNone()](#setchildstartactiontonone)
* [setChildStopActionToPowerOff()](#setchildstopactiontopoweroff)
* [setChildStopActionToNone()](#setchildstopactiontonone)
* [setChildStopActionToShutdown()](#setchildstopactiontoshutdown)
* [setChildStopActionToSuspend()](#setchildstopactiontosuspend)
* [setChildStartupDelay()](#setchildstartupdelay)
* [setChildShutdownDelay()](#setchildshutdowndelay)
* [enableWaitForToolsRunning()](#enablewaitfortoolsrunning)
* [disableWaitForToolsRunning()](#disablewaitfortoolsrunning)

_________

###new()

Constructor for [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a VirtualApp or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getNetworks()

Function that returns Networks related to the VirtualApp.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network)[] | Array reference to [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) objects. | ref |

_________________________

###getDatastores()

Function that returns Datastores related to this VirtualApp.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore)[] | Array reference to [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) objects. | ref |

_________________________

###getParentVirtualApp()

Returns the parent VirtualApp. This is only available for nested vApps.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object | ref |
| boolean | Failure | false |

_________________________

###getParentFolder()

Returns the folder were the parent virtual app is located.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) object. | ref |

_________________________

###getNotes()

Returns the annotation notes of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Notes |  |
| boolean | Failure | false |

_________________________

###getUuid()

Returns the UUID of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | UUID |  |
| boolean | Failure | false |

_________________________

###getProductApplicationUrl()

Returns the value of the application url field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductFullVersion()

Returns the value of the full version field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductName()

Returns product name of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductUrl()

Returns the value of the product url field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductVendor()

Returns the value of the vendor field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductVendorUrl()

Returns the value of the vendor url field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###getProductVersion()

Returns the value of the major version field of the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Field value |  |
| boolean | Failure | false |

_________________________

###powerOn()

Powers on the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

###powerOff()

Powers off the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| boolean | Force power off | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

###suspend()

Suspends the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

###removeFromInventory()

Removes the virtual app from vCenter/host inventory

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object. | ref |
| boolean | Failure | false |

_________________________

###addChildEntity()

Moves existing virtual machine or virtual app under this virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###createVirtualMachine()

Creates a new virtual machine under the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Name of the VM | Yes |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | Datastore where the VM should be placed. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) | Success: [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object. | ref |
| int | Failure | 0 |

_________________________

###configure()

Function that is used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| VAppConfigSpec | vSphere API object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setNotes()

Adds annotation notes to the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Notes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###configureProductSpecs()

Function that is used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | vSphere API hash key | Yes |
| string | vSphere API hash value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductFullVersion()

Sets product full version value for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductVersion()

Sets product version value for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductName()

Sets product name for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductVendor()

Sets product vendor for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductUrl()

Sets product URL for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductVendorUrl()

Sets product vendor URL for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setProductApplicationUrl()

Sets product application URL for the virtual app.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| string | Field value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###configureChildSpecs()

Function that is used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |
| string | vSphere API hash key | Yes |
| string/int | vSphere API hash value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStartupOrder()

Sets the startup order the child entity. VirtualMachines/VirtualApps are started in the order from smallest to greatest value and shut down in opposite order.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |
| int | Order number | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStartActionToPowerOn()

Configures the child entity to power on when the virtual app is powered on.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStartActionToNone()

Configures the child entity to do nothing when the virtual app is powered on.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStopActionToPowerOff()

Configures the child entity to power off when the virtual app is powered shut down/powered off.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStopActionToNone()

Configures the child entity to do nothing when the virtual app is shut down/powered off.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStopActionToShutdown()

Configures the child entity to shut down when the virtual app is shut down/powered off.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStopActionToSuspend()

Configures the child entity to suspend when the virtual app is shut down/powered off.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildStartupDelay()

Configures how long the child entity should wait after the previous child entity has been powered on.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |
| int | Delay value in seconds | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###setChildShutdownDelay()

Configures how long the child entity should wait after the previous child entity has been ordered to shut down.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |
| int | Delay value in seconds | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###enableWaitForToolsRunning()

Configures the child entity to power on when previous virtual machines VMware Tools are running.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

###disableWaitForToolsRunning()

Configures the child entity not to power on when previous virtual machines VMware Tools are running.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) or [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Success | true |
| boolean | Failure | false |

_________________________

