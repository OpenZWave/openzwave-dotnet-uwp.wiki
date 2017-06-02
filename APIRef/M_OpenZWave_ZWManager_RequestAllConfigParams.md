# ZWManager.RequestAllConfigParams Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Request the values of all known configurable parameters from a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void RequestAllConfigParams(
	uint homeId,
	byte nodeId
)
```

**VB**<br />
``` VB
Public Sub RequestAllConfigParams ( 
	homeId As UInteger,
	nodeId As Byte
)
```

**C++**<br />
``` C++
public:
virtual void RequestAllConfigParams(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to configure.</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_SetConfigParam">ZWManager.SetConfigParam(UInt32, Byte, Byte, Int32)</a><br /><a href="M_OpenZWave_ZWManager_RequestConfigParam">ZWManager.RequestConfigParam(UInt32, Byte, Byte)</a><br />ValueID<br />Notification<br />