### Version Assemblies and Packages Tasks ###
A set of tasks that are based on the sample script to version assemblies show in the [VSTS documentation](https://msdn.microsoft.com/Library/vs/alm/Build/scripts/index
). 

They allow the setting of the version number in:
- VersionAssemblies - sets the version in the assemblyinfocs or .vb (run prior to build)
- VersionVSIX - sets the version in the source.extension.vsixmanifest (run post build)
- VersionAPPX - sets the version in the Package.appxmanifest (run post build)
- VersionDacpac - sets the version in a SQL DACPAC (run post build)

The task take two parameter
- Source folder - the folder to scan for matching files (default to $(Build.SourcesDirectory))
- Build Number - the source for the version number this can be a number in form 1.1.1.1 or a string containing this number (defaults to $(Build.BuildNumber))
 
Normal usage will be to just add the task to the build script, no other action will usually be required