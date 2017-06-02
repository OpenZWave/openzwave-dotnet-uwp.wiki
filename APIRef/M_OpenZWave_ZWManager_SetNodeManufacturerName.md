# ZWManager.SetNodeManufacturerName Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Set the manufacturer name of a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetNodeManufacturerName(
	uint homeId,
	byte nodeId,
	string manufacturerName
)
```

**VB**<br />
``` VB
Public Sub SetNodeManufacturerName ( 
	homeId As UInteger,
	nodeId As Byte,
	manufacturerName As String
)
```

**C++**<br />
``` C++
public:
virtual void SetNodeManufacturerName(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] String^ manufacturerName
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to query.</dd><dt>manufacturerName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing the node's manufacturer name.</dd></dl>

## Remarks
The manufacturer name would normally be handled by the Manufacturer Specific commmand class, taking the manufacturer ID reported by the device and using it to look up the name from the manufacturer_specific.xml file in the OpenZWave config folder. However, there are some devices that do not support the command class, so to enable the user to manually set the name, it is stored with the node data and accessed via this method rather than being reported via a command class Value object.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNodeManufacturerName">ZWManager.GetNodeManufacturerName(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_GetNodeProductName">ZWManager.GetNodeProductName(UInt32, Byte)</a><br /><a href="M_OpenZWave_ZWManager_SetNodeProductName">ZWManager.SetNodeProductName(UInt32, Byte, String)</a><br />