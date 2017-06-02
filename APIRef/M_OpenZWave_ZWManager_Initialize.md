# ZWManager.Initialize Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates the Manager singleton object.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public void Initialize()
```

**VB**<br />
``` VB
Public Sub Initialize
```

**C++**<br />
``` C++
public:
virtual void Initialize() sealed
```


## Remarks
The Manager provides the public interface to OpenZWave, exposing all the functionality required to add Z-Wave support to an application. There can be only one Manager in an OpenZWave application. Once the Manager has been created, call AddWatcher to install a notification callback handler, and then call the AddDriver method for each attached PC Z-Wave controller in turn.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br /><a href="M_OpenZWave_ZWManager_Destroy">ZWManager.Destroy()</a><br /><a href="E_OpenZWave_ZWManager_NotificationReceived">ZWManager.NotificationReceived</a><br /><a href="M_OpenZWave_ZWManager_AddDriver">ZWManager.AddDriver(String)</a><br />