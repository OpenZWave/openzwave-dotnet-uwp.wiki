# ZWManager.EnablePoll Method (ZWValueId, Byte)
 _**\[This is preliminary documentation and is subject to change.\]**_

Enable the polling of a device's state.

**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public bool EnablePoll(
	ZWValueId valueId,
	byte intensity
)
```

**VB**<br />
``` VB
Public Function EnablePoll ( 
	valueId As ZWValueId,
	intensity As Byte
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool EnablePoll(
	[InAttribute] ZWValueId^ valueId, 
	[InAttribute] unsigned char intensity
) sealed
```


#### Parameters
&nbsp;<dl><dt>valueId</dt><dd>Type: <a href="T_OpenZWave_ZWValueId">OpenZWave.ZWValueId</a><br />The ID of the value to start polling.</dd><dt>intensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />number of polling for one polling interval.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if polling was enabled.

## See Also


#### Reference
<a href="T_OpenZWave_ZWManager">ZWManager Class</a><br /><a href="Overload_OpenZWave_ZWManager_EnablePoll">EnablePoll Overload</a><br /><a href="N_OpenZWave">OpenZWave Namespace</a><br />