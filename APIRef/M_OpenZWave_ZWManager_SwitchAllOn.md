# ZWManager.SwitchAllOn Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Switch all devices on.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SwitchAllOn(
	uint homeId
)
```

**VB**<br />
``` VB
Public Sub SwitchAllOn ( 
	homeId As UInteger
)
```

**C++**<br />
``` C++
public:
virtual void SwitchAllOn(
	[InAttribute] unsigned int homeId
) sealed
```


#### Parameters
&nbsp;<dl><dt>homeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="homeId"/> documentation for "M:OpenZWave.ZWManager.SwitchAllOn(System.UInt32)"\]</dd></dl>

## Remarks
All devices that support the SwitchAll command class will be turned on.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />