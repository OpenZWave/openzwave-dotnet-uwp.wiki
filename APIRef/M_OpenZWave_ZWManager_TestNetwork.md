# ZWManager.TestNetwork Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Test network.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void TestNetwork(
	uint homeId,
	uint count
)
```

**VB**<br />
``` VB
Public Sub TestNetwork ( 
	homeId As UInteger,
	count As UInteger
)
```

**C++**<br />
``` C++
public:
virtual void TestNetwork(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned int count
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller to be reset.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />This is the number of test messages to send.</dd></dl>

## Remarks
Sends a series of messages to every node on the network for testing network reliability.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />ZWManager.TestNetwork(UInt32, UInt32)<br />