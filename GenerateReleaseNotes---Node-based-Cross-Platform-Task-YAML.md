# Generate Release Notes (Crossplatform) 
The 'Generate Release Notes (Crossplatform)' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## XplatGenerateReleaseNotes 
Generates a release notes file in a format of your choice from the build or release history 
### YAML snippet 
``````
# Generate Release Notes (Crossplatform)
# Description - Generates a release notes file in a format of your choice from the build or release history
- task: XplatGenerateReleaseNotes
  inputs: 
     # Required arguments
     outputfile: 
     templateLocation: File
     templatefile: 
     inlinetemplate: 
     delimiter: :
     fieldEquality: =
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
