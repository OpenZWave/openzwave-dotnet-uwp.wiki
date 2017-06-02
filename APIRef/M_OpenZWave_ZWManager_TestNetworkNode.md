# ZWManager.TestNetworkNode Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Test network node.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void TestNetworkNode(
	uint homeId,
	byte nodeId,
	uint count
)
```

**VB**<br />
``` VB
Public Sub TestNetworkNode ( 
	homeId As UInteger,
	nodeId As Byte,
	count As UInteger
)
```

**C++**<br />
``` C++
public:
virtual void TestNetworkNode(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned int count
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller to be reset.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="nodeId"/> documentation for "M:OpenZWave.ZWManager.TestNetworkNode(System.UInt32,System.Byte,System.UInt32)"\]</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />This is the number of test messages to send.</dd></dl>

## Remarks
Sends a series of messages to a network node for testing network reliability.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_TestNetwork">ZWManager.TestNetwork(UInt32, UInt32)</a><br />