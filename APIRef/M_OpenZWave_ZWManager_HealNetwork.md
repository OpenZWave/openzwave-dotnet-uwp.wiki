# ZWManager.HealNetwork Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Heal network by requesting node's rediscover their neighbors.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void HealNetwork(
	uint homeId,
	bool doRR
)
```

**VB**<br />
``` VB
Public Sub HealNetwork ( 
	homeId As UInteger,
	doRR As Boolean
)
```

**C++**<br />
``` C++
public:
virtual void HealNetwork(
	[InAttribute] unsigned int homeId, 
	[InAttribute] bool doRR
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave network to be healed.</dd><dt>doRR</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Whether to perform return routes initialization.</dd></dl>

## Remarks
Sends a ControllerCommand_RequestNodeNeighborUpdate to every node. Can take a while on larger networks.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />