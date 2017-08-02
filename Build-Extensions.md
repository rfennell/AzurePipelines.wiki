### Build the Extensions
The extensions are built using the [tfx client](https://www.npmjs.com/package/tfx-cli).

There are two scripts to do this that can be found in the **extensions **folder

## PowerShell Based

**package.ps1** - builds using PowerShell, and is only really suitable for extensions that only contain PowerShell as all it does is ZIP up the contents of the folders to build the .VSIX files using tfx into the **extensions **folder 

## Gulp Based (for cross platform extensions)

**gulpfile.js** - uses gulp (gulp must be [setup as per building the task](https://github.com/rfennell/vNextBuild/wiki/Build-Tasks)) this can be used for PowerShell based tasks it works fine.

However, if using any extensions that target cross platform the gulpfile in the extension folder must be used so it handles the transpile of the TypeScript into JavaScript. 

It can a bit awkward to setup and I am looking to simply it, but for now these are the NPM and Gulp steps used to setup the environment and build the extension prior to using tfx to create the actual extension.

Do this once to setup the environment

- **npm install** (in the root folder for an extension source, loads packages for the actual extension e.g. $(Build.SourcesDirectory)\$(ExtensionRoot)\XPlatGenerateReleaseNotesTask.src
- **npm install gulp del shelljs events**  (in root folder for the extensions, loads packages needed to make gulp work e.g. $(Build.SourcesDirectory)\$(ExtensionRoot)
- **npm install typings -g** (in root folder for the extensions, loads the typescript typings e.g. $(Build.SourcesDirectory)\$(ExtensionRoot)
- **typings install** (Now need to generate the typings in the tasks source folder e.g. $(Build.SourcesDirectory)\$(ExtensionRoot)\XPlatGenerateReleaseNotesTask.src

Everytime you edit a file
- **gulp build $(Build.SourcesDirectory)\$(ExtensionRoot)\gulpfile.js** (the transpile as defined in the gulpfile.js, in the working folder $(Build.SourcesDirectory)\$(ExtensionRoot) and passing the gulp file location as $(Build.SourcesDirectory)\$(ExtensionRoot)\XPlatGenerateReleaseNotesTask.src\node_modules/gulp/bin/gulp.js
- **gulp copy $(Build.SourcesDirectory)\$(ExtensionRoot)\gulpfile.js**  (same working folder and gulp file location as the previous step, the copy moves the right files from the src to the output the folder which is zipped up to create the extension)
- Run tfx to create the .vsix. This might be in the gulpfile, depends on the extension if not just check any of the scripts in the root to get the syntax


