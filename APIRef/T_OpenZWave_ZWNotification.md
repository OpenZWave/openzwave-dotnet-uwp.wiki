# ZWNotification Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Provides a container for data sent via the notification callback handler from the ZWManager.NotificationReceived event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;OpenZWave.ZWNotification<br />
**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public sealed class ZWNotification
```

**VB**<br />
``` VB
Public NotInheritable Class ZWNotification
```

**C++**<br />
``` C++
public ref class ZWNotification sealed
```

The ZWNotification type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_Code">Code</a></td><td>
Gets the notification code</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_Event">Event</a></td><td>
Gets the event value of a notification. Only valid in Notification::Type_NodeEvent and Notification::Type_ControllerCommand notifications.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_GroupIndex">GroupIndex</a></td><td>
Gets the index of the association group that has been changed. Only valid in ZWNotificationType.Group notifications.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_HomeId">HomeId</a></td><td>
Gets the Home ID of the driver sending this notification.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_NodeId">NodeId</a></td><td>
Gets the ID of any node involved in this notification.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_Type">Type</a></td><td>
Gets the type of notification.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWNotification_ValueId">ValueId</a></td><td>
Gets the unique ValueID of any value involved in this notification.</td></tr></table>&nbsp;
<a href="#zwnotification-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#zwnotification-class">Back to Top</a>

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />