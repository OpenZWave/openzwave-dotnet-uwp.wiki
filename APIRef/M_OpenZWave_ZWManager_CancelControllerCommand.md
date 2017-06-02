# ZWManager.CancelControllerCommand Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Cancels any in-progress command running on a controller.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool CancelControllerCommand(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function CancelControllerCommand ( 
	homeId As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CancelControllerCommand(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a command was running and was cancelled.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />