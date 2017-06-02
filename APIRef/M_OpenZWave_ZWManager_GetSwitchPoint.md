# ZWManager.GetSwitchPoint Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool GetSwitchPoint(
	ZWValueId id,
	byte idx,
	out byte o_hours,
	out byte o_minutes,
	out byte o_setback
)
```

**VB**<br />
``` VB
Public Function GetSwitchPoint ( 
	id As ZWValueId,
	idx As Byte,
	<OutAttribute> ByRef o_hours As Byte,
	<OutAttribute> ByRef o_minutes As Byte,
	<OutAttribute> ByRef o_setback As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool GetSwitchPoint(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] unsigned char idx, 
	[OutAttribute] unsigned char% o_hours, 
	[OutAttribute] unsigned char% o_minutes, 
	[OutAttribute] unsigned char% o_setback
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />\[Missing <param name="id"/> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]</dd><dt>idx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="idx"/> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]</dd><dt>o_hours</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="o_hours"/> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]</dd><dt>o_minutes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="o_minutes"/> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]</dd><dt>o_setback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="o_setback"/> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWManager.GetSwitchPoint(OpenZWave.ZWValueId,System.Byte,System.Byte@,System.Byte@,System.Byte@)"\]

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />