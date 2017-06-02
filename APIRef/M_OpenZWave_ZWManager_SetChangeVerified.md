# ZWManager.SetChangeVerified Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets a flag indicating whether value changes noted upon a refresh should be verified. If so, the library will immediately refresh the value a second time whenever a change is observed. This helps to filter out spurious data reported occasionally by some devices.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetChangeVerified(
	ZWValueId id,
	bool verify
)
```

**VB**<br />
``` VB
Public Sub SetChangeVerified ( 
	id As ZWValueId,
	verify As Boolean
)
```

**C++**<br />
``` C++
public:
virtual void SetChangeVerified(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] bool verify
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value whose changes should or should not be verified.</dd><dt>verify</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, verify changes; if false, don't verify changes.</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />