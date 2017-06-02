# ZWLogLevel Enumeration
 _**\[This is preliminary documentation and is subject to change.\]**_

Various LogLevels available to the Application

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public enum ZWLogLevel
```

**VB**<br />
``` VB
Public Enumeration ZWLogLevel
```

**C++**<br />
``` C++
public enum class ZWLogLevel
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.None">**None**</td><td>1</td><td>Disable all logging</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Always">**Always**</td><td>2</td><td>These messages should always be shown</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Fatal">**Fatal**</td><td>3</td><td>A likely fatal issue in the library</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Error">**Error**</td><td>4</td><td>A serious issue with the library or the network</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Warning">**Warning**</td><td>5</td><td>A minor issue from which the library should be able to recover</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Alert">**Alert**</td><td>6</td><td>Something unexpected by the library about which the controlling application should be aware</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Info">**Info**</td><td>7</td><td>Everything is working fine...these messages provide streamlined feedback on each message</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Detail">**Detail**</td><td>8</td><td>Detailed information on the progress of each message</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Debug">**Debug**</td><td>9</td><td>Very detailed information on progress that will create a huge log file quickly. But this level (as others) can be queued and sent to the log only on an error or warning</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.StreamDetail">**StreamDetail**</td><td>10</td><td>Will include low-level byte transfers from controller to buffer to application and back</td></tr><tr><td /><td target="F:OpenZWave.ZWLogLevel.Internal">**Internal**</td><td>11</td><td>Used only within the log class (uses existing timestamp, etc.)</td></tr></table>

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />