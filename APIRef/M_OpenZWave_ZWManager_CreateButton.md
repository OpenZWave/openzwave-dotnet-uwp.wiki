# ZWManager.CreateButton Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Create a handheld button id.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool CreateButton(
	uint homeId,
	byte nodeId,
	byte buttonid
)
```

**VB**<br />
``` VB
Public Function CreateButton ( 
	homeId As UInteger,
	nodeId As Byte,
	buttonid As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CreateButton(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char buttonid
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />the ID of the Virtual Node</dd><dt>buttonid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="buttonid"/> documentation for "M:OpenZWave.ZWManager.CreateButton(System.UInt32,System.Byte,System.Byte)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the CreateButton Command was send succesfully to the Controller

## Remarks

Only intended for Bridge Firmware Controllers.

Results of the CreateButton Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_CancelControllerCommand">ZWManager.CancelControllerCommand(UInt32)</a><br />