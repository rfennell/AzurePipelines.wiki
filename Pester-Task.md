This task is available in the [VSTS Marketplace](https://marketplace.visualstudio.com/items?itemName=richardfennellBM.BM-VSTS-PesterRunner-Task)

A task to install and run PowerShell Pester based tests 
The task takes two parameters 

- The root folder to look for test scripts with the naming convention  *.tests.ps1. Defaults to $(Build.SourcesDirectory)\*
- The results file name, defaults to $(Build.SourcesDirectory)\Test-Pester.XML 
- Tag is a comma separated list of tagged tests to run
- ExcludeTag is a comma separated list of tagged tests not to run
- RunIn32Bit, defaults to false, if set forced PowerShell to be loaded 32bit as opposed to 64bit

The Pester task does not in itself upload the test results, it just throws and error if tests fails. It relies on the standard test results upload task. 

For more details on usage see [this blog post](https://blogs.blackmarble.co.uk/rfennell/2016/02/21/running-pester-powershell-tests-in-the-vsts-hosted-build-service/)