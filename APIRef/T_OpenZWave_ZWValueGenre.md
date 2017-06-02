# ZWValueGenre Enumeration
 _**\[This is preliminary documentation and is subject to change.\]**_

The classification of a value to enable low level system or configuration parameters to be filtered by the application.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public enum ZWValueGenre
```

**VB**<br />
``` VB
Public Enumeration ZWValueGenre
```

**C++**<br />
``` C++
public enum class ZWValueGenre
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:OpenZWave.ZWValueGenre.Basic">**Basic**</td><td>0</td><td>The 'level' as controlled by basic commands. Usually duplicated by another command class.</td></tr><tr><td /><td target="F:OpenZWave.ZWValueGenre.User">**User**</td><td>1</td><td>Basic values an ordinary user would be interested in.</td></tr><tr><td /><td target="F:OpenZWave.ZWValueGenre.Config">**Config**</td><td>2</td><td>Device-specific configuration parameters. These cannot be automatically discovered via Z-Wave, and are usually described in the user manual instead.</td></tr><tr><td /><td target="F:OpenZWave.ZWValueGenre.System">**System**</td><td>3</td><td>Values of significance only to users who understand the Z-Wave protocol.</td></tr></table>

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />