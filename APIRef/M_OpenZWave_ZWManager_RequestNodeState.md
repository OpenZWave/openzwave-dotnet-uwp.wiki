# ZWManager.RequestNodeState Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Trigger the fetching of session and dynamic value data for a node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void RequestNodeState(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Sub RequestNodeState ( 
	homeId As UInteger,
	nodeId As Byte
)
```

**C++**<br />
``` C++
public:
virtual void RequestNodeState(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd></dl>

#### Return Value
Type: <br />True if the request was sent successfully.

## Remarks
Causes the node's values to be requested from the Z-Wave network.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />