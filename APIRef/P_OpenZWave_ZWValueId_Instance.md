# ZWValueId.Instance Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the command class instance of this value. It is possible for there to be multiple instances of a command class, although currently it appears that only the SensorMultilevel command class ever does this. Knowledge of instances and command classes is not required to use OpenZWave, but this information is exposed in case it is of interest.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte Instance { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Instance As Byte
	Get
```

**C++**<br />
``` C++
public:
virtual property unsigned char Instance {
	unsigned char get () sealed;
}
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>

## See Also


#### Reference
<a href="T_OpenZWave_ZWValueId">ZWValueId Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />