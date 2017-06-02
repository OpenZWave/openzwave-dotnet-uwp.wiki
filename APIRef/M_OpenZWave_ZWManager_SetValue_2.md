# ZWManager.SetValue Method (ZWValueId, Int16)
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the value of a 16-bit signed integer.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetValue(
	ZWValueId id,
	short value
)
```

**VB**<br />
``` VB
Public Function SetValue ( 
	id As ZWValueId,
	value As Short
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetValue(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] short value
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the integer value.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />The new value of the integer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value was set. Returns false if the value is not a ZWValueID::ValueType_Short. The type can be tested with a call to ZWValueID::GetType

## Remarks
Due to the possibility of a device being asleep, the command is assumed to suceeed, and the value held by the node is updated directly. This will be reverted by a future status message from the device if the Z-Wave message actually failed to get through. Notification callbacks will be sent in both cases.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_SetValue">SetValue Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />