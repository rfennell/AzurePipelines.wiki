## Overview of Repo Structure

This repo contains a number of VSTS build extensions, some containing a single task, some with multiple tasks. Whether each extension should have been in their own repo is a valid question to ask, but for historic reasons I have ended up here and as I know people have forked this repo I don't want to introduce breaking changes if I can avoid it.

If I were starting this project again I would certainly look at [YO VSTS](http://donovanbrown.com/post/yo-vsts) to build structure. However, this project pre-dates the availability of this tool hence the structure I have

    [root]
        .gitignore
        license.txt (GitHub files)
        readme.md (GitHub files)
        Extensions (Each extension has it's own folder)
            package.ps1 (packages all extensions)
            Extension 1
                vss-extension.json (manifest for extension)
                readme.md
                license.md
                images (for extension package)
                    logo.png
                    screenshot1.png
                Task 1 (PowerShell based)
                    icon.png  (logo icon)
                    task.json (manifest for task)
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
                    task (folder .js files copied into during packaging, this the only folder in the package)
                        icon.png (logo icon)
                        task.json (manifest for task)
                    test
                        test.ts 
        Tests (folder for Powershell Pester based tests*)
            Extensions
                Extension 1
                    mytest.tests.ps1           

\* The plan ([Issue #202](https://github.com/rfennell/vNextBuild/issues/202)) is to move the tests folder out of the root into the various Powershell extension folders, so a similar structure to the Typescript based tasks for constancy and help the CI/CD process. This does require an alteration in the **vss-extension.json** to reflect the revised structure. The new structure would be: 

    Extension 1
        vss-extension.json (Edited for new paths)
        readme.md
        license.md
        images (for extension)
            logo.png
            screenshot1.png
        Task 1 (PowerShell based new layout)
            src
                icon.png
                task.json
                mytask.ps1
                tasklibrary.psm1 (optional as needed)
             test
                mytask.tests.ps1

This work will only be done as tasks are updated to add new features or fix bugs

## Overview of Testing Strategy

Historically there as been little test code for these extension. This is commonly because tasks tend to interact with external systems, such as file systems or APIs, thus making testing problematic. It has been easier to manually test as part of the release process.

As all CI/CD automation documentation says 'you need to automated testing for efficiency and consistency'. I need to make more of an effort, hence the revised folder structure of the Typescript based tasks. See [Issue #202](https://github.com/rfennell/vNextBuild/issues/202)

The aim now is to 

1. Have unit tests, written in [Pester](https://github.com/pester/Pester) for Powershell or [Chai](http://chaijs.com/) for Typescript that can be run locally or as part of the VSTS based CI process. Mocking and test data file management will be used as needed.
1. Have functional tests, written in the same tools, Pester and Chai, that interact with real external systems. These will  usually be run as part of the VSTS based CD process to the VSTS Marketplace

## Overview of Building and Packaging the Extensions 

### Locally 
In the end all the extensions in this repo are packaged using the [tfx client](https://www.npmjs.com/package/tfx-cli). A PowerShell script in the root of the repo is provided to do this locally. It builds all packages in the repo. 

However, this way of working is rarely used as it does not version stamp the extensions VSIX files and contained tasks. Version stamping is important as the Microsoft VSTS Marketplace (and local TFS server galleries) will only allow the updating of an extension if it has a higher version number than any previously installed.

As most of the extensions are Powershell based, tfx is enough to complete the package process. However, there is an increasing number of Typescript/Node.JS based cross platform tasks in extensions. These have to be 'pre-built' using NPM to transpile the Typescript to Node.JS prior to packaging.

### Formal Release to the Marketplace (CI/CD)

The more common way of working is to use a VSTS CI/CD pipeline to build and package the extension, after any local testing that is possible. This handles automated version stamping, unit testing and releases to the VSTS marketplace both initially as private release to limited VSTS instances for manual and automated functional testing then, if all is OK, as a publicly accessible extensions.

**Note that** A private VSTS based Repo is used as part of my CI/CD process that contains some functional tests and related source to generate test data. If there is any demand I might move this to GitHub, but I don't see the need at present.

## Local Builds and Packaging Process

### If the extension has Node.JS based tasks
If packaging any extensions that contains cross platform tasks then an NPM build process must be used first to handle the transpile of the TypeScript into Node.JS. The process is as follows

1.  CD into the the extension folder you wish to build (this contains the **package.json** file) 
1.  Get all the NPM packages **npm install** as defined in the **package.json**
1.  Run TSLink and transpile the TypeScript to Node.JS. There is a single command **npm run build** to do this, but they can be rerun individually **npm run lint** and **npm run transpile**
1.  Run an unit tests you have **npm run test-no-logging** (Note the **npm run test** script is used by the CI/CD process to dump the test results for uploading to VSTS logging. I tend to find when working locally that just dumping the test results to the console is enough. 
1.  Package the the resultant .JS files **npm run package**. This script does two jobs, it remove any NPM modules that are set as -savedev i.e. only used in development and not production and also copies the required files to the correct locations to be packaged into a VSIX file. **NOTE** after this command is run you need to rerun **npm install** to reinstall the development NPM packages prior to be able to run tests etc. locally 

To achieve all of this the **package.json** contains the following script definitions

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
The **package.ps1** script in the root folder builds the VSIX using PowerShell. **REMEMBER** if your extension has Typescript based tasks you need to follow the process outline above first for each task in turn to convert Typescript to Node.JS.

If using this PowerShell script for anything other than proving the VSIX is created you will need to update the extension and task manifest files manually, or with your own script, to provide suitable version numbers prior to packaging.

## Outlining the CI/CD Process
I have outlined my historic build process on [my blog](https://blogs.blackmarble.co.uk/rfennell/2016/05/06/putting-a-release-process-around-my-vsts-extension-development/) 

With the move to a CI/CD process that involves more automated unit and functional testing this Wiki will only cover the revised model.

### Continuous Integration (CI) 
