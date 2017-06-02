# ZWManager.GetValueUnits Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the units that the value is measured in.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetValueUnits(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function GetValueUnits ( 
	id As ZWValueId
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetValueUnits(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The value units.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />