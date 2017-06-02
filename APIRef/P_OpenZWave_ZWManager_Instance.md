# ZWManager.Instance Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a reference to the single ZWManager instance

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public static ZWManager Instance { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property Instance As ZWManager
	Get
```

**C++**<br />
``` C++
public:
static property ZWManager^ Instance {
	ZWManager^ get ();
}
```


#### Return Value
Type: <a href="T_OpenZWave_ZWManager">ZWManager</a><br />The ZWManager singleton instance

## Remarks
Before use, 'Initialize' must be called.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />