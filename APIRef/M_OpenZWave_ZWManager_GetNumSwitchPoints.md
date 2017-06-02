# ZWManager.GetNumSwitchPoints Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the number of switch points defined in a schedule.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte GetNumSwitchPoints(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Function GetNumSwitchPoints ( 
	id As ZWValueId
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetNumSwitchPoints(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the schedule value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />the number of switch points defined in this schedule. Returns zero if the value is not a ValueID::ValueType_Schedule. The type can be tested with a call to ValueID::GetType.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />