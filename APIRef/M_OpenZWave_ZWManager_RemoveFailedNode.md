# ZWManager.RemoveFailedNode Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Remove a Failed Device from the Z-Wave Network

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RemoveFailedNode(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function RemoveFailedNode ( 
	homeId As UInteger,
	nodeId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveFailedNode(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network where you want to remove the device</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The NodeID of the Failed Node.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the Command was send succesfully to the Controller

## Remarks

This Command will remove a failed node from the network. The Node should be on the Controllers Failed Node List, otherwise this command will fail. You can use the HasNodeFailed function below to test if the Controller believes the Node has Failed.

The Status of the Node Removal is communicated via Notifications. Specifically, you should monitor ControllerCommand Notifications.

Results of the AddNode Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />