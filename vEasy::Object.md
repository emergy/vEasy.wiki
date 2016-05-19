This is the base class for certain special classes that are not ManagedEntities.

#####Inheritance

######Extended by:

* [vEasy::CustomValuesManager](https://github.com/emergy/vEasy/wiki/vEasy::CustomValuesManager)
* [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task)

#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [vim()](#vim)
* [getType()](#gettype)
* [getView()](#getview)
* [refresh()](#refresh)

_________

###new()

Constructor for [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference or view to a vSphere API object. | Object identification info | Yes |
| string | Object type, this is needed for inheritance only. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###vim()

Returns the [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object that is related to this object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | ref |

_________________________

###getType()

Returns the Type of the entity.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Type, i.e. customFieldsManager |  |

_________________________

###getView()

Returns the vSphere API client side object of this object. Used internally and can be used to extend the functionalities of vEasy.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| View | Client side object |  |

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

