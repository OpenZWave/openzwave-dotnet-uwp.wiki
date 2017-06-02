# ZWManager.CreateNewPrimary Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Create a new primary controller when old primary fails. Requires SUC.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool CreateNewPrimary(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function CreateNewPrimary ( 
	homeId As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CreateNewPrimary(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the CreateNewPrimary Command was send succesfully to the Controller

## Remarks

This command Creates a new Primary Controller when the Old Primary has Failed. Requires a SUC on the network to function

Results of the CreateNewPrimary Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_CancelControllerCommand">ZWManager.CancelControllerCommand(UInt32)</a><br />