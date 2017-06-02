# ZWManager.AddNode Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Start the Inclusion Process to add a Node to the Network.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool AddNode(
	uint homeId,
	bool doSecurity
)
```

**VB**<br />
``` VB
Public Function AddNode ( 
	homeId As UInteger,
	doSecurity As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool AddNode(
	[InAttribute] unsigned int homeId, 
	[InAttribute] bool doSecurity
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave network where the device should be added.</dd><dt>doSecurity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Whether to initialize the Network Key on the device if it supports the Security CC</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />if the Command was sent succcesfully to the Controller

## Remarks

The Status of the Node Inclusion is communicated via Notifications. Specifically, you should monitor ControllerCommand Notifications.

Results of the AddNode Command will be send as a Notification with the Notification type as Notification::Type_ControllerCommand


## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />