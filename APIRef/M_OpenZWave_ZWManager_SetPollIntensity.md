# ZWManager.SetPollIntensity Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Set the frequency of polling (0=none, 1=every time through the list, 2-every other time, etc)

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetPollIntensity(
	ZWValueId valueId,
	byte intensity
)
```

**VB**<br />
``` VB
Public Sub SetPollIntensity ( 
	valueId As ZWValueId,
	intensity As Byte
)
```

**C++**<br />
``` C++
public:
virtual void SetPollIntensity(
	[InAttribute] ZWValueId^ valueId, 
	[InAttribute] unsigned char intensity
) sealed
```


#### Parameters
&nbsp;<dl><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The ID of the value whose intensity should be set</dd><dt>intensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The intensity to set</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />