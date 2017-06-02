# ZWManager.RemoveSwitchPoint Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Remove a switch point from the schedule.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RemoveSwitchPoint(
	ZWValueId id,
	byte hours,
	byte minutes
)
```

**VB**<br />
``` VB
Public Function RemoveSwitchPoint ( 
	id As ZWValueId,
	hours As Byte,
	minutes As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveSwitchPoint(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] unsigned char hours, 
	[InAttribute] unsigned char minutes
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the schedule value.</dd><dt>hours</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The hours part of the time when the switch point will trigger. The time is set using the 24-hour clock, so this value must be between 0 and 23.</dd><dt>minutes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The minutes part of the time when the switch point will trigger. This value must be between 0 and 59.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. Returns false if the value is not a ValueID::ValueType_Schedule or if there is not switch point with the specified time values. The type can be tested with a call to ValueID::GetType.

## Remarks
Removes the switch point at the specified time from the schedule.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNumSwitchPoints">ZWManager.GetNumSwitchPoints(ZWValueId)</a><br /><a href="M_OpenZWave_ZWManager_SetSwitchPoint">ZWManager.SetSwitchPoint(ZWValueId, Byte, Byte, Byte)</a><br /><a href="M_OpenZWave_ZWManager_ClearSwitchPoints">ZWManager.ClearSwitchPoints(ZWValueId)</a><br />