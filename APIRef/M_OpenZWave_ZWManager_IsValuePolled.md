# ZWManager.IsValuePolled Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Test whether the value is currently being polled.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool IsValuePolled(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function IsValuePolled ( 
	id As ZWValueId
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsValuePolled(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value is being polled, false otherwise.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />ValueID<br />