# ZWValueId Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Provides a unique ID for a value reported by a Z-Wave device.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;OpenZWave.ZWValueId<br />
**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public sealed class ZWValueId
```

**VB**<br />
``` VB
Public NotInheritable Class ZWValueId
```

**C++**<br />
``` C++
public ref class ZWValueId sealed
```

The ZWValueId type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWValueId__ctor">ZWValueId</a></td><td>
Create a ZWValue ID from its component parts.</td></tr></table>&nbsp;
<a href="#zwvalueid-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_CommandClassId">CommandClassId</a></td><td>
Get the Z-Wave command class that created and manages this value. Knowledge of command classes is not required to use OpenZWave, but this information is exposed in case it is of interest.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_Genre">Genre</a></td><td>
Get the genre of the value. The genre classifies a value to enable low - level system or configuration parameters to be filtered out by the application</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_HomeId">HomeId</a></td><td>
Gets the Home ID of the driver that controls the node containing the value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_Id">Id</a></td><td>
Get a 64Bit Integer that represents this ValueID. This Integer is not guaranteed to be valid across restarts of OpenZWave.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_Index">Index</a></td><td>
Get the value index. The index is used to identify one of multiple values created and managed by a command class. In the case of configurable parameters (handled by the configuration command class), the index is the same as the parameter ID. Knowledge of command classes is not required to use OpenZWave, but this information is exposed in case it is of interest.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_Instance">Instance</a></td><td>
Get the command class instance of this value. It is possible for there to be multiple instances of a command class, although currently it appears that only the SensorMultilevel command class ever does this. Knowledge of instances and command classes is not required to use OpenZWave, but this information is exposed in case it is of interest.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_NodeId">NodeId</a></td><td>
Gets the Node ID of the node containing the value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWValueId_Type">Type</a></td><td>
Get the type of the value. The type describes the data held by the value and enables the user to select the correct value accessor method in the Manager class.</td></tr></table>&nbsp;
<a href="#zwvalueid-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#zwvalueid-class">Back to Top</a>

## Remarks

The ValueID is used to uniquely identify a value reported by a Z-Wave device.

The ID is built by packing various identifying characteristics into a single 32 - bit number - the Z-Wave driver index, device node ID, the command class and command class instance that handles the value, plus an index for the value to distinguish it among all the other values managed by that command class instance.The type (bool, byte, string etc) of the value is also stored.

The packing of the ID is such that a list of Values sorted by ValueID will be in a sensible order for display to the user.


## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />