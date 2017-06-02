# ZWNotificationCode Enumeration
 _**\[This is preliminary documentation and is subject to change.\]**_

Notification codes.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public enum ZWNotificationCode
```

**VB**<br />
``` VB
Public Enumeration ZWNotificationCode
```

**C++**<br />
``` C++
public enum class ZWNotificationCode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.MsgComplete">**MsgComplete**</td><td>0</td><td>Completed messages</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.Timeout">**Timeout**</td><td>1</td><td>Messages that timeout will send a Notification with this code.</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.NoOperation">**NoOperation**</td><td>2</td><td>Report on NoOperation message sent completion.</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.Awake">**Awake**</td><td>3</td><td>Report when a sleeping node wakes up.</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.Sleep">**Sleep**</td><td>4</td><td>Report when a node goes to sleep.</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.Dead">**Dead**</td><td>5</td><td>Report when a node is presumed dead.</td></tr><tr><td /><td target="F:OpenZWave.ZWNotificationCode.Alive">**Alive**</td><td>6</td><td>Report when a node is revived.</td></tr></table>

## Remarks
Notifications of the type Type_Notification convey some extra information defined here.

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />