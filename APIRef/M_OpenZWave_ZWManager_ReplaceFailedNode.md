# ZWManager.ReplaceFailedNode Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Replace a failed device with another.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool ReplaceFailedNode(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function ReplaceFailedNode ( 
	homeId As UInteger,
	nodeId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool ReplaceFailedNode(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />the ID of the Failed Node</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the ReplaceFailedNode Command was send succesfully to the Controller

## Remarks

If the node is not in the controller's failed nodes list, or the node responds, this command will fail.

You can check if a Node is in the Controllers Failed node list by using the HasNodeFailed method

Results of the ReplaceFailedNode Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_HasNodeFailed">ZWManager.HasNodeFailed(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_CancelControllerCommand">ZWManager.CancelControllerCommand(UInt32)</a><br />