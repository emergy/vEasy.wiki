Representation of a single VMware vSphere DistributedVirtualPortgroup.

#####Inheritance

######Extends:

* [vEasy::Network](https://github.com/emergy/vEasy/wiki/vEasy::Network)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getDistributedVirtualSwitch()](#getdistributedvirtualswitch)
* [getKey()](#getkey)
* [getConfigProperty()](#getconfigproperty)
* [getAutoExpandStatus()](#getautoexpandstatus)
* [getConfigVersion()](#getconfigversion)
* [getDescription()](#getdescription)
* [getPortAmount()](#getportamount)
* [getPortNameFormat()](#getportnameformat)
* [getPortBindingType()](#getportbindingtype)
* [configure()](#configure)
* [setDescription()](#setdescription)
* [setPortAmount()](#setportamount)
* [setPortBindingTypeToStaticBinding()](#setportbindingtypetostaticbinding)
* [setPortBindingTypeToDynamicBinding()](#setportbindingtypetodynamicbinding)
* [setPortBindingTypeToEphemeral()](#setportbindingtypetoephemeral)
* [enableAutoExpand()](#enableautoexpand)
* [disableAutoExpand()](#disableautoexpand)
* [blockTrafficOnAllPorts()](#blocktrafficonallports)
* [unblockTrafficOnAllPorts()](#unblocktrafficonallports)
* [addToNetworkResourcePool()](#addtonetworkresourcepool)
* [removeFromNetworkResourcePool()](#removefromnetworkresourcepool)
* [setVlanTypeToNone()](#setvlantypetonone)
* [setVlanId()](#setvlanid)
* [setVlanTypeToTrunk()](#setvlantypetotrunk)
* [setVlanTypeToPrivateVlan()](#setvlantypetoprivatevlan)
* [setSecurityOptions()](#setsecurityoptions)
* [enablePromiscuousMode()](#enablepromiscuousmode)
* [disablePromiscuousMode()](#disablepromiscuousmode)
* [enableMacAddressChanges()](#enablemacaddresschanges)
* [disableMacAddressChanges()](#disablemacaddresschanges)
* [enableForgedTransmits()](#enableforgedtransmits)
* [disableForgedTransmits()](#disableforgedtransmits)
* [setUplinkPortToActive()](#setuplinkporttoactive)
* [setUplinkPortToStandby()](#setuplinkporttostandby)
* [setPhysicalNicToUnused()](#setphysicalnictounused)
* [setTeamingPolicyOptions()](#setteamingpolicyoptions)
* [enableNotifySwitches()](#enablenotifyswitches)
* [disableNotifySwitches()](#disablenotifyswitches)
* [enableUplinkPortFailback()](#enableuplinkportfailback)
* [disableUplinkPortFailback()](#disableuplinkportfailback)
* [setUplinkPortLoadbalancingToRouteBasedOnIpHash()](#setuplinkportloadbalancingtoroutebasedoniphash)
* [setUplinkPortLoadbalancingToRouteBasedOnSourceMacHash()](#setuplinkportloadbalancingtoroutebasedonsourcemachash)
* [setUplinkPortLoadbalancingToRouteBasedOnSourcePortId()](#setuplinkportloadbalancingtoroutebasedonsourceportid)
* [setUplinkPortLoadbalancingToUseRouteBasedOnPhysicalNicLoad()](#setuplinkportloadbalancingtouseroutebasedonphysicalnicload)
* [setUplinkPortLoadbalancingToUseExplicitFailoverOrder()](#setuplinkportloadbalancingtouseexplicitfailoverorder)

_________

###new()

Constructor for [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a DistributedVirtualPortgroup or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) | Successfully created object. | ref |
| boolean | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getDistributedVirtualSwitch()

Returns reference to the [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) object that is related to this DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualSwitch) | Success | ref |

_________________________

###getKey()

Returns the UUID that identifies this DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Success | UUID |

_________________________

###getConfigProperty()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | vSphere API property name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean/string/int | Property value |  |
| boolean | Failure | false |

_________________________

###getAutoExpandStatus()

Checks if auto expand is enabled in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | Enabled | true |
| boolean | Disabled | false |
| boolean | Failure | false |

_________________________

###getConfigVersion()

Returns the configuration version number.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Version |  |
| boolean | Failure | false |

_________________________

###getDescription()

Returns the description of the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Description |  |
| boolean | Failure | false |

_________________________

###getPortAmount()

Returns the amount of ports in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Description |  |
| boolean | Failure | false |

_________________________

###getPortNameFormat()

Returns the format how the ports should be named in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Name format |  |
| boolean | Failure | false |

_________________________

###getPortBindingType()

Returns the port binding type used in the DistributedVirtualPortgroup. Port binding type specifies how the ports are mapped to virtual machines.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Binding type | earlyBinding/ephemeral/lateBinding |
| boolean | Failure | false |

_________________________

###configure()

Function mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| DVPortgroupConfigSpec | vSphere API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setDescription()

Changes the description of the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Description | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setPortAmount()

Sets the port amount in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| int | Port amount | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setPortBindingTypeToStaticBinding()

Sets port binding type to Static. Virtual machine is assigned to a port statically when it's connect to the porthgroup.'

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setPortBindingTypeToDynamicBinding()

Sets port binding type to dynamic. Free port is assigned to the virtual machine when it's powered on.'

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setPortBindingTypeToEphemeral()

Sets port binding type to ephemeral (no binding). Ports are created when a virtual machine is powered on and deleted when it's powered off.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enableAutoExpand()

Enables auto expand option in the DistributedVirtualPortgroup. New ports are automatically when virtual machine or host is connected to the port group (and there are no free ones free).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disableAutoExpand()

Disables auto expand option in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###blockTrafficOnAllPorts()

Blocks traffic on all ports of the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###unblockTrafficOnAllPorts()

Unblocks traffic on all ports of the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###addToNetworkResourcePool()

Adds DistributedVirtualPortgroup to NetworkResourcePool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Name of the pool | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###removeFromNetworkResourcePool()

Removes DistributedVirtualPortgroup from NetworkResourcePool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setVlanTypeToNone()

Sets that no VLANs are used in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setVlanId()

Sets VLAN ID to be used in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| int | VLAN ID | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setVlanTypeToTrunk()

Sets VLAN type to trunk in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string[] (array of IDs or ranges 1,2-3,4 etc) | VLAN IDs or ranges | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setVlanTypeToPrivateVlan()

Sets VLAN type to PVLAN in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| int | Secondary PVLAN ID | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setSecurityOptions()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Security option name | Yes |
|  | Security Option value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enablePromiscuousMode()

Enables promiscuous mode. All traffic is seen on the ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disablePromiscuousMode()

Disables promiscuous mode. Only traffic meant for the specific ports is seen.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enableMacAddressChanges()

Allows MAC address changes in DistributedVirtualPortgroup ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disableMacAddressChanges()

Disallows MAC address changes in DistributedVirtualPortgroup ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enableForgedTransmits()

Allows virtual network adapter to send network traffic with a different MAC address than that of the virtual network adapter.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disableForgedTransmits()

Disallows virtual network adapter to send network traffic with a different MAC address than that of the virtual network adapter.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortToActive()

Sets DistributedVirtualSwitch uplink to active in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Uplink name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortToStandby()

Sets DistributedVirtualSwitch uplink to standby in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Uplink name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setPhysicalNicToUnused()

Sets DistributedVirtualSwitch uplink to unused in the DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Uplink name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setTeamingPolicyOptions()

Function used mostly internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |
| string | Option name | Yes |
|  | Option value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enableNotifySwitches()

Enables option that causes vSwitch to notify physical switch if a link fails.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disableNotifySwitches()

Disables option that causes vSwitch to notify physical switch if a link fails.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###enableUplinkPortFailback()

Enables option that causes vSwitch to failback to original uplink order after link failure.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###disableUplinkPortFailback()

Disables option that causes vSwitch to failback to original uplink order after link failure.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortLoadbalancingToRouteBasedOnIpHash()

Sets load balancing policy to route based on IP hash.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortLoadbalancingToRouteBasedOnSourceMacHash()

Sets load balancing policy to route based on source mac hash.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortLoadbalancingToRouteBasedOnSourcePortId()

Sets load balancing policy to route based on source port ID.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortLoadbalancingToUseRouteBasedOnPhysicalNicLoad()

Set load balancing policy to use physical NIC load.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

###setUplinkPortLoadbalancingToUseExplicitFailoverOrder()

Set load balancing policy to used explicit failover order.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/emergy/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object | ref |
| boolean | Failure | false |

_________________________

