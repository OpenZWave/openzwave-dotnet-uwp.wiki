# ZWManager.RemoveDriver Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes the driver for a Z-Wave controller, and closes the serial port.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RemoveDriver(
	string serialPortName
)
```

**VB**<br />
``` VB
Public Function RemoveDriver ( 
	serialPortName As String
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveDriver(
	[InAttribute] String^ serialPortName
) sealed
```


#### Parameters
&nbsp;<dl><dt>serialPortName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The same string as was passed in the original call to AddDriver.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the driver was removed, false if it could not be found.

## Remarks
Drivers do not need to be explicitly removed before calling Destroy - this is handled automatically.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_Destroy">ZWManager.Destroy()</a><br />[!:AddDriver(serialPortName)]<br />