# ZWManager.GetSceneLabel Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a label for the particular scene.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public string GetSceneLabel(
	byte sceneId
)
```

**VB**<br />
``` VB
Public Function GetSceneLabel ( 
	sceneId As Byte
) As String
```

**C++**<br />
``` C++
public:
virtual String^ GetSceneLabel(
	[InAttribute] unsigned char sceneId
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The Scene ID</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The label string.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />