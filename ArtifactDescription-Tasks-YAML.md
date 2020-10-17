# ArtifactDescription Tasks 
The 'ArtifactDescription Tasks' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## ArtifactDescriptionTask V1
A task to get the PR reason from the default artifact 
### YAML snippet 
``````
# Get Git Artifact PR Reason
# Description - A task to get the PR reason from the default artifact
- task: ArtifactDescriptionTask@1
  inputs: 
     # Required arguments
     OutputText: OutputedText
``````
### Arguments 
#### Output  
- **Argument:** OutputText
    - **Description:** The PR title (if present) for the default artifact that triggered the release.
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** OutputedText
