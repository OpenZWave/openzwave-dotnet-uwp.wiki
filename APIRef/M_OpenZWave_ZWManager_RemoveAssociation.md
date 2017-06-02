# ZWManager.RemoveAssociation Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes a node from an association group.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void RemoveAssociation(
	uint homeId,
	byte nodeId,
	byte groupIdx,
	byte targetNodeId
)
```

**VB**<br />
``` VB
Public Sub RemoveAssociation ( 
	homeId As UInteger,
	nodeId As Byte,
	groupIdx As Byte,
	targetNodeId As Byte
)
```

**C++**<br />
``` C++
public:
virtual void RemoveAssociation(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char groupIdx, 
	[InAttribute] unsigned char targetNodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node whose associations are to be changed.</dd><dt>groupIdx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />One-based index of the group (because Z-Wave product manuals use one-based group numbering).</dd><dt>targetNodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Identifier for the node that will be removed from the association group.</dd></dl>

## Remarks
Due to the possibility of a device being asleep, the command is assumed to suceeed, and the association data held in this class is updated directly. This will be reverted by a future Association message from the device if the Z-Wave message actually failed to get through. Notification callbacks will be sent in both cases.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNumGroups">ZWManager.GetNumGroups(UInt32, Byte)</a><br />ZWManager.GetAssociations(UInt32, Byte, Byte, Byte[]*)<br /><a href="M_OpenZWave_ZWManager_AddAssociation">ZWManager.AddAssociation(UInt32, Byte, Byte, Byte)</a><br />