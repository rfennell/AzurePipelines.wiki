# Generate Release Notes Build Task (PowerShell) 
The 'Generate Release Notes Build Task (PowerShell)' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## GenerateReleaseNotes 
Generates a release notes file in a format of your choice for Azure DevOps Pipeline Builds or Releases. Windows based agents only 
### YAML snippet 
``````
# Generate Release Notes for Pipeline Builds or Releases (PowerShell)
# Description - Generates a release notes file in a format of your choice for Azure DevOps Pipeline Builds or Releases. Windows based agents only
- task: GenerateReleaseNotes
  inputs: 
     # Required arguments
     outputfile: 
     templateLocation: File
     templatefile: 
     inlinetemplate: 
     generateForOnlyPrimary: False
``````
### Arguments 
- **Argument:** outputfile
    - **Description:** The name of the Markdown file to export e.g. $(Build.ArtifactStagingDirectory)\releasenotes.md if within a build workflow 
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** templateLocation
    - **Description:** Select the template file source, file in source control or in line.
    - **Type:** pickList 
    - **Required:** true
    - **Default (if defined):** File
- **Argument:** templatefile
    - **Description:** The name of the Markdown template.
    - **Type:** filePath 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** inlinetemplate
    - **Description:** The Markdown template.
    - **Type:** multiLine 
    - **Required:** true
    - **Default (if defined):** 
