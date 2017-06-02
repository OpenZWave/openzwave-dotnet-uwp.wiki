# ZWManager.PressButton Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Starts an activity in a device.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool PressButton(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function PressButton ( 
	id As ZWValueId
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool PressButton(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the integer value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the activity was started. Returns false if the value is not a ZWValueID::ValueType_Button. The type can be tested with a call to ZWValueID::GetType

## Remarks
Since buttons are write-only values that do not report a state, no notification callbacks are sent.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />