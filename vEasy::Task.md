Representation of vSphere Task.

#####Inheritance

######Extends:

* [vEasy::Object](https://github.com/emergy/vEasy/wiki/vEasy::Object)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getState()](#getstate)
* [getProgress()](#getprogress)
* [getStartTime()](#getstarttime)
* [getDescription()](#getdescription)
* [getCompleteTime()](#getcompletetime)
* [getFault()](#getfault)
* [getFaultMessage()](#getfaultmessage)
* [getFaultType()](#getfaulttype)
* [completedOk()](#completedok)
* [completedFailed()](#completedfailed)
* [waitToComplete()](#waittocomplete)
* [cancel()](#cancel)

_________

###new()

Constructor for [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/emergy/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference or view to a vSphere API Task. | Object identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getState()

Returns task's status.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Status | error/queued/running/success |

_________________________

###getProgress()

Returns the progress percentage of the task.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | percentage | 0-100 |

_________________________

###getStartTime()

Returns the date/time when the task was started.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Date/time |  |

_________________________

###getDescription()

Returns the tasks description.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Description |  |

_________________________

###getCompleteTime()

Returns the date/time when the task was completed.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Date/time |  |
| int | Failure | 0 |

_________________________

###getFault()

Returns the vSphere API fault object if the task has failed.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| LocalizedMethodFault | vSphere API object |  |
| int | Task has not failed | 0 |

_________________________

###getFaultMessage()

Returns the fault message if the task has failed.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Message |  |
| int | Failure | 0 |

_________________________

###getFaultType()

Returns the fault type if the task has failed.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Type |  |
| int | Failure | 0 |

_________________________

###completedOk()

Waits for the task to complete and returns true if task was successfully completed.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |
| int | Timeout for waiting the task to complete, default is 1800 secs. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###completedFailed()

Waits for the task to complete and returns true if task fails to complete.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |
| int | Timeout for waiting the task to complete, default is 1800 secs. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###waitToComplete()

Waits for the task to complete. Tries to cancel task if the timeout value is exceeded.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |
| int | Timeout for waiting the task to complete, default is 1800 secs. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Complete status | success/error |
| int | Timeout exceeded | 0 |

_________________________

###cancel()

Cancels task if possible.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Task](https://github.com/emergy/vEasy/wiki/vEasy::Task) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

