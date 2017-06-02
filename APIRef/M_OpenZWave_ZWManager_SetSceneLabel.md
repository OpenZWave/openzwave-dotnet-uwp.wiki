# ZWManager.SetSceneLabel Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets a label for the particular scene.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void SetSceneLabel(
	byte sceneId,
	string value
)
```

**VB**<br />
``` VB
Public Sub SetSceneLabel ( 
	sceneId As Byte,
	value As String
)
```

**C++**<br />
``` C++
public:
virtual void SetSceneLabel(
	[InAttribute] unsigned char sceneId, 
	[InAttribute] String^ value
) sealed
```


#### Parameters
&nbsp;<dl><dt>sceneId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The Scene ID</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new value of the label.</dd></dl>

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />