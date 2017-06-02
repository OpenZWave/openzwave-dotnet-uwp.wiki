# ZWOptions.AddOptionString Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Add a string option to the program.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool AddOptionString(
	string _name,
	string _default,
	bool _append
)
```

**VB**<br />
``` VB
Public Function AddOptionString ( 
	_name As String,
	_default As String,
	_append As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool AddOptionString(
	[InAttribute] String^ _name, 
	[InAttribute] String^ _default, 
	[InAttribute] bool _append
) sealed
```


#### Parameters
&nbsp;<dl><dt>_name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the name of the option. Option names are case insensitive and must be unique.</dd><dt>_default</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the default value for this option.</dd><dt>_append</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Setting append to true will cause values read from the command line or XML file to be concatenated into a comma delimited list. If _append is false, newer values will overwrite older ones.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWOptions.AddOptionString(System.String,System.String,System.Boolean)"\]

## Remarks
Adds an option to the program whose value can then be read from a file or command line. All calls to AddOptionString must be made before Lock.

## See Also


#### Reference
<a href="T_OpenZWave_ZWOptions">ZWOptions Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />ZWOptions.GetOptionAsString(String, String*)<br />