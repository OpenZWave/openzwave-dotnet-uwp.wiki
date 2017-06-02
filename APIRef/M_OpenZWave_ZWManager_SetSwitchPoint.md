# ZWManager.SetSwitchPoint Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Set a switch point in the schedule.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetSwitchPoint(
	ZWValueId id,
	byte hours,
	byte minutes,
	byte setback
)
```

**VB**<br />
``` VB
Public Function SetSwitchPoint ( 
	id As ZWValueId,
	hours As Byte,
	minutes As Byte,
	setback As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetSwitchPoint(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] unsigned char hours, 
	[InAttribute] unsigned char minutes, 
	[InAttribute] unsigned char setback
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the schedule value.</dd><dt>hours</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The hours part of the time when the switch point will trigger. The time is set using the 24-hour clock, so this value must be between 0 and 23.</dd><dt>minutes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The minutes part of the time when the switch point will trigger. This value must be between 0 and 59.</dd><dt>setback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The setback in tenths of a degree Celsius. The setback value can range from -128 (-12.8C) to 120 (12.0C). There are two special setback values - 121 is used to set Frost Protection mode, and 122 is used to set Energy Saving mode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. Returns false if the value is not a ValueID::ValueType_Schedule. The type can be tested with a call to ValueID::GetType.

## Remarks
Inserts a new switch point into the schedule, unless a switch point already exists at the specified time in which case that switch point is updated with the new setback value instead. A maximum of nine switch points can be set in the schedule.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />