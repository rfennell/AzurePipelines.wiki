## VersionAngularFileTask
type   | label                                | name                     | groupName | defaultValue              | helpMarkDown                                                                
                                  | required
------ | ------------------------------------ | ------------------------ | --------- | ------------------------- | ----------------------------------------------------------------------------
--------------------------------- | --------
string | Source folder                        | Path                     |           | $(Build.SourcesDirectory) | Source folder for assemblies files, can be root as it will find all files re
cursively                         | True    
string | Version Number                       | VersionNumber            |           | $(Build.BuildNumber)      | Version number to apply to files, can be extraced from the build name 'Build
 HelloWorld_00.00.00000.0' format | True    
string | Regex Filter to extract build number | VersionRegex             | advanced  | \d+\.\d+\.\d+\.\d+        | Regular expression filter to get build number from the build name.          
                                  | True    
string | Version Format for JSON File         | versionForJSONFileFormat | advanced  | {1}.{2}.{3}.{4}           | Format of version number to apply as Version in the Angular Enviroment.TS Fi
le.                               | True    
string | Filename Pattern                     | FilenamePattern          | advanced  | environment.ts            | The filename pattern to update.                                             
                                  | True    
string | The version field to update          | Field                    | advanced  | version                   | The version field to update, if blank all version fields are updated usually
 "version": "1.1.1"               | False   
string | Version number used variable name    | OutputVersion            | output    | OutputedVersion           | The actual version number extracted and used from the build number.         
                                  | True    