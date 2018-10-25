# GenerateReleaseNotes 
The GenerateReleaseNotes package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## GenerateReleaseNotesTask 
Generates a release notes file in a format of your choice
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
#### Name: usedefaultcreds
- **Description:** If true will use the credentials of the running agent as opposed to access token provided by build service.
- **Type:** boolean
- **Required:** False
- **Default:** False
#### Name: emptySetText
- **Description:** This is the text that will be placed in the generated release notes if there are no work items or changesets/commits.
- **Type:** string
- **Required:** False
- **Default:** None
#### Name: generateForOnlyPrimary
- **Description:** If true will generate release notes for the primary build artifact (Release usage only)
- **Type:** boolean
- **Required:** True
- **Default:** False
#### Name: generateForCurrentRelease
- **Description:** If true will generate release notes for this release (Release usage only)
- **Type:** boolean
- **Required:** False
- **Default:** True
#### Name: overrideStageName
- **Description:** If set uses this stage name to find the last succesful deployment, as opposed to the currently active stage (Release usage only)
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: maxWi
- **Description:** The maximum Work Items to return in the report
- **Type:** integer
- **Required:** False
- **Default:** 50
#### Name: maxChanges
- **Description:** The maximum Changeset/Commits to return in the report
- **Type:** integer
- **Required:** False
- **Default:** 50
#### Name: appendToFile
- **Description:** A boolean flag whether to over-write output file or append to it.
- **Type:** boolean
- **Required:** False
- **Default:** False
#### Name: showParents
- **Description:** A boolean flag whether to added parent work items of those associated with a build.
- **Type:** boolean
- **Required:** False
- **Default:** False
#### Name: wiFilter
- **Description:** A comma-separated list of Work Item types to include in the report. Use this to exclude Tasks, for instance.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: wiStateFilter
- **Description:** A comma-separated list of Work Item states to include in the report.
- **Type:** string
- **Required:** False
- **Default:** 
#### Name: unifiedList
- **Description:** A boolean flag whether when running inside a release the WI/Commit for all builds are returned as a single list
- **Type:** boolean
- **Required:** False
- **Default:** False
