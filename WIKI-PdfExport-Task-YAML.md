# WIKI PDF Export Tasks 
The 'WIKI PDF Export Tasks' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## WikiPdfExportTask V2
A wrapper for the [AzureDevOps.WikiPDFExport](https://github.com/MaxMelcher/AzureDevOps.WikiPDFExport) 
### YAML snippet 
``````
# A wrapper for the AzureDevOps.WikiPDFExport
# Description - A wrapper for the [AzureDevOps.WikiPDFExport](https://github.com/MaxMelcher/AzureDevOps.WikiPDFExport)
- task: WikiPdfExportTask@2
  inputs: 
     # Required arguments
     repo: 
     localpath: $(System.DefaultWorkingDirectory)\repo
     outputFile: $(System.DefaultWorkingDirectory)\output.pdf
``````
### Arguments 
- **Argument:** cloneRepo
    - **Description:** If set to true the specified repo will be cloned to the localfolder. If false then the localfolder must specify an existing folder that already contains a file structure
    - **Type:** boolean 
    - **Required:** false
    - **Default (if defined):** True
- **Argument:** repo
    - **Description:** The repo URL to clone e.g dev.azure.com/richardfennell/Git%20project/_git/Git-project.wiki. See documentation for more details https://github.com/rfennell/AzurePipelines/wiki/WIKI-Updater-Tasks
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** branch
    - **Description:** The name of the pre-existing branch to checkout prior exporting a repo, if left blank the default branch will be used
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
- **Argument:** singleFile
    - **Description:** Name of the single file to be exported, default is empty i.e. whole repo is exported e.g. myfile.md
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
- **Argument:** localpath
    - **Description:** The path to clone the repo into
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(System.DefaultWorkingDirectory)\repo
- **Argument:** rootExportPath
    - **Description:** The path to the root of the cloned the repo if exporting the whole repo, a folder within the repo to export part of the repo or finally the folder containing a single file to export. For this final option the filename must be specified below
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
- **Argument:** outputFile
    - **Description:** The output PDF file
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(System.DefaultWorkingDirectory)\output.pdf
- **Argument:** ExtraParameters
    - **Description:** Optional any extra WikiPDFExport you wish to pass to the command line tool
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
#### Authentication  
- **Argument:** useAgentToken
    - **Description:** If true use the built in agent OAUTH token. OAUTH script access must be enabled for the agent
    - **Type:** boolean 
    - **Required:** false
    - **Default (if defined):** False
- **Argument:** user
    - **Description:** The username for authentication
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
- **Argument:** password
    - **Description:** The password/PAT for authentication (recommended stored as secret variable)
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
#### Advanced  
- **Argument:** injectExtraHeader
    - **Description:** If set to true, credentials are passed as a header value. If false, the default, they are passed in te URL. To address #613 which is seen on some on-prem instances
    - **Type:** boolean 
    - **Required:** false
    - **Default (if defined):** False
- **Argument:** overrideExePath
    - **Description:** An optional path to a previously download copy of the [AzureDevOps.WikiPDFExport tool](https://github.com/MaxMelcher/AzureDevOps.WikiPDFExport) EXE (Windows) or DLL (Linux/Windows). If not set the task will download the current release of this tool e.g 'c:\myfolder\azuredevops-export-wiki.exe'
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
- **Argument:** downloadPath
    - **Description:** The path the tool will be downloaded to
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** $(Agent.TempDirectory)
- **Argument:** usePreRelease
    - **Description:** If set to true pre-release version of the [AzureDevOps.WikiPDFExport tool](https://github.com/MaxMelcher/AzureDevOps.WikiPDFExport) tool will be used
    - **Type:** boolean 
    - **Required:** false
    - **Default (if defined):** False
