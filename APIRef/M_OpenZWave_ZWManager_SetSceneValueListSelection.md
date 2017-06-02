# ZWManager.SetSceneValueListSelection Method (Byte, ZWValueId, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Set the list selected item Value ID to an existing scene's ValueID (as a integer).

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool SetSceneValueListSelection(
	byte sceneId,
	ZWValueId valueId,
	int value
)
```

**VB**<br />
``` VB
Public Function SetSceneValueListSelection ( 
	sceneId As Byte,
	valueId As ZWValueId,
	value As Integer
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool SetSceneValueListSelection(
	[InAttribute] unsigned char sceneId, 
	[InAttribute] ZWValueId^ valueId, 
	[InAttribute] int value
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />is an integer representing the unique Scene ID.</dd><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />is the Value ID to be added.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />is the integer value to be saved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if Value ID was added.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_SetSceneValueListSelection">SetSceneValueListSelection Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />