# ZWValueId Properties
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_OpenZWave_ZWValueId">ZWValueId</a> type exposes the following members.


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
<a href="#zwvalueid-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_OpenZWave_ZWValueId">ZWValueId Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />