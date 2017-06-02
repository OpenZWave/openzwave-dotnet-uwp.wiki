# ZWManager.RemoveScene Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Remove an existing Scene.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool RemoveScene(
	byte sceneId
)
```

**VB**<br />
``` VB
Public Function RemoveScene ( 
	sceneId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveScene(
	[InAttribute] unsigned char sceneId
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />is an integer representing the unique Scene ID to be removed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if scene was removed.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />