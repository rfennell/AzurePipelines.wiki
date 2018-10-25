# XplatGenerateReleaseNotes 
The XplatGenerateReleaseNotes package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## V1 
Generates a release notes file in a format of your choice from the release history
### Variables 
#### Name: outputfile
- **Description:** The name of the Markdown file to export e.g. $(Build.ArtifactStagingDirectory)\releasenotes.md if within a build workflow 
- **Type:** string
- **Required:** True
- **Default:** 
#### Name: outputVariableName
- **Description:** The name of the variable that the markdown output should be assigned to for use later in your workflow.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: templateLocation
- **Description:** Select the template file source, file in source control or in line.
- **Type:** pickList
    - File
    - InLine
- **Required:** True
- **Default:** File
#### Name: templatefile
- **Description:** The name of the Markdown template.
- **Type:** filePath
- **Required:** True
- **Default:** 
#### Name: inlinetemplate
- **Description:** The Markdown template.
- **Type:** multiLine
- **Required:** True
- **Default:** 
#### Name: emptySetText
- **Description:** This is the text that will be placed in the generated release notes if there are no work items or changesets/commits.
- **Type:** string
- **Required:** False
- **Default:** None
#### Name: overrideStageName
- **Description:** If set uses this stage name to find the last succesful deployment, as opposed to the currently active stage (Release usage only)
- **Type:** string
- **Required:** False
- **Default:** 
## V2 
Generates a release notes file in a format of your choice from the release history
### Variables 
#### Name: outputfile
- **Description:** The name of the Markdown file to export e.g. $(Build.ArtifactStagingDirectory)\releasenotes.md if within a build workflow 
- **Type:** string
- **Required:** True
- **Default:** 
#### Name: outputVariableName
- **Description:** The name of the variable that the markdown output should be assigned to for use later in your workflow.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: templateLocation
- **Description:** Select the template file source, file in source control or in line.
- **Type:** pickList
    - File
    - InLine
- **Required:** True
- **Default:** File
#### Name: templatefile
- **Description:** The name of the Markdown template.
- **Type:** filePath
- **Required:** True
- **Default:** 
#### Name: inlinetemplate
- **Description:** The Markdown template.
- **Type:** multiLine
- **Required:** True
- **Default:** 
#### Name: emptySetText
- **Description:** This is the text that will be placed in the generated release notes if there are no work items or changesets/commits.
- **Type:** string
- **Required:** False
- **Default:** None
#### Name: overrideStageName
- **Description:** If set uses this stage name to find the last succesful deployment, as opposed to the currently active stage (Release usage only)
- **Type:** string
- **Required:** False
- **Default:** 
