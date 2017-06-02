# ZWManager.GetControllerNodeId Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the node ID of the Z-Wave controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte GetControllerNodeId(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function GetControllerNodeId ( 
	homeId As UInteger
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetControllerNodeId(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />The node ID of the Z-Wave controller.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />