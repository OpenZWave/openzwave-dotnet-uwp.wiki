# ZWManager.GetNodeLocation Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the location of a node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetNodeLocation(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function GetNodeLocation ( 
	homeId As UInteger,
	nodeId As Byte
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetNodeLocation(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string containing the node's location.

## Remarks
The node location is a user-editable string that would normally be handled by the Node Naming commmand class, but many devices do not support it. So that a node can always report its location, OpenZWave stores it with the node data, and provides access through this method and SetNodeLocation, rather than reporting it via a command class Value object.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_SetNodeLocation">ZWManager.SetNodeLocation(UInt32, Byte, String)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeName">ZWManager.GetNodeName(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_SetNodeName">ZWManager.SetNodeName(UInt32, Byte, String)</a><br />