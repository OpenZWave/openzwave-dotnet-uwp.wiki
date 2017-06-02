# NotificationReceivedEventHandler Delegate
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "T:OpenZWave.NotificationReceivedEventHandler"\]

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public delegate void NotificationReceivedEventHandler(
	ZWManager sender,
	NotificationReceivedEventArgs e
)
```

**VB**<br />
``` VB
Public Delegate Sub NotificationReceivedEventHandler ( 
	sender As ZWManager,
	e As NotificationReceivedEventArgs
)
```

**C++**<br />
``` C++
public delegate void NotificationReceivedEventHandler(
	[InAttribute] ZWManager^ sender, 
	[InAttribute] NotificationReceivedEventArgs^ e
)
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="T_OpenZWave_ZWManager">OpenZWave.ZWManager</a><br /></dd><dt>e</dt><dd>Type: <a href="T_OpenZWave_NotificationReceivedEventArgs">OpenZWave.NotificationReceivedEventArgs</a><br /></dd></dl>

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />