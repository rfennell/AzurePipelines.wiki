# StyleCop 
The StyleCop package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## StyleCop 
Black Marble's StyleCop test runner that use settings files in the project folders. (Using StyleCop 5.0.6419.0)
### Variables 
#### Name: treatStyleCopViolationsErrorsAsWarnings
- **Description:** Treat StyleCop violations errors as warnings.
- **Type:** boolean
- **Required:** True
- **Default:** False
#### Name: sourcefolder
- **Description:** The root folder to scan for project files.
- **Type:** string
- **Required:** True
- **Default:** $(build.SourcesDirectory)
#### Name: maximumViolationCount
- **Description:** Maximum project violations before analysis stops
- **Type:** string
- **Required:** True
- **Default:** 1000
#### Name: allowableViolationCount
- **Description:** Number of violations allowed before the task fails
- **Type:** string
- **Required:** True
- **Default:** 0
#### Name: showOutput
- **Description:** Show analysis output in log
- **Type:** boolean
- **Required:** True
- **Default:** False
#### Name: cacheResults
- **Description:** Cache analysis results for reuse
- **Type:** boolean
- **Required:** True
- **Default:** False
#### Name: forceFullAnalysis
- **Description:** Force complete re-analysis (ignores any cached results)
- **Type:** boolean
- **Required:** True
- **Default:** True
#### Name: additionalAddInPath
- **Description:** Path to any custom rulesets, the directory should not be a sub directory of the current directory at runtime as this is automatically scanned
- **Type:** filePath
- **Required:** False
- **Default:** 
#### Name: settingsFile
- **Description:** Path to single settings files to use (as opposed to files in project folders)
- **Type:** filePath
- **Required:** False
- **Default:** 
#### Name: loggingfolder
- **Description:** Folder to place the detailed text and XML formated log files
- **Type:** string
- **Required:** True
- **Default:** $(build.StagingDirectory)
#### Name: summaryFileName
- **Description:** The file to save the StyleCop analysis summary markdown file
- **Type:** string
- **Required:** True
- **Default:** stylecopsummary.md
#### Name: detailedSummary
- **Description:** If true list all the violations, if false just the totals are shown
- **Type:** boolean
- **Required:** True
- **Default:** False
