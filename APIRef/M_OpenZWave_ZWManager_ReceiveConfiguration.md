# ZWManager.ReceiveConfiguration Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Receive network configuration information from primary controller. Requires secondary.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool ReceiveConfiguration(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function ReceiveConfiguration ( 
	homeId As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool ReceiveConfiguration(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The HomeID of the Z-Wave network</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the ReceiveConfiguration Command was send succesfully to the Controller

## Remarks

This command prepares the controller to recieve Network Configuration from a Secondary Controller.

Results of the ReceiveConfiguration Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_CancelControllerCommand">ZWManager.CancelControllerCommand(UInt32)</a><br />