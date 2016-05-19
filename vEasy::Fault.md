F

#####Inheritance


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getMessage()](#getmessage)
* [getType()](#gettype)

_________

###new()

Constructor for [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| SoapFault/LocalizedMethodFault/string | Fault or fault message | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) | [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) object | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getMessage()

Returns the fault message.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Message |  |

_________________________

###getType()

Returns the type of the fault.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Fault](https://github.com/emergy/vEasy/wiki/vEasy::Fault) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | vSphere API fault type or vEasyFault |  |

_________________________

