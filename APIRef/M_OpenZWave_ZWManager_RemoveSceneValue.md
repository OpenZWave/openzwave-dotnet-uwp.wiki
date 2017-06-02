# ZWManager.RemoveSceneValue Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Remove the Value ID from an existing scene.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RemoveSceneValue(
	byte sceneId,
	ZWValueId valueId
)
```

**VB**<br />
``` VB
Public Function RemoveSceneValue ( 
	sceneId As Byte,
	valueId As ZWValueId
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveSceneValue(
	[InAttribute] unsigned char sceneId, 
	[InAttribute] ZWValueId^ valueId
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />is an integer representing the unique Scene ID.</dd><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />is the Value ID to be removed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if Value ID was removed.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />