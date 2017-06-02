# ZWNotification.Event Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the event value of a notification. Only valid in Notification::Type_NodeEvent and Notification::Type_ControllerCommand notifications.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public byte Event { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Event As Byte
	Get
```

**C++**<br />
``` C++
public:
virtual property unsigned char Event {
	unsigned char get () sealed;
}
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>

## See Also


#### Reference
<a href="T_OpenZWave_ZWNotification">ZWNotification Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />