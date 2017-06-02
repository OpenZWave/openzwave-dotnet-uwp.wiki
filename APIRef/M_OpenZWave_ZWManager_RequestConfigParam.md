# ZWManager.RequestConfigParam Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Request the value of a configurable parameter from a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void RequestConfigParam(
	uint homeId,
	byte nodeId,
	byte param
)
```

**VB**<br />
``` VB
Public Sub RequestConfigParam ( 
	homeId As UInteger,
	nodeId As Byte,
	param As Byte
)
```

**C++**<br />
``` C++
public:
virtual void RequestConfigParam(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char param
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to configure.</dd><dt>param</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The index of the parameter.</dd></dl>

## Remarks

Some devices have various parameters that can be configured to control the device behaviour. These are not reported by the device over the Z-Wave network, but can usually be found in the device's user manual.

This method requests the value of a parameter from the device, and then returns immediately, without waiting for a response. If the parameter index is valid for this device, and the device is awake, the value will eventually be reported via a ValueChanged notification callback. The ValueID reported in the callback will have an index set the same as _param and a command class set to the same value as returned by a call to Configuration::StaticGetCommandClassId.


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_SetConfigParam">ZWManager.SetConfigParam(UInt32, Byte, Byte, Int32)</a><br />ValueID<br />Notification<br />