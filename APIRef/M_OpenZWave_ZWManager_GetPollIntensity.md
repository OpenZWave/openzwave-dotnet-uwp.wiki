# ZWManager.GetPollIntensity Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the polling intensity of a device's state.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte GetPollIntensity(
	ZWValueId valueId
)
```

**VB**<br />
``` VB
Public Function GetPollIntensity ( 
	valueId As ZWValueId
) As Byte
```

**C++**<br />
``` C++
public:
virtual unsigned char GetPollIntensity(
	[InAttribute] ZWValueId^ valueId
) sealed
```


#### Parameters
&nbsp;<dl><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The ID of the value to check polling.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Intensity, number of polling for one polling interval.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />