# ZWOptions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

A class that manages program options read from XML files or the command line.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;OpenZWave.ZWOptions<br />
**Namespace:**&nbsp;<a href="N_OpenZWave">OpenZWave</a><br />**Assembly:**&nbsp;OpenZWave (in OpenZWave.dll) Version: 255.255.255.255

## Syntax

**C#**<br />
``` C#
public sealed class ZWOptions
```

**VB**<br />
``` VB
Public NotInheritable Class ZWOptions
```

**C++**<br />
``` C++
public ref class ZWOptions sealed
```

The ZWOptions type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_OpenZWave_ZWOptions_AreLocked">AreLocked</a></td><td>
Test whether the options have been locked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_OpenZWave_ZWOptions_Instance">Instance</a></td><td>
Gets the singleton instance of the options</td></tr></table>&nbsp;
<a href="#zwoptions-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_AddOptionBool">AddOptionBool</a></td><td>
Add a boolean option to the program.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_AddOptionInt">AddOptionInt</a></td><td>
Add an integer option to the program.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_AddOptionString">AddOptionString</a></td><td>
Add a string option to the program.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_Destroy">Destroy</a></td><td>
Deletes the Options and cleans up any associated objects. The application is responsible for destroying the Options object, but this must not be done until after the Manager object has been destroyed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_GetOptionAsBool">GetOptionAsBool</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_GetOptionAsInt">GetOptionAsInt</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_GetOptionAsString">GetOptionAsString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_GetOptionType">GetOptionType</a></td><td>
Get the type of value stored in an option.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_Initialize">Initialize()</a></td><td>
Creates an object to manage the program options using the default data paths.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_Initialize_1">Initialize(String, String, String)</a></td><td>
Creates an object to manage the program options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_OpenZWave_ZWOptions_Lock">Lock</a></td><td>
Locks the options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#zwoptions-class">Back to Top</a>

## Remarks
The OpenZWave Manager class requires a complete and locked Options object when created. The Options are therefore one of the first things that any OpenZWave application must deal with. Options are first read from an XML file called options.xml located in the User data folder (the path to which is supplied to the Options::Create method). This is the same folder that will be used by the Manager to save the state of each controller in the Z-Wave network, to avoid querying them for their entire state every time the application starts up. The second source of program options is a string, which will normally be the command line used to launch the application. In this way, common options can be specified in the XML, but over-ridden if necessary by the command line.<br /> The Options process is as follows:<br /> 1) Create an Options object, providing paths to the OpenZWave config folder, the User data folder and any command line string containing program options.<br /> 2) Call Options::AddOptionBool, Options::AddOptionInt or Options::AddOptionString to add any application-specific configurable options The OpenZWave options will already have been added during construction of the Options object.<br /> 3) Call Options::Lock. This will cause the option values to be read from the options.xml file and the command line string, and will lock the options<br /> so that no more calls aside from GetOptionAs may be made. 4) Create the OpenZWave Manager object.

## See Also


#### Reference
<a href="N_OpenZWave">OpenZWave Namespace</a><br />