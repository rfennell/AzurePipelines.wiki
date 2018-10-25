# Pester 
The Pester package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## Pester 
Run Pester tests by either installing the latest version of Pester at run time (if possible) or using the version shipped with the task (4.3.1)
### Variables 
#### Name: scriptFolder
- **Description:** Folder to run scripts from e.g $(System.DefaultWorkingDirectory)\* or a script hashtable @{Path='$(System.DefaultWorkingDirectory)'; Parameters=@{param1='111'; param2='222'}}
- **Type:** string
- **Required:** True
- **Default:** $(System.DefaultWorkingDirectory)\*
#### Name: resultsFile
- **Description:** Results File (nUnit format)
- **Type:** string
- **Required:** True
- **Default:** $(System.DefaultWorkingDirectory)\Test-Pester.XML
#### Name: CodeCoverageOutputFile
- **Description:** Code coverage output file (JaCoCo format) - Requires Pester version 4.0.4+
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: tag
- **Description:** Tags used to filter which tests to run.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: excludeTag
- **Description:** Tags to exclude when running tests.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: additionalModulePath
- **Description:** Adds a path to PSModulePath before running the tests, for dependencies or generated modules
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: CodeCoverageFolder
- **Description:** Path to the folder or file to run coverage against. Requires CodeCoverageOutputFile.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: run32Bit
- **Description:** Run in 32bit
- **Type:** boolean
- **Required:** True
- **Default:** False
