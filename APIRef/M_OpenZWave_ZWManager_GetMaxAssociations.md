# ZWManager.GetMaxAssociations Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the maximum number of associations for a group.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte GetMaxAssociations(
	uint homeId,
	byte nodeId,
	byte groupIdx
)
```

**VB**<br />
``` VB
Public Function GetMaxAssociations ( 
	homeId As UInteger,
	nodeId As Byte,
	groupIdx As Byte
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetMaxAssociations(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char groupIdx
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node whose associations we are interested in.</dd><dt>groupIdx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />one-based index of the group (because Z-Wave product manuals use one-based group numbering).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />The maximum number of nodes that can be associated into the group.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNumGroups">ZWManager.GetNumGroups(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_AddAssociation">ZWManager.AddAssociation(UInt32, Byte, Byte, Byte)</a><br /><a href="M_OpenZWave_ZWManager_RemoveAssociation">ZWManager.RemoveAssociation(UInt32, Byte, Byte, Byte)</a><br />