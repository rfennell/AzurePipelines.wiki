This repo contains a number of VSTS build extensions, some containing a single task, some with multiple tasks. Whether each extension should each be in their own repo is a valid question to ask, but for historic reasons I have ended up here and as I know people have forked this repo I don't want to introduce breaking changes unless I can avoid it.

If I were starting this project again I would certainly look at [YO VSTS](http://donovanbrown.com/post/yo-vsts) to build structure. However, this project re-dates the availability of this tool hence the structure I have

    [root]
        package.ps1 (packages all extensions)
        Extension 1
            vss-extension.json
            readme.md
            license.md
            images (for extension)
                logo.png
                screenshot1.png
            Task 1 (PowerShell based)
               icon.png
               task.json
               mytask.ps1
               tasklibrary.psm1 (optional as needed) 
            Task 2 (Typescript based)
               package.json (NPM config)
               tsconfig.json (Typescript config)
               tslint.json (TSLint config)
               src
                   mytask.ts
                   tasklibrary.ts
               dist (temp folder .ts files transpiled into)
               task (folder .js files copied into during packaging
                   icon.png
                   task.json 
               test
                  test.ts 


## Overview of Building and Packaging the Extensions 

### Locally 
In the end all the extensions in this repo are packaged using the [tfx client](https://www.npmjs.com/package/tfx-cli). A PowerShell script is provided to do this locally, building all packages in the repo. 

However, this way of working is rarely used as it does not version stamp the extensions VSIX files and contained tasks. Version stamping is important as the Microsoft VSTS Marketplace (and local TFS server galleries) will only allow the updating of an extension if it has a higher version number than any previously installed.

Most of the extensions are Powershell based, so tfx is enough. However, there is an increasing number of Typescript/Node.JS based cross platform tasks in extensions. These have to be 'pre-built' using NPM to transpile the Typescript to Node.JS prior to packaging.

### Formal Release to the Marketplace (CI/CD)

The more common way of working is to use a VSTS CD/CI pipeline to build and package the extension. This handles automated version stamping, unit testing and releases to the VSTS marketplace both initially as private test release for functional testing then if all is OK publicly accessible extensions.

## Local Builds and Packaging Process

### If the extension has Node.JS based tasks
If packaging any extensions that contains cross platform tasks then an NPM build process must be used first to handle the transpile of the TypeScript into Node.JS. The process is as follows

1.  CD into the the extension folder you wish to build (this contains the **package.json** file) 
1.  Get all the NPM packages **npm install**
1.  Run TSLink and transpile the TypeScript to Node.JS **npm run build**
1.  Run an unit tests you have **npm run test-no-logging**
1.  Package the the resultant .JS files **npm run package**

To achieve this the **package.json** contains the following script definitions

    "scripts": {
        "build": "npm run clean && npm run lint && npm run transpile ",
        "package": "npm prune -production && npm run copy",
        "copy": "ncp ./node_modules ./task/node_modules && ncp ./dist/src ./task",
        "clean": "rimraf ./dist/src && rimraf ./dist/test && rimraf ./task/*.js && rimraf ./task/*.js.map && rimraf ./task/node_modules",
        "transpile": "tsc -p ./",
        "lint": "tslint -c tslint.json src/*.ts test/*.ts",
        "test": "mocha -r ts-node/register ./test/*.ts --reporter mocha-junit-reporter --reporter-options mochaFile=./test-output/test-results.xml ",
        "test-no-logger": "mocha -r ts-node/register ./test/*.ts "
    }

### All types of extensions
The **package.ps1** script in the root folder builds the VSIX using PowerShell. **REMEMBER** if your extension has Typescript based tasks you need to follow the process outline above first for each task in turn. 

If using this PowerShell script for anything other than proving the VSIX is created you will need to update the extension and task manifest files to provide suitable version numbers prior to packaging.

## Outlining the CI/CD Process
TO BE ADDED