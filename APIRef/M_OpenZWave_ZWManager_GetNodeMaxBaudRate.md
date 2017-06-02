# ZWManager.GetNodeMaxBaudRate Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the maximum baud rate of a node's communications

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public uint GetNodeMaxBaudRate(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function GetNodeMaxBaudRate ( 
	homeId As UInteger,
	nodeId As Byte
) As UInteger
```

**C++**<br />
``` C++
public:
virtual unsigned int GetNodeMaxBaudRate(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />the baud rate in bits per second.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />