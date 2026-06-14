* [Clone](#clone)
* [How to build and test on MS Windows](#how-to-build-and-test-on-ms-windows-in-ms-visual-studio)
  * [current dev branch or v4.x releases](#current-dev-branch)
    * [Build solution](#build-solution)
    * [Run tests](#run-tests)
    * [Update English translations](#update-english-translations)
    * [Package app (including native helper apps)](#package-app-including-native-helper-apps)
  * [v3.4 and v3.5](#v34-and-v35)
  * [v3.3 and older](#v33-and-older)
* [How to build and test on Linux under Mono v2.5x](#how-to-build-and-test-on-linux-under-mono-v25x)

## Clone

1. Fork the project.
1. Clone the project from your fork with all submodules:

    ```bash
    git clone -v --recurse-submodules https://github.com/<your fork>/gitextensions
    ```

1. Add the main trunk as your secondary remote so you can easily track the project changes:

   ```bash
   git remote add --mirror=fetch remote https://github.com/gitextensions/gitextensions
   ```

## How to build and test on MS Windows

| Git Extensions version  | Build tools  | .NET |
|-------------------------------|-------------------------------------|--|
| Current dev branch | Visual Studio 2026, C# 14 featureset | [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) |
| Version 7.0- ([release/7.0](https://github.com/gitextensions/gitextensions/tree/release/7.0))    | Visual Studio 2026, C# 14 featureset | [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) |
| Version 6.0- ([release/6.0](https://github.com/gitextensions/gitextensions/tree/release/6.0))    | Visual Studio 2022 (v17.12+), C# 13 featureset | [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) |
| Version 5.0- ([release/5.0](https://github.com/gitextensions/gitextensions/tree/release/5.0))    | Visual Studio 2022 (v17.8+), C# 12 featureset | [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) |
| Version 4.0- ([release/4.0](https://github.com/gitextensions/gitextensions/tree/release/4.0))    | Visual Studio 2022 (v17.2+), C# 10 featureset | [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) |
| Version 3.5- ([release/3.x](https://github.com/gitextensions/gitextensions/tree/release/3.5))    | Visual Studio 2019 (v16.8+), C# 9 featureset | .NET 4.7.2 Targeting Pack |
| Version 2.5x ([release/2.5x](https://github.com/gitextensions/gitextensions/tree/release/2.51))  | Visual Studio 2015/2017 | .NET 4.7.2 Targeting Pack |

* Community Edition is sufficient.
* You need *.NET* and *.NET for desktop development*
* You need C++ to build the solution including Explorer integration.
* WiX ToolSet is needed only if you want to run the installer, the setup project does not have to loaded.
* As building can be done from the command line, Visual Studio GUI is not strictly required, but for instance build tools need to be installed separately.
* Visual Studio Code can be used to build and debug in the development branch.

### Current dev branch

#### Build solution

The solution can be built from Visual Studio or from a command line. You will still need Visual Studio for the UI work, but for everything else you can use your favourite IDE (such as Visual Studio Code).

:warning: Make sure to synchronize and update all submodules using GitExtensions.

* From Visual Studio simply set "GitExtensions" as a start project and hit <kbd>F5</kbd> after the solution has finished loading.
* From command line run one of the following commands.
  * `dotnet build` to build the solution
  * `dotnet run --project src/app/GitExtensions` to run the app

#### Run tests

* From Visual Studio
Start "Test Explorer" to run the NUnit tests. <kbd>Ctrl+R, A</kbd> to run all tests in solution.
* From command line run one of the following commands.
  * `dotnet test` to run tests

 You can also run individual tests by navigating to a test project folder and running `dotnet test` command, e.g.

 ```powershell
 pushd .\gitextensions\UnitTests\GitExtUtils.Tests
 dotnet test --filter ArgumentBuilderTests
 ```

#### Update English translations

* [Learn how we deal with translations](Translations).
From command line run one of the following commands.
  * `dotnet build /p:RunTranslationApp=true` to update English translations if you have changed those.

#### Package app (including native helper apps)

* From command line run one of the following commands.
  * `dotnet build .\src\native\build.proj -c Release`
  * `dotnet publish`

to generate a portable build and a local `setup.exe`.

## v3.4 and v3.5

#### Build solution

The solution can be built from Visual Studio or from a command line. You will still need Visual Studio for the UI work, but for everything else you can use your favourite IDE (such as Visual Studio Code).

:warning: Make sure to synchronize and update all submodules using GitExtensions.

* From Visual Studio simply set "GitExtensions" as a start project and hit <kbd>F5</kbd> after the solution has finished loading.
* From command line run one of the following commands.
  * `build.cmd` to build the solution

:memo: For more switches refer to the [build script](https://github.com/gitextensions/gitextensions/blob/master/src/app/scripts/build.ps1).

#### Run tests

* From Visual Studio
Install VS Extension "NUnit3 Test Adapter" to run the NUnit tests. <kbd>Ctrl+R, A</kbd> to run all tests in solution.
* From command line run one of the following commands.
  * `build.cmd -test` to run unit tests
  * `build.cmd -integrationTest` to run UI integration tests
  * `build.cmd -test -integrationTest` to run both kinds of tests

 You can also run individual tests by navigating to a test project folder and running `dotnet test` command, e.g.

 ```powershell
 pushd .\gitextensions\UnitTests\GitExtUtils.Tests
 dotnet test --filter ArgumentBuilderTests
 ```

#### Update English translations

* [Learn how we deal with translations](Translations).
From command line run one of the following commands.
  * `build.cmd -loc` to update English translations if you have changed those.

#### Package app

* From command line run one of the following commands.
  * `.\cibuild.cmd -restore`
  * `.\cibuild.cmd -build`
  * `.\cibuild.cmd -buildNative`
  * `.\cibuild.cmd -publish`

to generate a portable build and a local `setup.exe`.

### v3.3 and older

#### Build solution

The solution can be built from Visual Studio.  It is technically possible to build from a command line using `MSBuild` but it is not as refined as v4.

1. Synchronize and update all submodules using GitExtensions.
2. Restore Nuget packages
If you have never set up NuGet, open Visual Studio, and go to Tools > Options. Select "NuGet Package Manager". Be sure "Allow NuGet to download missing packages" and "Automatically check for missing packages during build" are checked.
3. Open GitExtensions.sln.
4. Push F5 to build and run GitExtensions project.

#### Run tests

Install VS Extension "NUnit3 Test Adapter" to run the NUnit tests. Ctrl+R, A to run all tests in solution.

#### Package app

* install Visual Studio C++ featureset including "Visual C++ ATL for x86 and x64"
* Run <GitExtensions>\Setup\BuildInstallers.cmd

## How to build and test on Linux under Mono (v2.5x)

This stream contains the last cross-platform version running both on Windows (MS .NET Framework) and on Linux/Mac (Mono).<br />
The code is in maintenance mode with no significant active development planned. Only certain bug fixes are currently ported across, however there may be consideration given for certain features to be ported across from the v3.x stream.

For more details please refer to [versions comparison](Compare-versions).

```xml
<table>
  <tr>
    <td>
      Code:
    </td>
    <td colspan=2><a href="https://github.com/gitextensions/gitextensions/tree/release/2.51" target=_blank>release/2.5</a></td>
  </tr>
  <tr>
    <th>&nbsp;</th>
    <th>Windows</th>
    <th>Linux/Mac</th>
  </tr>
  <tr>
    <td>
      Runtime environment
    </td>
    <td>
      MS Windows 7SP1+ <br />
      MS .NET Framework 4.6.1+
    </td>
    <td>
      <a href="Run-Git-Extensions-on-Linux">Linux / Mac (possible)</a><br />
      <a href="http://www.mono-project.com/download/">Mono 5.0+ (Recommended 5.14.0 or later)</a>
    </td>
  </tr>
  <tr>
    <td>
      Development
    </td>
    <td>
      MS VS 2015/2017, C#6
    </td>
    <td>
      MonoDevelop / JetBrains Rider / MS VS for Mac
    </td>
  </tr>
  <tr>
    <td>
      Current dev status
    </td>
    <td colspan=2>
      <a href="https://ci.appveyor.com/project/gitextensions/gitextensions/branch/release/2.51"><img alt="Build status" src="https://ci.appveyor.com/api/projects/status/yo5kw7sl6da8danr/branch/release/2.51?svg=true" style="max-width:100%;"></a>
    </td>
  </tr>
</table>
```

1. Synchronize and update all submodules using GitExtensions.
2. Restore Nuget packages.
3. Open GitExtensionsMono.sln.
4. Push F5 to build and run GitExtensions project.

### Building the installer

* Not supported

### Running tests

Use the mechanics built-in to IDE of your choice.

See [Git Extensions on Linux](Run-Git-Extensions-on-Linux) for more information.
