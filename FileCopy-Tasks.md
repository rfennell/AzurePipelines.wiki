This task finds all the files that match a given pattern via a recursive search of the source folder. The selected files are the copied to the single target folder e.g. find all the DACPAC file and place them in the **.\drops\db** folder

This task was developed as a short term fix around the time of TFS 2015.1. In this and earlier versions of vNext build the 'Publish Build Artifacts' search for files, copied them to the staging folder and then onto the drops location. In later versions these are split into two task, one to build the folder structure, the other to move the content. This split functionality is what this task was designed for.

**Usage**
* Source Folder e.g. $(build.sourcesdirectory)
* Target Folder e.g. $(build.artifactstagingdirectory)\$(ArtifactName)\BlackMarble.Victory.Services.DACPackage_Packaged
* Match Pattern e.g. *.dacpac

In the 'Publish Build Artifacts'
* Contents e.g. DUMMY.VALUE-WE-MANAGE_THIS-ELSEWHERE
* Artifact Name e.g. $(ArtifactName)