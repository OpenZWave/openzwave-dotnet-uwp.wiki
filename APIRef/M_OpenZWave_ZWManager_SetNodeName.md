# ZWManager.SetNodeName Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Set the name of a node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetNodeName(
	uint homeId,
	byte nodeId,
	string nodeName
)
```

**VB**<br />
``` VB
Public Sub SetNodeName ( 
	homeId As UInteger,
	nodeId As Byte,
	nodeName As String
)
```

**C++**<br />
``` C++
public:
virtual void SetNodeName(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] String^ nodeName
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd><dt>nodeName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing the node's name.</dd></dl>

## Remarks
The node name is a user-editable label for the node that would normally be handled by the Node Naming commmand class, but many devices do not support it. So that a node can always be named, OpenZWave stores it with the node data, and provides access through this method and GetNodeName, rather than reporting it via a command class Value object. If the device does support the Node Naming command class, the new name will be sent to the node. The maximum length of a node name is 16 characters.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNodeName">ZWManager.GetNodeName(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeLocation">ZWManager.GetNodeLocation(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_SetNodeLocation">ZWManager.SetNodeLocation(UInt32, Byte, String)</a><br />