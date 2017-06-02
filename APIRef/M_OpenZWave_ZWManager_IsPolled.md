# ZWManager.IsPolled Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determine the polling of a device's state.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool IsPolled(
	ZWValueId valueId
)
```

**VB**<br />
``` VB
Public Function IsPolled ( 
	valueId As ZWValueId
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsPolled(
	[InAttribute] ZWValueId^ valueId
) sealed
```


#### Parameters
&nbsp;<dl><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The ID of the value to check polling.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if polling is active.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />