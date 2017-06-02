# ZWOptions.Destroy Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Deletes the Options and cleans up any associated objects. The application is responsible for destroying the Options object, but this must not be done until after the Manager object has been destroyed.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool Destroy()
```

**VB**<br />
``` VB
Public Function Destroy As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Destroy() sealed
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the Options object was destroyed. If the manager object still exists, this call will return false.

## See Also


#### Reference
<a href="T_OpenZWave_ZWOptions">ZWOptions Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWOptions_Initialize_1">ZWOptions.Initialize(String, String, String)</a><br />