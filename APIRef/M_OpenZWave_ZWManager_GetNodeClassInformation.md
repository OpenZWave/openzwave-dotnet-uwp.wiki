# ZWManager.GetNodeClassInformation Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool GetNodeClassInformation(
	uint homeId,
	byte nodeId,
	byte commandClassId,
	out string className,
	out byte classVersion
)
```

**VB**<br />
``` VB
Public Function GetNodeClassInformation ( 
	homeId As UInteger,
	nodeId As Byte,
	commandClassId As Byte,
	<OutAttribute> ByRef className As String,
	<OutAttribute> ByRef classVersion As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool GetNodeClassInformation(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] unsigned char commandClassId, 
	[OutAttribute] String^% className, 
	[OutAttribute] unsigned char% classVersion
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="homeId"/> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="nodeId"/> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]</dd><dt>commandClassId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="commandClassId"/> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]</dd><dt>className</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="className"/> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]</dd><dt>classVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="classVersion"/> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWManager.GetNodeClassInformation(System.UInt32,System.Byte,System.Byte,System.String@,System.Byte@)"\]

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />