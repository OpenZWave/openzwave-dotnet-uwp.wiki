# ZWManager.ResetController Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Hard Reset a PC Z-Wave Controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void ResetController(
	uint homeId
)
```

**VB**<br />
``` VB
Public Sub ResetController ( 
	homeId As UInteger
)
```

**C++**<br />
``` C++
public:
virtual void ResetController(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller to be reset.</dd></dl>

## Remarks
Resets a controller and erases its network configuration settings. The controller becomes a primary controller ready to add devices to a new network.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_SoftReset">ZWManager.SoftReset(UInt32)</a><br />