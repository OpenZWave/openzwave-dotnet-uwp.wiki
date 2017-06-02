# ZWManager.SendNodeInformation Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Send a NIF frame from the Controller to a Node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SendNodeInformation(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function SendNodeInformation ( 
	homeId As UInteger,
	nodeId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SendNodeInformation(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The NodeID of the Node to recieve the NIF</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the sendNIF Command was send succesfully to the Controller

## Remarks

This command send a NIF frame from the Controller to a Node

Results of the AddNode Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />