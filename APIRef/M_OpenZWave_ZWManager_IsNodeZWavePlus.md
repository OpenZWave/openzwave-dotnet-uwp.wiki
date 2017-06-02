# ZWManager.IsNodeZWavePlus Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Is this a ZWave+ Supported Node?

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool IsNodeZWavePlus(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function IsNodeZWavePlus ( 
	homeId As UInteger,
	nodeId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsNodeZWavePlus(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If this node is a Z-Wave Plus Node

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />