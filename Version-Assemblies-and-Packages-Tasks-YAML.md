# Manifest Versioning Build Tasks 
The 'Manifest Versioning Build Tasks' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## VersionAndroidManifest 
Applies a version to an Android Manifest via the versionCode property based on the build number. 
### YAML snippet 
``````
# Version Android Manifest
# Description - Applies a version to an Android Manifest via the versionCode property based on the build number.
- task: VersionAndroidManifest
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     VersionNameFormat: {1}.{2}
     Injectversioncode: false
     VersionCodeFormat: {3}
     Injectversion: false
     VersionRegex: \d+\.\d+\.\d+
     FilenamePattern: AndroidManifest.xml
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for manifest files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
- **Argument:** VersionNameFormat
    - **Description:** Format of version number to apply as Version Name. Assumes starting from the beginning of the version number.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** {1}.{2}
- **Argument:** Injectversioncode
    - **Description:** If True use the version code as it directly entered, do not generate it
    - **Type:** boolean 
    - **Required:** true
    - **Default (if defined):** false
- **Argument:** VersionCodeFormat
    - **Description:** This is the part(s) of the version number to use for the version code. This will concatenate these parts together to a single integer.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** {3}
- **Argument:** VersionCode
    - **Description:** An externally generated version code in range 1-2100000000 as required by Google Play Store.
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
## VersionAngularFile 
Applies a version to a named field in a Angular Environment.TS 
### YAML snippet 
``````
# Version Angular Environment.TS File
# Description - Applies a version to a named field in a Angular Environment.TS
- task: VersionAngularFile
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     Injectversion: False
     VersionRegex: \d+\.\d+\.\d+\.\d+
     versionForJSONFileFormat: {1}.{2}.{3}.{4}
     FilenamePattern: environment.ts
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for assemblies files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionAPPX 
Applies a version to a APPX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version APPX manifest
# Description - Applies a version to a APPX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionAPPX
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for APPX files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionAssemblies 
Applies a version to a .NET assembly via the assemblyinfo.cs or .vb files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version .NET Assemblies
# Description - Applies a version to a .NET assembly via the assemblyinfo.cs or .vb files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionAssemblies
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     FilenamePattern: AssemblyInfo.*
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for assemblies files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionDacpac 
Applies specified version number to all dacpac files in target folder 
### YAML snippet 
``````
# Version DacPacs
# Description - Applies specified version number to all dacpac files in target folder
- task: VersionDacpac
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: \d+\.\d+\.\d+\.\d+
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for dacpac files, can be root as it will find all dacpacs recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, should be in format that matches Regex expression (in advanced settings)
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionDotNetCoreAssemblies 
Applies a version to a .NET Core assembly via the .csproj files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version .NET Core Assemblies
# Description - Applies a version to a .NET Core assembly via the .csproj files based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionDotNetCoreAssemblies
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     Injectversion: False
     VersionRegex: \d+\.\d+\.\d+\.\d+
     FilenamePattern: .csproj
     SDKNames: Microsoft.NET.Sdk
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for assemblies files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extracted from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionJSONFile 
Applies a version to a named field in a JSON File 
### YAML snippet 
``````
# Version JSON File
# Description - Applies a version to a named field in a JSON File
- task: VersionJSONFile
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     recursion: True
     VersionNumber: $(Build.BuildNumber)
     useBuildNumberDirectly: False
     VersionRegex: \d+\.\d+\.\d+\.\d+
     versionForJSONFileFormat: {1}.{2}.{3}
     FilenamePattern: package.json
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for assemblies files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** recursion
    - **Description:** If true will search from specfied path for all matching files
    - **Type:** boolean 
    - **Required:** true
    - **Default (if defined):** True
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionNuspec 
Applies a version to a Nuspec manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version Nuspec package
# Description - Applies a version to a Nuspec manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionNuspec
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     Filename: *.nuspec
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for NuSpec files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** Filename
    - **Description:** The fiename pattern to search for recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** *.nuspec
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' or provided as a complete version number e.g. 1.1.1.1
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionPowerShellModule 
Applies specified version number to one or more PowerShell modules in a target folder. 
### YAML snippet 
``````
# Version PowerShell Module
# Description - Applies specified version number to one or more PowerShell modules in a target folder.
- task: VersionPowerShellModule
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: \d+\.\d+\.\d+\.\d+
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for PowerShell module files, can be root as it will find all module psd1 files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionSharepointAppManifest 
Applies a version to a SharepointAppManifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version Sharepoint App Manifest
# Description - Applies a version to a SharepointAppManifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionSharepointAppManifest
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for SharepointAppManifest files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
## VersionVSIX 
Applies a version to a VSIX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version VSIX package
# Description - Applies a version to a VSIX manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionVSIX
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     VersionNumber: $(Build.BuildNumber)
     UseRegex: true
     DigitMode: All
     VersionRegex: \d+\.\d+\.\d+\.\d+
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for VSIX files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' or provided as a complete version number e.g. 1.1.1.1
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
- **Argument:** UseRegex
    - **Description:** If set a regex expression is used to extra the version number, in the form 1.1.1.1 from a build number. (For legacy reason inverse of 'Inject Version' on other tasks in family
    - **Type:** boolean 
    - **Required:** true
    - **Default (if defined):** true
- **Argument:** DigitMode
    - **Description:** Select how many digits of the discovered version number to use.
    - **Type:** pickList 
    - **Required:** true
    - **Default (if defined):** All
- **Argument:** VersionRegex
    - **Description:** Regular expression filter build number from name.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** \d+\.\d+\.\d+\.\d+
## VersionWix 
Applies a version to a Wix manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview 
### YAML snippet 
``````
# Version Wix manifest
# Description - Applies a version to a Wix manifest based on the build number. Based on Microsoft sample from https://msdn.microsoft.com/Library/vs/alm/Build/overview
- task: VersionWix
  inputs: 
     # Required arguments
     Path: $(Build.SourcesDirectory)
     File: InstallerVersion.wxi
     VersionNumber: $(Build.BuildNumber)
     InjectVersion: False
     VersionRegex: (0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])(\.(0|[1-9][0-9]{0,3}|[1-5][0-9]{4}|6[0-4][0-9]{3}|65[0-4][0-9]{2}|655[0-2][0-9]|6553[0-5])){3}
     OutputVersion: OutputedVersion
``````
### Arguments 
- **Argument:** Path
    - **Description:** Source folder for Wix files, can be root as it will find all files recursively
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.SourcesDirectory)
- **Argument:** File
    - **Description:** The name of include file contaong the version
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** InstallerVersion.wxi
- **Argument:** VersionNumber
    - **Description:** Version number to apply to files, can be extraced from the build name 'Build HelloWorld_00.00.00000.0' format
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.BuildNumber)
