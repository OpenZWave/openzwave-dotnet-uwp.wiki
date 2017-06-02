# ZWManager.IsStaticUpdateController Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Query if the controller is a static update controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool IsStaticUpdateController(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function IsStaticUpdateController ( 
	homeId As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsStaticUpdateController(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if it is a static update controller, false if not.

## Remarks
A Static Update Controller (SUC) is a controller that must never be moved in normal operation and which can be used by other nodes to receive information about network changes.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />