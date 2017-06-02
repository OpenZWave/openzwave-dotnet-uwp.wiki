# ZWManager.SetValueLabel Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the user-friendly label for the value.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetValueLabel(
	ZWValueId id,
	string value
)
```

**VB**<br />
``` VB
Public Sub SetValueLabel ( 
	id As ZWValueId,
	value As String
)
```

**C++**<br />
``` C++
public:
virtual void SetValueLabel(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] String^ value
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the value.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new value of the label.</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />