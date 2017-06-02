# ZWManager.GetLibraryTypeName Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get a string containing the Z-Wave API library type used by a controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetLibraryTypeName(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function GetLibraryTypeName ( 
	homeId As UInteger
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetLibraryTypeName(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string containing the library type.

## Remarks

The possible library types are:<br /> - Static Controller<br /> - Controller<br /> - Enhanced Slave<br /> - Slave<br /> - Installer<br /> - Routing Slave<br /> - Bridge Controller<br /> - Device Under Test

The controller should never return a slave library type. For a more efficient test of whether a controller is a Bridge Controller, use the IsBridgeController method.


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetLibraryVersion">ZWManager.GetLibraryVersion(UInt32)</a><br /><a href="M_OpenZWave_ZWManager_IsBridgeController">ZWManager.IsBridgeController(UInt32)</a><br />