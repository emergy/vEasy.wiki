Representation of a single VMware vSphere HostSystem's StandardVirtualSwitch.

#####Inheritance


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [name()](#name)
* [getSpec()](#getspec)
* [remove()](#remove)
* [configure()](#configure)
* [setNumberOfPorts()](#setnumberofports)
* [setMtuValue()](#setmtuvalue)
* [addPhysicalNic()](#addphysicalnic)
* [removePhysicalNic()](#removephysicalnic)
* [setPhysicalNicToActive()](#setphysicalnictoactive)
* [setPhysicalNicToStandby()](#setphysicalnictostandby)
* [setPhysicalNicToUnused()](#setphysicalnictounused)
* [setTeamingPolicyOptions()](#setteamingpolicyoptions)
* [enableNotifySwitches()](#enablenotifyswitches)
* [disableNotifySwitches()](#disablenotifyswitches)
* [enableFailback()](#enablefailback)
* [disableFailback()](#disablefailback)
* [setPhysicalNicLoadBalacingToRouteBasedOnIpHash()](#setphysicalnicloadbalacingtoroutebasedoniphash)
* [setPhysicalNicLoadBalacingToRouteBasedOnSourceMacHash()](#setphysicalnicloadbalacingtoroutebasedonsourcemachash)
* [setPhysicalNicLoadBalacingToRouteBasedOnSourcePortId()](#setphysicalnicloadbalacingtoroutebasedonsourceportid)
* [setPhysicalNicLoadBalacingToUseExplicitFailoverOrder()](#setphysicalnicloadbalacingtouseexplicitfailoverorder)
* [setSecurityOptions()](#setsecurityoptions)
* [enablePromiscuousMode()](#enablepromiscuousmode)
* [disablePromiscuousMode()](#disablepromiscuousmode)
* [enableMacAddressChanges()](#enablemacaddresschanges)
* [disableMacAddressChanges()](#disablemacaddresschanges)
* [enableForgedTransmits()](#enableforgedtransmits)
* [disableForgedTransmits()](#disableforgedtransmits)
* [addPortGroup()](#addportgroup)
* [removePortGroup()](#removeportgroup)
* [setPortGroupVlanId()](#setportgroupvlanid)
* [getVmkInterfaceIpAddress()](#getvmkinterfaceipaddress)
* [getVmkInterfaceNetmask()](#getvmkinterfacenetmask)
* [addVmkInterface()](#addvmkinterface)
* [removeVmkInterface()](#removevmkinterface)
* [setVmkInterfaceIpAddress()](#setvmkinterfaceipaddress)
* [enableVmkInterfaceForManagement()](#enablevmkinterfaceformanagement)
* [enableVmkInterfaceForVmotion()](#enablevmkinterfaceforvmotion)
* [enableVmkInterfaceForFaultTolerance()](#enablevmkinterfaceforfaulttolerance)
* [enableVmkInterfaceForVsan()](#enablevmkinterfaceforvsan)
* [disableVmkInterfaceForManagement()](#disablevmkinterfaceformanagement)
* [disableVmkInterfaceForVmotion()](#disablevmkinterfaceforvmotion)
* [disableVmkInterfaceForFaultTolerance()](#disablevmkinterfaceforfaulttolerance)
* [disableVmkInterfaceForVsan()](#disablevmkinterfaceforvsan)

_________

###new()

Constructor for [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::HostSystem](https://github.com/emergy/vEasy/wiki/vEasy::HostSystem) | Host owning to this switch. | Yes |
| string | Name of vSwitch | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) | [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###name()

Returns the name of the StandardVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Name |  |

_________________________

###getSpec()

Returns the vSphere API object HostVirtualSwitchSpec. Mostly used internally.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| HostVirtualSwitchSpec | API object |  |

_________________________

###remove()

Removes the StandardVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###configure()

Internal function. Reconfigures the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| HostVirtualSwitchSpec | API object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setNumberOfPorts()

Changes the number of ports in vSwitch. Reboot is required to the host afterwards.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| int | Number of ports | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setMtuValue()

Changes the MTU used in the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| int | MTU | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###addPhysicalNic()

Adds physical NIC to the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Physical NIC name, i.e. vmnic0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removePhysicalNic()

Removes a physical NIC from the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Physical NIC name, i.e. vmnic0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicToActive()

Sets physical NIC to active interface in vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Physical NIC name, i.e. vmnic0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicToStandby()

Sets physical NIC to standby interface in vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Physical NIC name, i.e. vmnic0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicToUnused()

Sets physical NIC to unused interface in vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Physical NIC name, i.e. vmnic0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setTeamingPolicyOptions()

Function used internally. Changes vSwitch NIC teaming policies.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Teaming option name | Yes |
| string | Teaming option value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableNotifySwitches()

Enables option that causes vSwitch to notify physical switch if a link fails.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableNotifySwitches()

Disables option that causes vSwitch to notify physical switch if a link fails.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableFailback()

Enables option that causes vSwitch to failback to original physical order after link failure.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableFailback()

Disables option that causes vSwitch to failback to original physical order after link failure.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicLoadBalacingToRouteBasedOnIpHash()

Sets load balancing policy to route based on IP hash.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicLoadBalacingToRouteBasedOnSourceMacHash()

Sets load balancing policy to route based on source mac hash.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicLoadBalacingToRouteBasedOnSourcePortId()

Sets load balancing policy to route based on source port ID.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPhysicalNicLoadBalacingToUseExplicitFailoverOrder()

Set load balacing policy to used explicit failover order.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setSecurityOptions()

Function used internally. Changes vSwitch secutity options.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Security option name | Yes |
| string | Security option value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enablePromiscuousMode()

Enables promiscuous mode. All traffic is seen on the ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disablePromiscuousMode()

Disables promiscuous mode. Only traffic meant for the specific ports is seen.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableMacAddressChanges()

Allows MAC address changes in vSwitch ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableMacAddressChanges()

Disallows MAC address changes in vSwitch ports.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableForgedTransmits()

Allows virtual network adapter to send network traffic with a different MAC address than that of the virtual network adapter.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableForgedTransmits()

Disallows virtual network adapter to send network traffic with a different MAC address than that of the virtual network adapter.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###addPortGroup()

Adds new portgroup to the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Portgroup name | Yes |
| int | VLAN ID. Default is 0. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removePortGroup()

Removes portgroup from the vSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Portgroup name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setPortGroupVlanId()

Sets portgroup to use VLAN ID.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Portgroup name | Yes |
| int | VLAN ID. Default is 0. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###getVmkInterfaceIpAddress()

Returns VMKernel Port IPv4 address.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel Port name, i.e. vmk0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | IPv4 address |  |
| int | Failure | 0 |

_________________________

###getVmkInterfaceNetmask()

Returns VMKernel Port netmask.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel Port name, i.e. vmk0 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Netmask |  |
| int | Failure | 0 |

_________________________

###addVmkInterface()

Adds new VMKernel port to the vSwitch (Automatically creates new portgroup required by the VMKernel port). If IP or netmask is not specified, DHCP is used.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | Name of the new Portgroup | Yes |
| int | VLAN ID | Yes |
| string | IPv4 address. | No |
| string | Netmask | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | VMKernel port name, i.e. vmk1. |  |
| int | Failure | 0 |

_________________________

###removeVmkInterface()

Removes VMKernel port from the vSwitch (this will also automatically remove the related Portgroup).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setVmkInterfaceIpAddress()

Sets static IPv4 address to VMKernel port.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1 | Yes |
| string | IPv4 address. | Yes |
| string | Netmask | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableVmkInterfaceForManagement()

Sets VMKernel port to be used for host management.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableVmkInterfaceForVmotion()

Sets VMKernel port to be used for vMotion traffic.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableVmkInterfaceForFaultTolerance()

Sets VMKernel port to be used for Fault Tolerance logging.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###enableVmkInterfaceForVsan()

Sets VMKernel port to be used for VSAN traffic.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableVmkInterfaceForManagement()

Disables VMKernel port's usage for host management.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableVmkInterfaceForVmotion()

Disables VMKernel port's usage for vMotion.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableVmkInterfaceForFaultTolerance()

Disables VMKernel port's usage for Fault Tolerance logging.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableVmkInterfaceForVsan()

Disables VMKernel port's usage for VSAN.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::StandardVirtualSwitch](https://github.com/emergy/vEasy/wiki/vEasy::StandardVirtualSwitch) to make the function call. | Yes |
| string | VMKernel port name, i.e. vmk1. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

