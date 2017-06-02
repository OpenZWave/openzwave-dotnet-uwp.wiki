# ZWManager.GetNodeNeighbors Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "M:OpenZWave.ZWManager.GetNodeNeighbors(System.UInt32,System.Byte,System.Byte[]@)"\]

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public uint GetNodeNeighbors(
	uint homeId,
	byte nodeId,
	out byte[] o_associations
)
```

**VB**<br />
``` VB
Public Function GetNodeNeighbors ( 
	homeId As UInteger,
	nodeId As Byte,
	<OutAttribute> ByRef o_associations As Byte()
) As UInteger
```

**C++**<br />
``` C++
public:
virtual unsigned int GetNodeNeighbors(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[OutAttribute] array<unsigned char>^% o_associations
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="homeId"/> documentation for "M:OpenZWave.ZWManager.GetNodeNeighbors(System.UInt32,System.Byte,System.Byte[]@)"\]</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="nodeId"/> documentation for "M:OpenZWave.ZWManager.GetNodeNeighbors(System.UInt32,System.Byte,System.Byte[]@)"\]</dd><dt>o_associations</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />\[Missing <param name="o_associations"/> documentation for "M:OpenZWave.ZWManager.GetNodeNeighbors(System.UInt32,System.Byte,System.Byte[]@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWManager.GetNodeNeighbors(System.UInt32,System.Byte,System.Byte[]@)"\]

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />