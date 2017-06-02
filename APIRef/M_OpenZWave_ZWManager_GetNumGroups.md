# ZWManager.GetNumGroups Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the number of association groups reported by this node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte GetNumGroups(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function GetNumGroups ( 
	homeId As UInteger,
	nodeId As Byte
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetNumGroups(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node whose groups we are interested in.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />The number of groups.

## Remarks
In Z-Wave, groups are numbered starting from one. For example, if a call to GetNumGroups returns 4, the _groupIdx value to use in calls to GetAssociations, AddAssociation and RemoveAssociation will be a number between 1 and 4.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />ZWManager.GetAssociations(UInt32, Byte, Byte, Byte[]*)<br /><a href="M_OpenZWave_ZWManager_AddAssociation">ZWManager.AddAssociation(UInt32, Byte, Byte, Byte)</a><br /><a href="M_OpenZWave_ZWManager_RemoveAssociation">ZWManager.RemoveAssociation(UInt32, Byte, Byte, Byte)</a><br />