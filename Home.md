##Contents
- [Building the tasks in this repo](https://github.com/rfennell/vNextBuild/wiki/Build-Tasks)
- [Building the extensions in this repo](https://github.com/rfennell/vNextBuild/wiki/Build-Extensions)

###Extensions
- [GenerateReleaseNotes task](https://github.com/rfennell/vNextBuild/wiki/GenerateReleaseNotes -Tasks)
- [Pester task](https://github.com/rfennell/vNextBuild/wiki/Pester-Task)
- [StyleCop Runner task](https://github.com/rfennell/vNextBuild/wiki/StyleCop-Runner-Task)
- [Typemock task](https://github.com/rfennell/vNextBuild/wiki/Typemock-Task)
- [Versions assemblies and packages tasks](https://github.com/rfennell/vNextBuild/wiki/Version-Assemblies-and-Packages-Tasks)

###Tasks
- [FileCopy task](https://github.com/rfennell/vNextBuild/wiki/FileCopy-Tasks)
- [GetArtifactFromUncShare task](https://github.com/rfennell/vNextBuild/wiki/GetArtifactFromUncShare -Tasks)
- [Ms WebDeploy management tasks](https://github.com/rfennell/vNextBuild/wiki/MS-Web-Deploy-Management-Tasks)

## Powershell Scripts ##
The following PowerScripts can be called from the standard TFS vNext build Powershell task to wrapper other tools without the need to create a custom task
 
- WebDeploy.ps1 - a script to wrapper WebDeploy replacing the contents of the setparameters.xml file. A discussion of this script can be found in [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/08/21/Using-Release-Management-vNext-templates-when-you-dont-want-to-use-DSC-scripts-A-better-script.aspx)
- DbDeploy.ps1 - a scrript to wrapper SQLPackage to deploy a .DACPAC. A discussion of this script can be found in [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/06/18/Using-Release-Management-vNext-templates-when-you-dont-want-to-use-DSC-scripts.aspx)
- TCMExecWrapper.ps1 - A wrapper to use TCM.EXE to trigger Microsoft Test Manager based tests, then setting a build tag based on the results of the test run. A discussion of this script can be found in [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/08/28/An-alternative-to-setting-a-build-quality-on-a-TFS-vNext-build.aspx)
- ApplyVersionToAssemblies.ps1 - Just a copy of the script from [MSDN post](https://msdn.microsoft.com/Library/vs/alm/Build/scripts/index) so that I have scripts I commonly use in one place
- ApplyVersionToVSIX.ps1 - Using the same environment variable based system as ApplyVersionToAssemblies.ps1, this script sets the of a VSIX package in the for 1.2 (3rd and 4th parts of the version are discarded). See [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/11/10/Versioning-a-VSIX-package-as-part-of-the-TFS-vNext-build-(when-the-source-is-on-GitHub).aspx) for more details
- InitiateReleaseFromBuild.ps1 - Triggers a Release Management 2013 or 2015 build using the REST API. It is a modfied version of the script [discussed in the blog ppst](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/08/11/Running-Microsoft-Test-Manager-Test-Suites-as-part-of-a-vNext-Release-pipeline-Part-2.aspx) that has been modified to support both versions of TFS build XAML and vNext
