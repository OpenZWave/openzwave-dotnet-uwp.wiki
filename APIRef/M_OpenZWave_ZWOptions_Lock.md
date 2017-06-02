# ZWOptions.Lock Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Locks the options.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool Lock()
```

**VB**<br />
``` VB
Public Function Lock As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Lock() sealed
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:OpenZWave.ZWOptions.Lock"\]

## Remarks
Reads in option values from the XML options file and command line string and marks the options as locked. Once locked, no more calls to AddOptionXXX can be made.<br /> The options must be locked before the ZWManager.Initialize() method is called.

## See Also


#### Reference
<a href="T_OpenZWave_ZWOptions">ZWOptions Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />