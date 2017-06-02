# ZWManager.IsBridgeController Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Query if the controller is using the bridge controller library.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool IsBridgeController(
	uint homeId
)
```

**VB**<br />
``` VB
Public Function IsBridgeController ( 
	homeId As UInteger
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsBridgeController(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The Home ID of the Z-Wave controller.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if it is a bridge controller, false if not.

## Remarks
A bridge controller is able to create virtual nodes that can be associated with other controllers to enable events to be passed on.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />