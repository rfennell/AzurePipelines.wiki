# Generate Release Notes (Crossplatform) 
The 'Generate Release Notes (Crossplatform)' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## XplatGenerateReleaseNotes 
Generates a release notes file in a format of your choice from the release history 
### YAML snippet 
``````
# Generate Release Notes XPlatform
# Description - Generates a release notes file in a format of your choice from the release history
- task: XplatGenerateReleaseNotes
  inputs: 
     # Required arguments
     outputfile: 
     templateLocation: File
     templatefile: 
     inlinetemplate: 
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
"#### Advanced  
- **Argument:** emptySetText
    - **Description:** This is the text that will be placed in the generated release notes if there are no work items or changesets/commits.
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** None
- **Argument:** overrideStageName
    - **Description:** If set uses this stage name to find the last succesful deployment, as opposed to the currently active stage (Release usage only)
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
"#### Outputs  
- **Argument:** outputVariableName
    - **Description:** The name of the variable that the markdown output should be assigned to for use later in your workflow.
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
## XplatGenerateReleaseNotes 
Generates a release notes file in a format of your choice from the release history 
### YAML snippet 
``````
# Generate Release Notes XPlatform
# Description - Generates a release notes file in a format of your choice from the release history
- task: XplatGenerateReleaseNotes
  inputs: 
     # Required arguments
     outputfile: 
     templateLocation: File
     templatefile: 
     inlinetemplate: 
     delimiter: :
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
"#### Advanced  
- **Argument:** emptySetText
    - **Description:** This is the text that will be placed in the generated release notes if there are no work items or changesets/commits.
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** None
- **Argument:** delimiter
    - **Description:** The delimiter is used to separate tags in the @@WILOOP:TAG1:TAG2@@ block markers.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** :
- **Argument:** overrideStageName
    - **Description:** If set uses this stage name to find the last succesful deployment, as opposed to the currently active stage (Release usage only)
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
"#### Outputs  
- **Argument:** outputVariableName
    - **Description:** The name of the variable that the markdown output should be assigned to for use later in your workflow.
    - **Type:** string 
    - **Required:** false
    - **Default (if defined):** 
