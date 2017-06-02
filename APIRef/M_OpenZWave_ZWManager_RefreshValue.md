# ZWManager.RefreshValue Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Refreshes the specified value from the Z-Wave network.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RefreshValue(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function RefreshValue ( 
	id As ZWValueId
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RefreshValue(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value to be refreshed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the driver and node were found; false otherwise

## Remarks
A call to this function causes the library to send a message to the network to retrieve the current value of the specified ValueID (just like a poll, except only one-time, not recurring).

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />