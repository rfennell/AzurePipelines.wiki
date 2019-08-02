# YAML Documentation Generator 
The 'YAML Documentation Generator' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## GenerateYAMLTask 
Generate YAML documentation for the Azure DevOps Extension 
### YAML snippet 
``````
# Generate YAML Documentation
# Description - Generate YAML documentation for the Azure DevOps Extension
- task: GenerateYAMLTask
  inputs: 
     # Required arguments
     inDir: $(System.DefaultWorkingDirectory)
     outDir: $(Build.ArtifactStagingDirectory)
``````
### Arguments 
- **Argument:** inDir
    - **Description:** The directory that contains the 'vss-extensionjson' for the extension
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(System.DefaultWorkingDirectory)
- **Argument:** outDir
    - **Description:** The folder to write the documentation to.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** $(Build.ArtifactStagingDirectory)
