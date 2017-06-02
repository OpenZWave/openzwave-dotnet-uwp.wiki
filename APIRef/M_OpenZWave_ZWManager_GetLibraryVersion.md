# ZWManager.GetLibraryVersion Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the version of the Z-Wave API library used by a controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetLibraryVersion(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function GetLibraryVersion ( 
	homeId As UInteger
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetLibraryVersion(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />a string containing the library version. For example, "Z-Wave 2.48".

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />