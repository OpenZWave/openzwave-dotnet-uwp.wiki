# ZWManager.ActivateScene Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Activate given scene to perform all its actions.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool ActivateScene(
	byte sceneId
)
```

**VB**<br />
``` VB
Public Function ActivateScene ( 
	sceneId As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool ActivateScene(
	[InAttribute] unsigned char sceneId
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The Scene ID.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if it is successful.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />