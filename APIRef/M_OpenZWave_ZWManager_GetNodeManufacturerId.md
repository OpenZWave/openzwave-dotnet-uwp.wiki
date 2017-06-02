# ZWManager.GetNodeManufacturerId Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the manufacturer ID of a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetNodeManufacturerId(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Function GetNodeManufacturerId ( 
	homeId As UInteger,
	nodeId As Byte
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetNodeManufacturerId(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string containing the node's manufacturer ID, or an empty string if the manufactuer specific command class is not supported by the device.

## Remarks
The manufacturer ID is a four digit hex code and would normally be handled by the Manufacturer Specific commmand class, but not all devices support it. Although the value reported by this method will be an empty string if the command class is not supported and cannot be set by the user, the manufacturer ID is still stored with the node data (rather than being reported via a command class Value object) to retain a consistent approach with the other manufacturer specific data.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNodeProductType">ZWManager.GetNodeProductType(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeProductId">ZWManager.GetNodeProductId(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeManufacturerName">ZWManager.GetNodeManufacturerName(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeProductName">ZWManager.GetNodeProductName(UInt32, Byte)</a><br />