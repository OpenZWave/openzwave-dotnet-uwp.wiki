# ZWManager.AddDriver Method (String, ZWControllerInterface)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a new driver for a Z-Wave controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool AddDriver(
	string serialPortName,
	ZWControllerInterface interfaceType
)
```

**VB**<br />
``` VB
Public Function AddDriver ( 
	serialPortName As String,
	interfaceType As ZWControllerInterface
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool AddDriver(
	[InAttribute] String^ serialPortName, 
	[InAttribute] ZWControllerInterface interfaceType
) sealed
```


#### Parameters
&nbsp;<dl><dt>serialPortName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string used to open the serial port, for example "\\.\COM3".</dd><dt>interfaceType</dt><dd>Type: <a href="T_OpenZWave_ZWControllerInterface">OpenZWave.ZWControllerInterface</a><br />Specifies whether this is a serial or HID interface (default is serial).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if a new driver was created, false if a driver for the controller already exists.

## Remarks
This method creates a Driver object for handling communications with a single Z-Wave controller. In the background, the driver first tries to read configuration data saved during a previous run. It then queries the controller directly for any missing information, and a refresh of the list of nodes that it controls. Once this information has been received, a DriverReady notification callback is sent, containing the Home ID of the controller. This Home ID is required by most of the OpenZWave Manager class methods.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_AddDriver">AddDriver Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />[!:Create]<br />[!:Get]<br /><a href="M_OpenZWave_ZWManager_RemoveDriver">ZWManager.RemoveDriver(String)</a><br />