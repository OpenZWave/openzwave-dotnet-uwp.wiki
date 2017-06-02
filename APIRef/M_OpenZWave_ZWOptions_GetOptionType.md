# ZWOptions.GetOptionType Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the type of value stored in an option.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public ZWOptionType GetOptionType(
	string _name
)
```

**VB**<br />
``` VB
Public Function GetOptionType ( 
	_name As String
) As ZWOptionType
```

**C++**<br />
``` C++
public:
virtual ZWOptionType GetOptionType(
	[InAttribute] String^ _name
) sealed
```


#### Parameters
&nbsp;<dl><dt>_name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the name of the option. Option names are case insensitive.</dd></dl>

#### Return Value
Type: <a href="T_OpenZWave_ZWOptionType">ZWOptionType</a><br />An enum value representing the type of the option value. If the option does not exist, OptionType_Invalid is returned.

## See Also


#### Reference
<a href="T_OpenZWave_ZWOptions">ZWOptions Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />