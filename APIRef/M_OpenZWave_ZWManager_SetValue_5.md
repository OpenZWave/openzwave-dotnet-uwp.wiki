# ZWManager.SetValue Method (ZWValueId, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the value from a string, regardless of type.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetValue(
	ZWValueId id,
	string value
)
```

**VB**<br />
``` VB
Public Function SetValue ( 
	id As ZWValueId,
	value As String
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetValue(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] String^ value
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the integer value.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new value of the string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value was set. Returns false if the value could not be parsed into the correct type for the value.

## Remarks
Due to the possibility of a device being asleep, the command is assumed to suceeed, and the value held by the node is updated directly. This will be reverted by a future status message from the device if the Z-Wave message actually failed to get through. Notification callbacks will be sent in both cases.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_SetValue">SetValue Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />