# ZWManager Class
 _**\[This is preliminary documentation and is subject to change.\]**_

The main public interface to OpenZWave.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;OpenZWave.ZWManager<br />
**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public sealed class ZWManager
```

**VB**<br />
``` VB
Public NotInheritable Class ZWManager
```

**C++**<br />
``` C++
public ref class ZWManager sealed
```

The ZWManager type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_OpenZWave_ZWManager_Instance">Instance</a></td><td>
Gets a reference to the single ZWManager instance</td></tr></table>&nbsp;
<a href="#zwmanager-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ActivateScene">ActivateScene</a></td><td>
Activate given scene to perform all its actions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddAssociation">AddAssociation</a></td><td>
Adds a node to an association group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddDriver">AddDriver(String)</a></td><td>
Creates a new driver for a Z-Wave controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddDriver_1">AddDriver(String, ZWControllerInterface)</a></td><td>
Creates a new driver for a Z-Wave controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddNode">AddNode</a></td><td>
Start the Inclusion Process to add a Node to the Network.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue">AddSceneValue(Byte, ZWValueId, Boolean)</a></td><td>
Add a bool Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue_1">AddSceneValue(Byte, ZWValueId, Byte)</a></td><td>
Add a byte Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue_2">AddSceneValue(Byte, ZWValueId, Int16)</a></td><td>
Add a 16-bit signed integer Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue_3">AddSceneValue(Byte, ZWValueId, Int32)</a></td><td>
Add a 32-bit signed integer Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue_4">AddSceneValue(Byte, ZWValueId, Single)</a></td><td>
Add a decimal Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValue_5">AddSceneValue(Byte, ZWValueId, String)</a></td><td>
Add a string Value ID to an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValueListSelection">AddSceneValueListSelection(Byte, ZWValueId, Int32)</a></td><td>
Add the selected item list Value ID to an existing scene (as a integer).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AddSceneValueListSelection_1">AddSceneValueListSelection(Byte, ZWValueId, String)</a></td><td>
Add the selected item list Value ID to an existing scene (as a string).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_AssignReturnRoute">AssignReturnRoute</a></td><td>
Ask a Node to update its update its Return Route to the Controller</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_CancelControllerCommand">CancelControllerCommand</a></td><td>
Cancels any in-progress command running on a controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ClearSwitchPoints">ClearSwitchPoints</a></td><td>
Clears all switch points from the schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_CreateButton">CreateButton</a></td><td>
Create a handheld button id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_CreateNewPrimary">CreateNewPrimary</a></td><td>
Create a new primary controller when old primary fails. Requires SUC.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_CreateScene">CreateScene</a></td><td>
Create a new Scene passing in Scene ID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_DeleteAllReturnRoutes">DeleteAllReturnRoutes</a></td><td>
Ask a Node to delete all Return Route.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_DeleteButton">DeleteButton</a></td><td>
Delete a handheld button id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_Destroy">Destroy</a></td><td>
Deletes the Manager and cleans up any associated objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_DisablePoll">DisablePoll</a></td><td>
Disable the polling of a device's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_EnablePoll">EnablePoll(ZWValueId)</a></td><td>
Enable the polling of a device's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_EnablePoll_1">EnablePoll(ZWValueId, Byte)</a></td><td>
Enable the polling of a device's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetAllScenes">GetAllScenes</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetAssociations">GetAssociations</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetControllerInterfaceType">GetControllerInterfaceType</a></td><td>
Obtain controller interface type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetControllerNodeId">GetControllerNodeId</a></td><td>
Get the node ID of the Z-Wave controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetControllerPath">GetControllerPath</a></td><td>
Obtain controller interface path</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetLibraryTypeName">GetLibraryTypeName</a></td><td>
Get a string containing the Z-Wave API library type used by a controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetLibraryVersion">GetLibraryVersion</a></td><td>
Get the version of the Z-Wave API library used by a controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetLoggingState">GetLoggingState</a></td><td>
Gets the current library logging state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetMaxAssociations">GetMaxAssociations</a></td><td>
Gets the maximum number of associations for a group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeBasic">GetNodeBasic</a></td><td>
Get a node's "basic" type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeClassInformation">GetNodeClassInformation</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeGeneric">GetNodeGeneric</a></td><td>
Get a node's "generic" type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeLocation">GetNodeLocation</a></td><td>
Get the location of a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeManufacturerId">GetNodeManufacturerId</a></td><td>
Get the manufacturer ID of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeManufacturerName">GetNodeManufacturerName</a></td><td>
Get the manufacturer name of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeMaxBaudRate">GetNodeMaxBaudRate</a></td><td>
Get the maximum baud rate of a node's communications</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeName">GetNodeName</a></td><td>
Get the name of a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeNeighbors">GetNodeNeighbors</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeProductId">GetNodeProductId</a></td><td>
Get the product ID of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeProductName">GetNodeProductName</a></td><td>
Get the product name of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeProductType">GetNodeProductType</a></td><td>
Get the product type of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeQueryStage">GetNodeQueryStage</a></td><td>
Get whether the node's query stage as a string</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeSecurity">GetNodeSecurity</a></td><td>
Get the security byte for a node. Bit meanings are still to be determined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeSpecific">GetNodeSpecific</a></td><td>
Get a node's "specific" type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeType">GetNodeType</a></td><td>
Get a human-readable label describing the node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNodeVersion">GetNodeVersion</a></td><td>
Get the version number of a node</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNumGroups">GetNumGroups</a></td><td>
Gets the number of association groups reported by this node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNumScenes">GetNumScenes</a></td><td>
Gets the number of scenes that have been defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetNumSwitchPoints">GetNumSwitchPoints</a></td><td>
Get the number of switch points defined in a schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetPollIntensity">GetPollIntensity</a></td><td>
Get the polling intensity of a device's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetPollInterval">GetPollInterval</a></td><td>
Get the time period between polls of a node's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetSceneLabel">GetSceneLabel</a></td><td>
Returns a label for the particular scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetSendQueueCount">GetSendQueueCount</a></td><td>
Get count of messages in the outgoing send queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetSucNodeId">GetSucNodeId</a></td><td>
Get the node ID of the Static Update Controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetSwitchPoint">GetSwitchPoint</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueAsBool">GetValueAsBool</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueAsByte">GetValueAsByte</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueAsInt">GetValueAsInt</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueAsShort">GetValueAsShort</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueAsString">GetValueAsString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueHelp">GetValueHelp</a></td><td>
Gets a help string describing the value's purpose and usage.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueLabel">GetValueLabel</a></td><td>
Gets the user-friendly label for the value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueListItems">GetValueListItems</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueListSelection">GetValueListSelection(ZWValueId, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueListSelection_1">GetValueListSelection(ZWValueId, String)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueListValues">GetValueListValues</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetValueUnits">GetValueUnits</a></td><td>
Gets the units that the value is measured in.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_GetVersionAsString">GetVersionAsString</a></td><td>
Get the Version Number of OZW as a string</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_HasNodeFailed">HasNodeFailed</a></td><td>
Check if the Controller Believes a Node has Failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_HealNetwork">HealNetwork</a></td><td>
Heal network by requesting node's rediscover their neighbors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_HealNetworkNode">HealNetworkNode</a></td><td>
Heal network node by requesting the node rediscover their neighbors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_Initialize">Initialize</a></td><td>
Creates the Manager singleton object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsBridgeController">IsBridgeController</a></td><td>
Query if the controller is using the bridge controller library.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeAwake">IsNodeAwake</a></td><td>
Get whether the node is awake or asleep</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeBeamingDevice">IsNodeBeamingDevice</a></td><td>
Get whether the node is a beam capable device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeFailed">IsNodeFailed</a></td><td>
Get whether the node is working or has failed</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeFrequentListeningDevice">IsNodeFrequentListeningDevice</a></td><td>
Get whether the node is a frequent listening device that goes to sleep but can be woken up by a beam. Useful to determine node and controller consistency.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeInfoReceived">IsNodeInfoReceived</a></td><td>
Get whether the node information has been received</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeListeningDevice">IsNodeListeningDevice</a></td><td>
Get whether the node is a listening device that does not go to sleep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeRoutingDevice">IsNodeRoutingDevice</a></td><td>
Get whether the node is a routing device that passes messages to other nodes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeSecurityDevice">IsNodeSecurityDevice</a></td><td>
Get the security attribute for a node. True if node supports security features.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsNodeZWavePlus">IsNodeZWavePlus</a></td><td>
Is this a ZWave+ Supported Node?</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsPolled">IsPolled</a></td><td>
Determine the polling of a device's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsPrimaryController">IsPrimaryController</a></td><td>
Query if the controller is a primary controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsStaticUpdateController">IsStaticUpdateController</a></td><td>
Query if the controller is a static update controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsValuePolled">IsValuePolled</a></td><td>
Test whether the value is currently being polled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsValueReadOnly">IsValueReadOnly</a></td><td>
Test whether the value is read-only.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_IsValueSet">IsValueSet</a></td><td>
Test whether the value has been set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_LogDriverStatistics">LogDriverStatistics</a></td><td>
Sends current driver statistics to the log file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_PressButton">PressButton</a></td><td>
Starts an activity in a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ReceiveConfiguration">ReceiveConfiguration</a></td><td>
Receive network configuration information from primary controller. Requires secondary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RefreshNodeInfo">RefreshNodeInfo</a></td><td>
Trigger the fetching of fixed data about a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RefreshValue">RefreshValue</a></td><td>
Refreshes the specified value from the Z-Wave network.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ReleaseButton">ReleaseButton</a></td><td>
Stops an activity in a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveAssociation">RemoveAssociation</a></td><td>
Removes a node from an association group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveDriver">RemoveDriver</a></td><td>
Removes the driver for a Z-Wave controller, and closes the serial port.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveFailedNode">RemoveFailedNode</a></td><td>
Remove a Failed Device from the Z-Wave Network</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveNode">RemoveNode</a></td><td>
Remove a Device from the Z-Wave Network</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveScene">RemoveScene</a></td><td>
Remove an existing Scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveSceneValue">RemoveSceneValue</a></td><td>
Remove the Value ID from an existing scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RemoveSwitchPoint">RemoveSwitchPoint</a></td><td>
Remove a switch point from the schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ReplaceFailedNode">ReplaceFailedNode</a></td><td>
Replace a failed device with another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ReplicationSend">ReplicationSend</a></td><td>
Send information from primary to secondary</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestAllConfigParams">RequestAllConfigParams</a></td><td>
Request the values of all known configurable parameters from a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestConfigParam">RequestConfigParam</a></td><td>
Request the value of a configurable parameter from a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestNetworkUpdate">RequestNetworkUpdate</a></td><td>
Update the controller with network information from the SUC/SIS.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestNodeDynamic">RequestNodeDynamic</a></td><td>
Trigger the fetching of just the dynamic value data for a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestNodeNeighborUpdate">RequestNodeNeighborUpdate</a></td><td>
Ask a Node to update its Neighbor Tables</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_RequestNodeState">RequestNodeState</a></td><td>
Trigger the fetching of session and dynamic value data for a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_ResetController">ResetController</a></td><td>
Hard Reset a PC Z-Wave Controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneExists">SceneExists</a></td><td>
Check if a Scene ID is defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueAsBool">SceneGetValueAsBool</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueAsByte">SceneGetValueAsByte</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueAsInt">SceneGetValueAsInt</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueAsShort">SceneGetValueAsShort</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueAsString">SceneGetValueAsString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueListSelection">SceneGetValueListSelection(Byte, ZWValueId, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValueListSelection_1">SceneGetValueListSelection(Byte, ZWValueId, String)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SceneGetValues">SceneGetValues</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SendNodeInformation">SendNodeInformation</a></td><td>
Send a NIF frame from the Controller to a Node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetChangeVerified">SetChangeVerified</a></td><td>
Sets a flag indicating whether value changes noted upon a refresh should be verified. If so, the library will immediately refresh the value a second time whenever a change is observed. This helps to filter out spurious data reported occasionally by some devices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetConfigParam">SetConfigParam</a></td><td>
Set the value of a configurable parameter in a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetLogFileName">SetLogFileName</a></td><td>
Sets the current library log file name to a new name</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetLoggingState">SetLoggingState</a></td><td>
Sets the library logging state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetNodeLocation">SetNodeLocation</a></td><td>
Set the location of a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetNodeManufacturerName">SetNodeManufacturerName</a></td><td>
Set the manufacturer name of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetNodeName">SetNodeName</a></td><td>
Set the name of a node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetNodeProductName">SetNodeProductName</a></td><td>
Set the product name of a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetPollIntensity">SetPollIntensity</a></td><td>
Set the frequency of polling (0=none, 1=every time through the list, 2-every other time, etc)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetPollInterval">SetPollInterval</a></td><td>
Set the time period between polls of a node's state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneLabel">SetSceneLabel</a></td><td>
Sets a label for the particular scene.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue">SetSceneValue(Byte, ZWValueId, Boolean)</a></td><td>
Set a bool Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue_1">SetSceneValue(Byte, ZWValueId, Byte)</a></td><td>
Set a byte Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue_2">SetSceneValue(Byte, ZWValueId, Int16)</a></td><td>
Set a 16-bit integer Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue_3">SetSceneValue(Byte, ZWValueId, Int32)</a></td><td>
Set a 32-bit signed integer Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue_4">SetSceneValue(Byte, ZWValueId, Single)</a></td><td>
Set a decimal Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValue_5">SetSceneValue(Byte, ZWValueId, String)</a></td><td>
Set a string Value ID to an existing scene's ValueID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValueListSelection">SetSceneValueListSelection(Byte, ZWValueId, Int32)</a></td><td>
Set the list selected item Value ID to an existing scene's ValueID (as a integer).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSceneValueListSelection_1">SetSceneValueListSelection(Byte, ZWValueId, String)</a></td><td>
Set the list selected item Value ID to an existing scene's ValueID (as a string).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetSwitchPoint">SetSwitchPoint</a></td><td>
Set a switch point in the schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue">SetValue(ZWValueId, Boolean)</a></td><td>
Sets the state of a bool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue_1">SetValue(ZWValueId, Byte)</a></td><td>
Sets the value of a byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue_2">SetValue(ZWValueId, Int16)</a></td><td>
Sets the value of a 16-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue_3">SetValue(ZWValueId, Int32)</a></td><td>
Sets the value of a 32-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue_4">SetValue(ZWValueId, Single)</a></td><td>
Sets the value of a decimal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValue_5">SetValue(ZWValueId, String)</a></td><td>
Sets the value from a string, regardless of type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValueLabel">SetValueLabel</a></td><td>
Sets the user-friendly label for the value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SetValueListSelection">SetValueListSelection</a></td><td>
Sets the selected item in a list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SoftReset">SoftReset</a></td><td>
Soft Reset a PC Z-Wave Controller.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SwitchAllOff">SwitchAllOff</a></td><td>
Switch all devices off.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_SwitchAllOn">SwitchAllOn</a></td><td>
Switch all devices on.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_TestNetwork">TestNetwork</a></td><td>
Test network.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_TestNetworkNode">TestNetworkNode</a></td><td>
Test network node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_TransferPrimaryRole">TransferPrimaryRole</a></td><td>
Add a new controller to the network and make it the primary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWManager_WriteConfig">WriteConfig</a></td><td>
Saves the configuration of a PC Controller's Z-Wave network to the application's user data folder.</td></tr></table>&nbsp;
<a href="#zwmanager-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_OpenZWave_ZWManager_NotificationReceived">NotificationReceived</a></td><td>
Event fired when a notification is received from the controller or a node</td></tr></table>&nbsp;
<a href="#zwmanager-class">Back to Top</a>

## Remarks

A singleton class providing the main public interface to OpenZWave. The Manager class exposes all the functionality required to add Z-Wave support to an application. It handles the sending and receiving of Z-Wave messages as well as the configuration of a Z-Wave network and its devices, freeing the library user from the burden of learning the low-level details of the Z-Wave protocol.

All Z-Wave functionality is accessed via the Manager class. While this does not make for the most efficient code structure, it does enable the library to handle potentially complex and hard-to-debug issues such as multi-threading and object lifespans behind the scenes. Application development is therefore simplified and less prone to bugs.

There can be only one instance of the Manager class, and all applications will start by calling Manager::Create static method to create that instance. From then on, a call to the Manager::Get static method will return the pointer to the Manager object. On application exit, Manager::Destroy should be called to allow OpenZWave to clean up and delete any other objects it has created.

Once the Manager has been created, a call should be made to Manager::AddWatcher to install a notification callback handler. This handler will receive notifications of Z-Wave network changes and updates to device values, and is an essential element of OpenZWave.

Next, a call should be made to Manager::AddDriver for each Z-Wave controller attached to the PC. Each Driver will handle the sending and receiving of messages for all the devices in its controller's Z-Wave network. The Driver will read any previously saved configuration and then query the Z-Wave controller for any missing information. Once that process is complete, a DriverReady notification callback will be sent containing the Home ID of the controller, which is required by most of the other Manager class methods.

[After the DriverReady notification is sent, the Driver will poll each node on the network to update information about each node. After all "awake" nodes have been polled, an "AllAwakeNodesQueried" notification is sent. This is when a client application can expect all of the node information (both static information, like the physical device's capabilities, session information (like [associations and/or names] and dynamic information (like temperature or on/off state) to be available. Finally, after all nodes (whether listening or sleeping) have been polled, an "AllNodesQueried" notification is sent.]


## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />