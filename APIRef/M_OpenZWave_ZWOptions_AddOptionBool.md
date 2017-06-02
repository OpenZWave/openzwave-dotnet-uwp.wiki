# ZWOptions.AddOptionBool Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Add a boolean option to the program.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool AddOptionBool(
	string _name,
	bool _default
)
```

**VB**<br />
``` VB
Public Function AddOptionBool ( 
	_name As String,
	_default As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool AddOptionBool(
	[InAttribute] String^ _name, 
	[InAttribute] bool _default
) sealed
```


#### Parameters
&nbsp;<dl><dt>_name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the name of the option. Option names are case insensitive and must be unique.</dd><dt>_default</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />the default value for this option.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWOptions.AddOptionBool(System.String,System.Boolean)"\]

## Remarks
Adds an option to the program whose value can then be read from a file or command line. All calls to AddOptionInt must be made before Lock.

## See Also


#### Reference
<a href="T_OpenZWave_ZWOptions">ZWOptions Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />ZWOptions.GetOptionAsBool(String, Boolean*)<br />