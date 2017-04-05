When cloning this repo, make sure you also clone the submodule using the `--recursive` parameter.

```
git clone --recursive https://github.com/OpenZWave/openzwave-dotnet-uwp
```

### .NET
To build .NET open `OpenZWaveDotNet.sln`

If you're using a newer version of Visual Studio, you might be asked to upgrade the OpenZWave project.


### UWP
To build UWP, open `src/OpenZWaveUWP.sln`
You will need the 14393 Windows 10 SDK installed, and either Visual Studio 2015 or 2017.

### NuGet
To build the the NuGet package, you must first build UWP Release mode for x86, x64 and ARM, as well as .NET for x86.

Before building, edit the `VERSION` and `PackageName` parameter in the script to create a custom version number and package ID, which helps avoiding conflicts with released versions.

Next download [NuGet.exe](https://dist.nuget.org/win-x86-commandline/latest/nuget.exe) to the local nuget folder and execute the `BuildPackage.cmd` command. 