Representation of a single VMware vSphere Datastore.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getNetworks()](#getnetworks)
* [getDatastores()](#getdatastores)
* [getResourcePool()](#getresourcepool)
* [getCluster()](#getcluster)
* [getHost()](#gethost)
* [checkIfToolsRunning()](#checkiftoolsrunning)
* [checkIfPoweredOn()](#checkifpoweredon)
* [getNotes()](#getnotes)
* [getPowerState()](#getpowerstate)
* [getPowerOnDate()](#getpowerondate)
* [getMemory()](#getmemory)
* [getCpuSockets()](#getcpusockets)
* [getCpuCores()](#getcpucores)
* [getVirtualHardwareVersion()](#getvirtualhardwareversion)
* [getGuestOperatingSystemType()](#getguestoperatingsystemtype)
* [getVirtualDevice()](#getvirtualdevice)
* [getTotalUsedDiskSize()](#gettotaluseddisksize)
* [getTotalAllocatedDiskSize()](#gettotalallocateddisksize)
* [getGuestHostname()](#getguesthostname)
* [getGuestIpAddress()](#getguestipaddress)
* [powerOn()](#poweron)
* [powerOff()](#poweroff)
* [suspend()](#suspend)
* [reset()](#reset)
* [reboot()](#reboot)
* [shutdown()](#shutdown)
* [takeSnapshot()](#takesnapshot)
* [revertToCurrentSnapshot()](#reverttocurrentsnapshot)
* [removeSnapshots()](#removesnapshots)
* [upgradeVirtualHardware()](#upgradevirtualhardware)
* [removeFromInventory()](#removefrominventory)
* [migrate()](#migrate)
* [relocate()](#relocate)
* [configure()](#configure)
* [setCpusAndCores()](#setcpusandcores)
* [setMemory()](#setmemory)
* [setGuestOperatingSystemType()](#setguestoperatingsystemtype)
* [setNotes()](#setnotes)
* [addDiskController()](#adddiskcontroller)
* [addSasScsiController()](#addsasscsicontroller)
* [addLsiLogicScsiController()](#addlsilogicscsicontroller)
* [addBusLogicScsiController()](#addbuslogicscsicontroller)
* [addParavirtualScsiController()](#addparavirtualscsicontroller)
* [setScsiControllerSharing()](#setscsicontrollersharing)
* [setScsiControllerModeToNoSharing()](#setscsicontrollermodetonosharing)
* [setScsiControllerModeToVirtualSharing()](#setscsicontrollermodetovirtualsharing)
* [setScsiControllerModeToPhysicalSharing()](#setscsicontrollermodetophysicalsharing)
* [addUsbController()](#addusbcontroller)
* [addUsbXhciController()](#addusbxhcicontroller)
* [addVirtualDisk()](#addvirtualdisk)
* [addThinVirtualDisk()](#addthinvirtualdisk)
* [addLazyZeroedVirtualDisk()](#addlazyzeroedvirtualdisk)
* [addEagerlyZeroedVirtualDisk()](#addeagerlyzeroedvirtualdisk)
* [addFloppyDrive()](#addfloppydrive)
* [addCdDvdDrive()](#addcddvddrive)
* [addNetworkAdapter()](#addnetworkadapter)
* [generateNetworkAdapterBackingInfo()](#generatenetworkadapterbackinginfo)
* [addE1000NetworkAdapter()](#adde1000networkadapter)
* [addE1000eNetworkAdapter()](#adde1000enetworkadapter)
* [addFlexibleNetworkAdapter()](#addflexiblenetworkadapter)
* [addVmxnet3NetworkAdapter()](#addvmxnet3networkadapter)
* [setVirtualDiskMode()](#setvirtualdiskmode)
* [setVirtualDiskModeToPersistent()](#setvirtualdiskmodetopersistent)
* [setVirtualDiskModeToIndependentPersistent()](#setvirtualdiskmodetoindependentpersistent)
* [setVirtualDiskModeToIndependentNonPersistent()](#setvirtualdiskmodetoindependentnonpersistent)
* [deleteVirtualDevice()](#deletevirtualdevice)

_________

###new()

Constructor for [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a VirtualMachine or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getNetworks()

Returns Networks related to this VirtualMachine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network)[] | Array reference to [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) objects. | ref |

_________________________

###getDatastores()

Returns Datastores related to this VirtualMachine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore)[] | Array reference to [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) objects. | ref |

_________________________

###getResourcePool()

Returns the resource pool where this virtual machine is located.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object | ref |

_________________________

###getCluster()

Returns the cluster where this virtual machine is located.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object | ref |
| int | VM is not part of a cluster | 0 |

_________________________

###getHost()

Returns the host where the virtual machine is located.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object | ref |

_________________________

###checkIfToolsRunning()

Checks if virtual machines has VMware Tools installed and running.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Running | 1 |
| int | Not running | 0 |

_________________________

###checkIfPoweredOn()

Check if virtual machine is powered on.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Powered on | 1 |
| int | Not powered on | 0 |

_________________________

###getNotes()

Returns annotation notes of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Notes |  |
| int | Failure | 0 |

_________________________

###getPowerState()

Returns the power status of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Power status | poweredOn/poweredOff/suspended |

_________________________

###getPowerOnDate()

Returns the date when the virtual machine was powered on.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Date/time |  |
| int | Failure | 0 |

_________________________

###getMemory()

Returns the memory amount in Megabytes configured for the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getCpuSockets()

Returns the amount of vCPU sockets configured for the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Sockets |  |

_________________________

###getCpuCores()

Returns the amount of vCPU cores there are in each CPU socket.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Cores per socket |  |

_________________________

###getVirtualHardwareVersion()

Returns the hardware version of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | HW version, i.e. vmx-09 |  |

_________________________

###getGuestOperatingSystemType()

Returns the guest operating system type of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Guest OS type | Check vSphere API documentation for VirtualMachineGuestOsIdentifier. |

_________________________

###getVirtualDevice()

Returns vSphere API object of virtual device with specified label. Mostly used insternally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual Device name, i.e. Hard disk 1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| VirtualDevice | vSphere API object |  |
| int | Not found | 0 |

_________________________

###getTotalUsedDiskSize()

Returns virtual machine's disk usage.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | used |
| int | Failure | 0 |

_________________________

###getTotalAllocatedDiskSize()

Returns virtual machine's the total allocated disk size.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | total |
| int | Failure | 0 |

_________________________

###getGuestHostname()

Returns host name of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | self->getView()->guest->hostName |
| int | Failure | 0 |

_________________________

###getGuestIpAddress()

Returns the primary IP address of the guest OS.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | IP address |  |
| int | Failure | 0 |

_________________________

###powerOn()

Powers on the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###powerOff()

Powers off the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###suspend()

Suspends the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###reset()

Resets the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###reboot()

Tries to reboot the guest operating system. VMware tools needs to be running.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###shutdown()

Tries to shutdown the guest operating system. VMware tools needs to be running.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###takeSnapshot()

Take snapshot from the virtual machine

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Snapshot name | Yes |
| string | Description | Yes |
| boolean | Include VM memory to the snapshot | Yes |
| boolean | Quiesce Guest filesystem | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###revertToCurrentSnapshot()

Reverts the virtual machine to the current snapshot.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###removeSnapshots()

Removes all snapshots from the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###upgradeVirtualHardware()

Upgrades hardware version of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Specific version, default is to upgrade to the latest version possible. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###removeFromInventory()

Removes virtual machine from the vCenter/host inventory. Does not remove from the disk.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###migrate()

Migrates virtual machine to a different host and resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object. | Yes |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object, default is the current one | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###relocate()

Relocates virtual machine to a different datastore and resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object. | Yes |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object, default is the current one | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###configure()

Reconfigures the virtual machine. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| VirtualMachineConfigSpec | vSphere API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setCpusAndCores()

Configures CPU socket and cores per socket values to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| int | vCPU sockets | Yes |
| int | vCPU cores per socket | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setMemory()

Configures virtual machine memory amount (in Megabytes).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| int | Megabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setGuestOperatingSystemType()

Configures operating system type of the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Check vSphere API documentation for VirtualMachineGuestOsIdentifier | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setNotes()

Adds annotation note to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Note | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addDiskController()

Internally used function. Use SCSI controller specific functions.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| controller | vSphere API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addSasScsiController()

Adds a virtual LSI Logic SAS SCSI controller to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| bus |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addLsiLogicScsiController()

Adds a virtual LSI Logic Paraller SCSI controller to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| int | Bus number | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addBusLogicScsiController()

Adds a virtual BusLogic SCSI controller to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| int | Bus number | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addParavirtualScsiController()

Adds a paravirtualized SCSI controller to th virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| int | Bus number | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setScsiControllerSharing()

Internally used function. Use specific SCSI controller sharing functions.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |
| string | Share mode | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setScsiControllerModeToNoSharing()

Sets SCSI controller sharing mode to no sharing.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setScsiControllerModeToVirtualSharing()

Sets SCSI controller sharing mode to virtual sharing.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setScsiControllerModeToPhysicalSharing()

Sets SCSI controller sharing mode to physical sharing.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addUsbController()

Adds virtual USB controller to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addUsbXhciController()

Adds virtual USB Extensible Host Controller Interface (USB 3.0) to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addVirtualDisk()

Internally used function. Use virtual disk type specific functions.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |
| int | Device number in the SCSI controller | Yes |
| int | Disk size in Gigabytes | Yes |
| boolean | Thin provisioned | Yes |
| boolean | Eager zeroed thick | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addThinVirtualDisk()

Adds a thin provisioned virtual disk to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |
| int | Device number in the SCSI controller | Yes |
| int | Disk size in Gigabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addLazyZeroedVirtualDisk()

Adds a thick lazy zeroed virtual disk to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |
| int | Device number in the SCSI controller | Yes |
| int | Disk size in Gigabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addEagerlyZeroedVirtualDisk()

Adds a thick eagerly zeroed virtual disk to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Controller label | Yes |
| int | Device number in the SCSI controller | Yes |
| int | Disk size in Gigabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addFloppyDrive()

Adds a virtual floppy drive to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addCdDvdDrive()

Adds a virtual CD/DVD drive to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | IDE Controller label, i.e. IDE 1 | Yes |
| int | Device number | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addNetworkAdapter()

Internally used function. Use network adapter type specific functions.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| VirtualEthernetCard | vSphere API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###generateNetworkAdapterBackingInfo()

Internally used function that generates backing info object for specific network.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| VirtualEthernetCardNetworkBackingInfo | vSphere API object |  |
| VirtualEthernetCardDistributedVirtualPortBackingInfo | vSphere API object |  |

_________________________

###addE1000NetworkAdapter()

Adds virtual E1000 Ethernet adapter to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addE1000eNetworkAdapter()

Adds virtual E1000e Ethernet adapter to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addFlexibleNetworkAdapter()

Adds virtual AMD Lance PCNet32 Ethernet (Flexible) adapter to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###addVmxnet3NetworkAdapter()

Adds virtual Vmxnet3 Ethernet adapter to the virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) | [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setVirtualDiskMode()

Internally used function. Use virtual disk mode specific functions.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual disk label, i.e. Hard disk 1 | Yes |
| boolean | Independent disk | Yes |
| boolean | Persistent | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setVirtualDiskModeToPersistent()

Sets virtual disk to persistent mode (normal mode).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual disk label, i.e. Hard disk 1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setVirtualDiskModeToIndependentPersistent()

Sets virtual disk to independent persistent mode (not affected by snapshots).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual disk label, i.e. Hard disk 1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###setVirtualDiskModeToIndependentNonPersistent()

Sets virtual disk to independent non-persistent mode (changes to the disk are discarded on poweroff or snapshot revert).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual disk label, i.e. Hard disk 1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

###deleteVirtualDevice()

Deletes a virtual device from virtual machine.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) to make the function call. | Yes |
| string | Virtual device label, i.e. Floppy drive 1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| int | Failure | 0 |

_________________________

