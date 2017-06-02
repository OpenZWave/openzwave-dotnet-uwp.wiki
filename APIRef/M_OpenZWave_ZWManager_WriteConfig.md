# ZWManager.WriteConfig Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Saves the configuration of a PC Controller's Z-Wave network to the application's user data folder.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void WriteConfig(
	uint homeId
)
```

**VB**<br />
``` VB
Public Sub WriteConfig ( 
	homeId As UInteger
)
```

**C++**<br />
``` C++
public:
virtual void WriteConfig(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller to save.</dd></dl>

## Remarks
This method does not normally need to be called, since OpenZWave will save the state automatically during the shutdown process. It is provided here only as an aid to development. The configuration of each PC Controller's Z-Wave network is stored in a separate file. The filename consists of the 8 digit hexadecimal version of the controller's Home ID, prefixed with the string 'zwcfg_'. This convention allows OpenZWave to find the correct configuration file for a controller, even if it is attached to a different serial port.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />