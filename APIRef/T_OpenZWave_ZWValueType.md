# ZWValueType Enumeration
 _**\[This is preliminary documentation and is subject to change.\]**_

The type of data represented by the value object.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public enum ZWValueType
```

**VB**<br />
``` VB
Public Enumeration ZWValueType
```

**C++**<br />
``` C++
public enum class ZWValueType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Bool">**Bool**</td><td>0</td><td>Boolean, true or false</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Byte">**Byte**</td><td>1</td><td>8-bit unsigned value</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Decimal">**Decimal**</td><td>2</td><td>Represents a non-integer value as a string, to avoid floating point accuracy issues.</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Int">**Int**</td><td>3</td><td>32-bit signed value</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.List">**List**</td><td>4</td><td>List from which one item can be selected</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Schedule">**Schedule**</td><td>5</td><td>Complex type used with the Climate Control Schedule command class</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Short">**Short**</td><td>6</td><td>16-bit signed value</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.String">**String**</td><td>7</td><td>Text string></td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Button">**Button**</td><td>8</td><td>A write-only value that is the equivalent of pressing a button to send a command to a device</td></tr><tr><td /><td target="F:OpenZWave.ZWValueType.Raw">**Raw**</td><td>9</td><td>A collection of bytes</td></tr></table>

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />