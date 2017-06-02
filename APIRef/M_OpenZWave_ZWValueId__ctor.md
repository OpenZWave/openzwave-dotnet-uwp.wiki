# ZWValueId Constructor 
 _**\[This is preliminary documentation and is subject to change.\]**_

Create a ZWValue ID from its component parts.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public ZWValueId(
	uint homeId,
	byte nodeId,
	ZWValueGenre genre,
	byte commandClassId,
	byte instance,
	byte valueIndex,
	ZWValueType type,
	byte pollIntensity
)
```

**VB**<br />
``` VB
Public Sub New ( 
	homeId As UInteger,
	nodeId As Byte,
	genre As ZWValueGenre,
	commandClassId As Byte,
	instance As Byte,
	valueIndex As Byte,
	type As ZWValueType,
	pollIntensity As Byte
)
```

**C++**<br />
``` C++
public:
ZWValueId(
	[InAttribute] unsigned int homeId, 
	[InAttribute] unsigned char nodeId, 
	[InAttribute] ZWValueGenre genre, 
	[InAttribute] unsigned char commandClassId, 
	[InAttribute] unsigned char instance, 
	[InAttribute] unsigned char valueIndex, 
	[InAttribute] ZWValueType type, 
	[InAttribute] unsigned char pollIntensity
)
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Home ID of the PC Z-Wave Controller that manages the device.</dd><dt>nodeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Node ID of the device reporting the value.</dd><dt>genre</dt><dd>Type: <a href="T_OpenZWave_ZWValueGenre">OpenZWave.ZWValueGenre</a><br />classification of the value to enable low level system or configuration parameters to be filtered out.</dd><dt>commandClassId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />ID of command class that creates and manages this value.</dd><dt>instance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Instance index of the command class.</dd><dt>valueIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Index of the value within all the values created by the command class instance.</dd><dt>type</dt><dd>Type: <a href="T_OpenZWave_ZWValueType">OpenZWave.ZWValueType</a><br />Type of value (bool, byte, string etc).</dd><dt>pollIntensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />\[Missing <param name="pollIntensity"/> documentation for "M:OpenZWave.ZWValueId.#ctor(System.UInt32,System.Byte,OpenZWave.ZWValueGenre,System.Byte,System.Byte,System.Byte,OpenZWave.ZWValueType,System.Byte)"\]</dd></dl>

## Remarks
This method is provided only to allow ValueIDs to be saved and recreated by the application. Only ValueIDs that have been reported by OpenZWave notifications should ever be used.

## See Also


#### Reference
<a href="T_OpenZWave_ZWValueId">ZWValueId Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />