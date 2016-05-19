Representation of a single VMware vSphere HostSystem.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/emergy/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [netMgr()](#netmgr)
* [getNetworks()](#getnetworks)
* [getDatastores()](#getdatastores)
* [getVirtualMachines()](#getvirtualmachines)
* [getRootResourcePool()](#getrootresourcepool)
* [getCluster()](#getcluster)
* [getBootTime()](#getboottime)
* [getConnectionState()](#getconnectionstate)
* [getPowerState()](#getpowerstate)
* [getMaintenanceModeStatus()](#getmaintenancemodestatus)
* [getUptime()](#getuptime)
* [getTotalMemoryCapacity()](#gettotalmemorycapacity)
* [getMemoryUsage()](#getmemoryusage)
* [getTotalCpuCapacity()](#gettotalcpucapacity)
* [getCpuUsageMhz()](#getcpuusagemhz)
* [getVcenterAddress()](#getvcenteraddress)
* [enterMaintenanceMode()](#entermaintenancemode)
* [exitMaintenanceMode()](#exitmaintenancemode)
* [disconnect()](#disconnect)
* [reconnect()](#reconnect)
* [reconfigureHighAvailability()](#reconfigurehighavailability)
* [reboot()](#reboot)
* [shutdown()](#shutdown)
* [standby()](#standby)
* [createVirtualMachine()](#createvirtualmachine)
* [createVirtualApp()](#createvirtualapp)
* [rescanStorageDevices()](#rescanstoragedevices)
* [rescanVmfsDatastores()](#rescanvmfsdatastores)
* [createVmfsDatastore()](#createvmfsdatastore)
* [addNfsDatastore()](#addnfsdatastore)
* [getDnsServers()](#getdnsservers)
* [getHostName()](#gethostname)
* [getDomainName()](#getdomainname)
* [getDefaultGateway()](#getdefaultgateway)
* [getStandardVirtualSwitch()](#getstandardvirtualswitch)
* [createStandardVirtualSwitch()](#createstandardvirtualswitch)

_________

###new()

Constructor for [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a HostSystem or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | Successfully created object. | ref |
| boolean | Failure | false |

_________________________

###DESTROY()

Destructor for [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###netMgr()

Returns a View to vSphere API object HostNetworkSystem. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| HostNetworkSystem | API object. | ref |

_________________________

###getNetworks()

Function that returns Networks related to this host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network)[] | Array reference to [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network) objects. | ref |

_________________________

###getDatastores()

Function that returns Datastores related to this host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore)[] | Array reference to [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) objects. | ref |

_________________________

###getVirtualMachines()

Function that returns VirtualMachines related to this host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

###getRootResourcePool()

Returns the hosts root resourcepool. Cluster's root resourcepool is returned if host is part of a cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/emergy/vEasy/wiki/vEasy::ResourcePool) object. | ref |

_________________________

###getCluster()

Returns the cluster of the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/emergy/vEasy/wiki/vEasy::Cluster) object | ref |
| boolean | Failure | false |

_________________________

###getBootTime()

Returns the date/time when the host last booted up.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| date | Boot date |  |
| boolean | Failure | false |

_________________________

###getConnectionState()

Returns the connection status of the host

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Connection status | connected/disconnected/notResponding |

_________________________

###getPowerState()

Returns the power status of the host

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Power status | poweredOff/poweredOn/standBy/unknown |

_________________________

###getMaintenanceModeStatus()

Returns the host's maintenance mode status of the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | In maintenance mode | 1 |
| int | Not in maintenance mode | 0 |

_________________________

###getUptime()

Returns the host's uptime in seconds.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Seconds |  |
| boolean | Failure | false |

_________________________

###getTotalMemoryCapacity()

Returns the host memory amount in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| boolean | Failure | false |

_________________________

###getMemoryUsage()

Returns memory usage of the host in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| boolean | Failure | false |

_________________________

###getTotalCpuCapacity()

Returns CPU capacity of the host in Megahertz.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |
| boolean | Failure | false |

_________________________

###getCpuUsageMhz()

Returns the hosts CPU usage in Megahertz

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |
| boolean | Failure | false |

_________________________

###getVcenterAddress()

Returns the IP/FQDN of the vCenter Server managing this host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | IP/FQDN |  |
| int | Failure/Host is not managed by a vCenter Server | 0 |

_________________________

###enterMaintenanceMode()

Sets host in maintenance mode

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| boolean | Evacuate powered off VMs to other hosts in the cluster. Default is true. | No |
| int | Timeout in seconds. Operation will fail if timeout is exceeded. Default is no timeout. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###exitMaintenanceMode()

Exits the host from maintenance mode.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| int | Timeout in seconds. Operation will fail if timeout is exceeded. Default is no timeout. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disconnect()

Disconnects host from vCenter and stops sending heartbeats.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###reconnect()

Reconnects host to vCenter Server and updates agents required by vCenter Server.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###reconfigureHighAvailability()

Reconfigures the host for High Availability.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###reboot()

Reboots the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| boolean | Reboot regardless if the host is not in maintenance mode. Default is false. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###shutdown()

Shuts down the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| boolean | Shut down regardless if the host is not in maintenance mode. Default is false. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###standby()

Puts the host in standby mode.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| int | Timeout in seconds. Operation will fail if timeout is exceeded. Default is no timeout. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###createVirtualMachine()

Creates a new virtual machine to the root resource pool of the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| string | Name of the new VM | Yes |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object | Yes |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder). Not mandatory if connected directly to a hostsystem. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| 1 | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) object | [vEasy::VirtualMachine](https://github.com/emergy/vEasy/wiki/vEasy::VirtualMachine) |
| boolean | Failure | false |

_________________________

###createVirtualApp()

Creates a new VirtualApp under the root resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Name of the new virtual app | Yes |
| [vEasy::Folder](https://github.com/emergy/vEasy/wiki/vEasy::Folder) | Folder where the virtual app should be placed. Not mandatory if connected directly to a hostsystem. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) | Success: [vEasy::VirtualApp](https://github.com/emergy/vEasy/wiki/vEasy::VirtualApp) object. | ref |
| boolean | Failure | false |

_________________________

###rescanStorageDevices()

Runs rescan on the host for new storage devices.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| boolean | Failure | false |

_________________________

###rescanVmfsDatastores()

Runs rescan on the host for new VMFS Datastores.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| boolean | Failure | false |

_________________________

###createVmfsDatastore()

Creates new VMFS datastore to a storage device.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| string | Name of the device, i.e. naa.12345abcdef | Yes |
| string | Name the new DS. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object. | ref |
| boolean | Failure | false |

_________________________

###addNfsDatastore()

Adds new NFS datastore to the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| string | IP/FQDN of the NFS server | Yes |
| string | Filesystem path in the NFS server | Yes |
| string | Name of the new DS | Yes |
| boolean | Read Only. Default is Read-Write | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/emergy/vEasy/wiki/vEasy::Datastore) object. | ref |
| boolean | Failure | false |

_________________________

###getDnsServers()

Returns the DNS servers used by the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string[] | Array of DNS servers |  |
| boolean | Failure | false |

_________________________

###getHostName()

Returns the DNS nameservers used by the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string[] | Array reference |  |
| boolean | Failure | false |

_________________________

###getDomainName()

Returns the domain name of the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Domain name |  |
| boolean | Failure | false |

_________________________

###getDefaultGateway()

Returns the default gateway of the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | DGW |  |
| boolean | Failure | false |

_________________________

###getStandardVirtualSwitch()

Returns a [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| string | Name of the switch, i.e. vSwitch0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) | [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object | ref |
| boolean | Failure | false |

_________________________

###createStandardVirtualSwitch()

Creates a new standard virtual switch to the host.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) to make the function call. | Yes |
| string | Name of new switch | Yes |
| int | Number of ports in the switch. Default is 128. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) | [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object | ref |
| boolean | Failure | false |

_________________________

