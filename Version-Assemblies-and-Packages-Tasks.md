# Tasks in the Extension
A set of tasks based on the versioning sample script to version stamping assemblies shown in the [VSTS documentation](https://msdn.microsoft.com/Library/vs/alm/Build/scripts/index
). These allow versioning of 

* VersionAssemblies - sets the version in the assemblyinfo.cs or .vb (used pre build)
* VersionDotNetCoreAssemblies - sets the version in the *.csproj (used pre build, Cross platform) 
* VersionAPPX - sets the version in the Package.appxmanifest (used pre build)
* VersionVSIX - sets the version in the source.extension.vsixmanifest (used pre build)
* VersionDacpac - sets the version in a SQL DACPAC (used post build)
* VersionNuspec - sets the version in a Nuget Nuspec file (used pre packing)
* VersionSharePoint - sets the version in a SharePoint 2013/2016/O365 Add-In 
* VersionAndroidManifest - sets the versionnumber and versioncode (used pre build, Cross platform since 1.29.x)
* [VersionWix](Wix-Versioning) - sets the version in a Wix Project 
* VersionJSONFile - Sets the version in a named field in a JSON file (tested in NPM package.json file)
* VersionAngularFile - Sets the version in a named field in an environment.ts Angular file

# Usage
## Common Parameters
All these tasks take at least two parameters, which are both defaulted

* Path to files to version: Defaults to $(Build.SourcesDirectory)
* Version number: Defaults to $(Build.BuildNumber)
* [Advanced] Version Regex: The filter used to extract the version number from the build. Default to '\d+\.\d+\.\d+\.\d+'
* [Output] OutputVersion: Outputs the actual version number extracted from build number. 

## Task Specific Parameters
The Assembly & DotNet Core versioner also takes the following Advanced option

* [Advanced] Field: The name of the version field to update, if blank updates all. Default is empty

The DACPAC versioner also takes the following Advanced option

* ToolPath: The path to the folder containing the files Microsoft.SqlServer.Dac.dll and Microsoft.SqlServer.Dac.Extensions.dll. This should be used if these files are not in any of the default locations
     * C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\Extensions\Microsoft\SQLDB\DAC\120
     * C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\Microsoft\SQLDB\DAC\120 
     * C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\Microsoft\SQLDB\DAC\130
     * C:\Program Files (x86)\Microsoft Visual Studio\2017\\[Sku Name]\Common7\IDE\Extensions\Microsoft\SQLDB\DAC\130
 

The VSIX versioner also tasks the following parameters

* If the versionumber parameter is treated as a version number or a build number (from which the version needs to be extracted)
* If the discovered version should be trimmed to 2 digit field

The [Wix Versioning has it down documentation](Wix-Versioning) as it relies on a specfic project structure

The JSON, Angular and DOTNetCore Versions allow a pattern to be entered to select parts of the build. The parameters vary by task but the styles are all the same e.g.

* versionForJSONFileFormat in the format {1}.{2}.{3} will build a version number using the first three fields of the build number to be applied to the target file
