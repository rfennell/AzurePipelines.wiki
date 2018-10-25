# Versioning 
The Versioning package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## VersionAndroidManifest 
Applies a version to an Android Manifest via the versionCode property based on the build number.
### Variables 
#### Name: Path
- **Description:** Source folder for manifest files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionNameFormat
- **Description:** Format of version number to apply as Version Name. Assumes starting from the beginning of the version number.
- **Type:** string
- **Required:** True
- **Default:** {1}.{2}
#### Name: VersionCodeFormat
- **Description:** Part(s) of the version number to use for the version code. This will concatenate these parts together to a single integer.
- **Type:** string
- **Required:** True
- **Default:** {3}
#### Name: VersionRegex
- **Description:** Regular expression filter to get build number from the build name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+
#### Name: FilenamePattern
- **Description:** The filename pattern to update.
- **Type:** string
- **Required:** True
- **Default:** AndroidManifest.xml
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionAngularFileTask 
Applies a version to a named field in a Angular Environment.TS
### Variables 
#### Name: Path
- **Description:** Source folder for assemblies files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter to get build number from the build name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: versionForJSONFileFormat
- **Description:** Format of version number to apply as Version in the Angular Enviroment.TS File.
- **Type:** string
- **Required:** True
- **Default:** {1}.{2}.{3}.{4}
#### Name: FilenamePattern
- **Description:** The filename pattern to update.
- **Type:** string
- **Required:** True
- **Default:** environment.ts
#### Name: Field
- **Description:** The version field to update, if blank all version fields are updated usually "version": "1.1.1"
- **Type:** string
- **Required:** False
- **Default:** version
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionAPPXTask 
Applies a version to a APPX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for APPX files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionAssembliesTask 
Applies a version to a .NET assembly via the assemblyinfo.cs or .vb files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for assemblies files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter to get build number from the build name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: FilenamePattern
- **Description:** The filename pattern to update.
- **Type:** string
- **Required:** True
- **Default:** AssemblyInfo.*
#### Name: Field
- **Description:** The version field to update, if blank all version fields are updated.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionDacpacTask 
Applies specified version number to all dacpac files in target folder
### Variables 
#### Name: Path
- **Description:** Source folder for dacpac files, can be root as it will find all dacpacs recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, should be in format that matches Regex expression (in advanced settings)
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: ToolPath
- **Description:** The path to the folder containing the files Microsoft.SqlServer.Dac.dll and Microsoft.SqlServer.Dac.Extensions.dll if not in default location
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionDotNetCoreAssembliesTask 
Applies a version to a .NET Core assembly via the .cspro files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for assemblies files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter to get build number from the build name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: FilenamePattern
- **Description:** The filename pattern to update.
- **Type:** string
- **Required:** True
- **Default:** .csproj
#### Name: Field
- **Description:** The version field to update, if blank all version fields are updated usually <version>1.1.1.1</version>.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: AddDefault
- **Description:** Adds the version field if no version field is found, and no other field name specified e.g. <version>1.1.1.1</version>.
- **Type:** boolean
- **Required:** False
- **Default:** False
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionJSONFileTask 
Applies a version to a named field in a JSON File
### Variables 
#### Name: Path
- **Description:** Source folder for assemblies files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: recursion
- **Description:** If true will search from specfied path for all matching files
- **Type:** boolean
- **Required:** True
- **Default:** True
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: useBuildNumberDirectly
- **Description:** Use the version number parameter without any further processing
- **Type:** boolean
- **Required:** True
- **Default:** False
#### Name: VersionRegex
- **Description:** Regular expression filter to get build number from the build name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: versionForJSONFileFormat
- **Description:** Format of version number to apply as Version in the JSON File.
- **Type:** string
- **Required:** True
- **Default:** {1}.{2}.{3}
#### Name: FilenamePattern
- **Description:** The filename pattern to update.
- **Type:** string
- **Required:** True
- **Default:** package.json
#### Name: Field
- **Description:** The version field to update, if blank all version fields are updated usually "version": "1.1.1"
- **Type:** string
- **Required:** False
- **Default:** version
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionNuspecTask 
Applies a version to a Nuspec manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for VSIX files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' or provided as a complete version number e.g. 1.1.1.1
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionPowerShellModule 
Applies specified version number to one or more PowerShell modules in a target folder.
### Variables 
#### Name: Path
- **Description:** Source folder for PowerShell module files, can be root as it will find all module psd1 files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionSharepointAppManifestTask 
Applies a version to a SharepointAppManifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for SharepointAppManifest files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionVSIXTask 
Applies a version to a VSIX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for VSIX files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' or provided as a complete version number e.g. 1.1.1.1
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: UseRegex
- **Description:** If set a regex expression is used to extra the version number, in the form 1.1.1.1 from a build number.
- **Type:** boolean
- **Required:** True
- **Default:** true
#### Name: DigitMode
- **Description:** Select how many digits of the discovered version number to use.
- **Type:** pickList
    - Two
    - All
- **Required:** True
- **Default:** All
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
## VersionWixTask 
Applies a version to a Wix manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
### Variables 
#### Name: Path
- **Description:** Source folder for Wix files, can be root as it will find all files recursively
- **Type:** string
- **Required:** True
- **Default:** $(Build.SourcesDirectory)
#### Name: File
- **Description:** The name of include file contaong the version
- **Type:** string
- **Required:** True
- **Default:** InstallerVersion.wxi
#### Name: VersionNumber
- **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
- **Type:** string
- **Required:** True
- **Default:** $(Build.BuildNumber)
#### Name: VersionRegex
- **Description:** Regular expression filter build number from name.
- **Type:** string
- **Required:** True
- **Default:** \d+\.\d+\.\d+\.\d+
#### Name: OutputVersion
- **Description:** The actual version number extracted and used from the build number.
- **Type:** string
- **Required:** True
- **Default:** OutputedVersion
