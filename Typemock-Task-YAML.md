# Typemock 
The Typemock package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## TypemockTask 
(deprecated - use official Typemock tasks) Run tests with Visual Studio test runner wrappered by TMockRunner
### Variables 
#### Name: testAssembly
- **Description:** Test binaries to run tests on.  Wildcards can be used.  For example, `**\*test*.dll;-:**\obj\**` for all dlls with test in name while excluding files in any sub-directory named obj.
- **Type:** filePath
- **Required:** True
- **Default:** **\*test*.dll;-:**\obj\**
#### Name: testFiltercriteria
- **Description:** Filter criteria for the tests.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: platform
- **Description:** 
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: configuration
- **Description:** 
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: runSettingsFile
- **Description:** Path to runsettings file on disk or choose file from the repository.
- **Type:** filePath
- **Required:** False
- **Default:** 
#### Name: overrideTestrunParameters
- **Description:** Override parameters defined in the TestRunParameters section of runsettings file. For example: Platform=$(platform);Port=8080
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: company
- **Description:** The company name for the license key to enable Typemock Isolator
- **Type:** string
- **Required:** True
- **Default:** 
#### Name: license
- **Description:** The license key to enable Typemock Isolator
- **Type:** string
- **Required:** True
- **Default:** 
#### Name: autodeploypath
- **Description:** The path to autodeploy path for Typemock Isolator
- **Type:** filePath
- **Required:** True
- **Default:** 
#### Name: codeCoverageEnabled
- **Description:** Whether code coverage needs to be enabled.
- **Type:** boolean
- **Required:** False
- **Default:** False
#### Name: vsTestVersion
- **Description:** The version of VSTest to use.
- **Type:** pickList
    - 14.0
    - 12.0
- **Required:** False
- **Default:** 14.0
#### Name: pathtoCustomTestAdapters
- **Description:** Path to custom adapters.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: otherConsoleOptions
- **Description:** Other console options.
- **Type:** string
- **Required:** False
- **Default:** 
