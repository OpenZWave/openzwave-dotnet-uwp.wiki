# ZWManager.GetSendQueueCount Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get count of messages in the outgoing send queue.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public int GetSendQueueCount(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function GetSendQueueCount ( 
	homeId As UInteger
) As Integer
```

**C++**<br />
``` C++
public:
virtual int GetSendQueueCount(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />a integer message count

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />