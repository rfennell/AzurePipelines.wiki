### Version Assemblies and Packages Tasks ###
A set of tasks that wrapper versions of the sample script to version assemblies show in the [VSO documentation](https://msdn.microsoft.com/Library/vs/alm/Build/scripts/index
). These allow 

- VersionAssemblies - sets the version in the assemblyinfocs or .vb
- VersionVSIX - sets the version in the source.extension.vsixmanifest
- VersionAPPX - sets the version in the Package.appxmanifest
- VersionDacpac - sets the version in a SQL DACPAC (submitted by [Chris Gardner] (https://github.com/ChrisLGardner))

A discussion of the development and usage of this task can be found in [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/11/17/Why-you-need-to-use-vNext-build-tasks-to-share-scripts-between-builds.aspx).
