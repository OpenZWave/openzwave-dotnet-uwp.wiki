# ZWManager.ClearSwitchPoints Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Clears all switch points from the schedule.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void ClearSwitchPoints(
	ZWValueId id
)
```

**VB**<br />
``` VB
Public Sub ClearSwitchPoints ( 
	id As ZWValueId
)
```

**C++**<br />
``` C++
public:
virtual void ClearSwitchPoints(
	[InAttribute] ZWValueId^ id
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the schedule value.</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_GetNumSwitchPoints">ZWManager.GetNumSwitchPoints(ZWValueId)</a><br /><a href="M_OpenZWave_ZWManager_SetSwitchPoint">ZWManager.SetSwitchPoint(ZWValueId, Byte, Byte, Byte)</a><br /><a href="M_OpenZWave_ZWManager_RemoveSwitchPoint">ZWManager.RemoveSwitchPoint(ZWValueId, Byte, Byte)</a><br />