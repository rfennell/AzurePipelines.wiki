# WIKI Updater Tasks 
The 'WIKI Updater Tasks' package contains the following tasks. The table show the possible variables that can be used in YAML Azure DevOps Pipeline configurations 
## WikiUpdaterTask 
A tools to update or create a WIKI based in a Git repo 
### YAML snippet 
``````
# Git based WIKI Updater from Black Marble
# Description - A tools to update or create a WIKI based in a Git repo
- task: WikiUpdaterTask
  inputs: 
     # Required arguments
     repo: 
     filename: 
     replaceFile: True
     contents: 
     sourceFile: 
     message: 
     gitname: 
     gitemail: 
     localpath: $(System.DefaultWorkingDirectory)\repo
``````
### Arguments 
- **Argument:** repo
    - **Description:** The repo URL to clone e.g dev.azure.com/richardfennell/Git%20project/_git/Git-project.wiki
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** filename
    - **Description:** The name of the file (page) that will be updated or created e.g. page.md
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** replaceFile
    - **Description:** Replace the file in the WIKI
    - **Type:** boolean 
    - **Required:** true
    - **Default (if defined):** True
- **Argument:** dataIsFile
    - **Description:** If true will upload a file, if false the upload is the content provided
    - **Type:** boolean 
    - **Required:** false
    - **Default (if defined):** False
- **Argument:** contents
    - **Description:** The contents to write to the file
    - **Type:** multiLine 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** sourceFile
    - **Description:** The filename to upload
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** message
    - **Description:** The commit message
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** gitname
    - **Description:** The Git attributes name
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
- **Argument:** gitemail
    - **Description:** The Git attributes email
    - **Type:** string 
    - **Required:** true
    - **Default (if defined):** 
