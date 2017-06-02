# ZWManager.GetValueHelp Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a help string describing the value's purpose and usage.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetValueHelp(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function GetValueHelp ( 
	id As ZWValueId
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetValueHelp(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The value help text.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />