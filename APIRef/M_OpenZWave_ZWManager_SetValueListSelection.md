# ZWManager.SetValueListSelection Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the selected item in a list.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetValueListSelection(
	ZWValueId id,
	string selectedItem
)
```

**VB**<br />
``` VB
Public Function SetValueListSelection ( 
	id As ZWValueId,
	selectedItem As String
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetValueListSelection(
	[InAttribute] ZWValueId^ id, 
	[InAttribute] String^ selectedItem
) sealed
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The unique identifier of the list value.</dd><dt>selectedItem</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="selectedItem"/> documentation for "M:OpenZWave.ZWManager.SetValueListSelection(OpenZWave.ZWValueId,System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value was set. Returns false if the selection is not in the list, or if the value is not a ZWValueID::ValueType_List. The type can be tested with a call to ZWValueID::GetType

## Remarks
Due to the possibility of a device being asleep, the command is assumed to suceeed, and the value held by the node is updated directly. This will be reverted by a future status message from the device if the Z-Wave message actually failed to get through. Notification callbacks will be sent in both cases.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />