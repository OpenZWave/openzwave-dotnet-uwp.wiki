# ZWManager.SetValue Method (ZWValueId, Single)
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the value of a decimal.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetValue(
	ZWValueId id,
	float value
)
```

**VB**<br />
``` VB
Public Function SetValue ( 
	id As ZWValueId,
	value As Single
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetValue(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] float value
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the decimal value.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The new value of the decimal.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value was set. Returns false if the value is not a ZWValueID::ValueType_Decimal. The type can be tested with a call to ZWValueID::GetType

## Remarks
It is usually better to handle decimal values using strings rather than floats, to avoid floating point accuracy issues. Due to the possibility of a device being asleep, the command is assumed to suceeed, and the value held by the node is updated directly. This will be reverted by a future status message from the device if the Z-Wave message actually failed to get through. Notification callbacks will be sent in both cases.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_SetValue">SetValue Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />