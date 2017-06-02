# ZWValueId.Index Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Get the value index. The index is used to identify one of multiple values created and managed by a command class. In the case of configurable parameters (handled by the configuration command class), the index is the same as the parameter ID. Knowledge of command classes is not required to use OpenZWave, but this information is exposed in case it is of interest.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public ushort Index { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Index As UShort
	Get
```

**C++**<br />
``` C++
public:
virtual property unsigned short Index {
	unsigned short get () sealed;
}
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

## See Also


#### Reference
<a href="T_OpenZWave_ZWValueId">ZWValueId Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />