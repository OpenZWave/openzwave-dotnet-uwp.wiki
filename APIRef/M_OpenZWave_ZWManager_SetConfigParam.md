# ZWManager.SetConfigParam Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Set the value of a configurable parameter in a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetConfigParam(
	uint homeId,
	byte nodeId,
	byte param,
	int value
)
```

**VB**<br />
``` VB
Public Function SetConfigParam ( 
	homeId As UInteger,
	nodeId As Byte,
	param As Byte,
	value As Integer
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetConfigParam(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char param, 
	[InAttribute] int value
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller that manages the node.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The ID of the node to configure.</dd><dt>param</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The index of the parameter.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value to which the parameter should be set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the a message setting the value was sent to the device.

## Remarks
Some devices have various parameters that can be configured to control the device behaviour. These are not reported by the device over the Z-Wave network, but can usually be found in the device's user manual. This method returns immediately, without waiting for confirmation from the device that the change has been made.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_RequestConfigParam">ZWManager.RequestConfigParam(UInt32, Byte, Byte)</a><br />