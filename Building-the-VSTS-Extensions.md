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

### If the extension has PowerShell based tasks
If packaging any extensions that contains PowerShell based tasks no special pre-processing is required. However, if there may be test that you wish to run. This is done as follows

1. CD into the tasks **test** folder
1. To run the tests
    - All tests run **invoke-pester**
    - To run a single test file run **invoke-pester thefile.tests.ps1**

### If the extension has Node.JS based tasks
If packaging any extensions that contains cross platform tasks then an NPM build process must be used first to handle the transpile of the TypeScript into Node.JS. The process is as follows

1.  CD into the the extension folder you wish to build (this contains the **package.json** file) 
1.  Get all the NPM packages **npm install** as defined in the **package.json**
1.  Run TSLint and transpile the TypeScript to Node.JS. There is a single command **npm run build** to do this, but they can be rerun individually **npm run lint** and **npm run transpile**
1.  Run any unit tests you have **npm run test-no-logging** (Note the **npm run test** script is used by the CI/CD process to dump the test results for uploading to VSTS logging. I tend to find when working locally that just dumping the test results to the console is enough. 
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
The **package.ps1** script in the extension folder builds the VSIX using PowerShell. **REMEMBER** if your extension has Typescript based tasks you need to follow the process outline above first for each task in turn to convert Typescript to Node.JS.

If using this PowerShell script for anything other than proving the VSIX is created you will need to update the extension and task manifest files manually, or with your own script, to provide suitable version numbers prior to packaging.

## Outlining my VSTS CI/CD Process
Each extension has its own CI/CD process. I have outlined my historic build process on [my blog](https://blogs.blackmarble.co.uk/rfennell/2016/05/06/putting-a-release-process-around-my-vsts-extension-development/), this has not fundamentally changed, but it has been enhanced. This is due to the move to a CI/CD process that involves more automated unit and functional testing. Given this older blog post, this Wiki will only cover the revised model.

**Note** That the VSIX is still packaged twice to get two identical packages one flagged for the gallery as private and the other public.

### Continuous Integration (CI) 
The revised build process reflects the need to run NPM for more of the extensions (as detailed above). Obviously if an extension contains no Typescript tasks, all the NPM steps (and related tests etc.) can be removed. 

[[images/buildsteps.png|alt=Build Steps]] 

The one slightly unexpected step, differing from the local NPM build process, is the in-line Powershell. This fixes a problem [that some NPM modules' documentation files contain invalid whitespace](https://github.com/Microsoft/tfs-cli/issues/174) that tfx cannot handle. This script removes the offending spaces to allow the VSIX packaging to complete. This step does not appear to be needed for all NPM modules and seems to effect only CI build, as opposed to local packaging on a development PC. So, depending on the modules you require you might not need it.

The script is as follows.

    dir -recurse | where {-Not $_.PsIscontainer -AND $_.name -match " "} | foreach { 
        $New=$_.name.Replace(" ","_")
        Rename-Item -path $_.Fullname -newname $New -passthru
    } 

The build leaves two VSIX packages as build artifacts to be used in the CD process.

### Continuous Delivery (CD)
The CD process retains the previous version of the processes two environment. The  first is a deploy as a private extension for testing, then as a public one for general usage. [See my previously mentioned blog post for more details](https://blogs.blackmarble.co.uk/rfennell/2016/05/06/putting-a-release-process-around-my-vsts-extension-development/).

In the revised CD model I now aim to insert a number of (potentially) parallel environment/stages to run functional tests, thus removing/reducing my dependence on manual testing of a private build prior to public release to the marketplace.  

[[images/releasephases.png|alt=Release Steps]] 

The CD process commonly makes use of two artifacts

- The build that created the VSIX packages
- A Git repo (usually in my VSTS instance) that contains test data and associated functional tests

The first step deploys the private version of the extension as in the past

[[images/releasephase1.png|alt=Release Step 1 - private publication]] 

Note you will need to install the extension into any test VSTS install too before you can use it. There is a task for this but as it is only done one I have not put it in the pipeline. I have seen duplicate installation of the same extension cause issues in the past. I could also probably miss out the share step each time the private extension is updated, this only really needs to be done once.

Next I run my test functional tests in their own environment(s). In this example case

- Typescript Chai based tests on a hosted Windows agent
- The same Typescript Chai based tests on a hosted Linux agent
- Trigger a pair of validation VSTS build in environments that run on locally hosted private build agents that tests that a build containing the tested tasks, that interact with the local file systems, run without error. At the time of writing these environments contain no actual tests, they rely simply on the build completing without error. This is an area I am looking to enhance, probably by ceasing to trigger validation builds, but to pull the functionality into the release environment so it is easier to publish the test results. 

**IMPORTANT** When triggering builds it is very easy to get yourself into a deadlock position if you have a single build agent in the requested agent pool. The CD release process is managed by a build agent so this can't be used at the same time to control sub-builds, if you set the CD process to wait for the sub-builds to complete before the process moves on (which you would normally want to do for a validation build). If you have multiple agents in a pool this is not an issue and VSTS will try to do as much in parallel as it can. As I have only single agents in each agent pool my release run serially and I have to specify different agent pools to that running the CD process to run the trigger validation builds in.

[See my blog for a way to create 'cheap' private agents running on Azure for under $10 a month to address deadlock issues](https://blogs.blackmarble.co.uk/rfennell/2017/11/23/creating-a-vsts-build-agent-on-an-azure-devlabs-windows-server-vm-with-no-gui/) 

Running functional tests 
[[images/releasephase2.png|alt=Release Step 2 - Running functional tests in an enviroment]] 

Triggering a sub validation build
[[images/releasephase3.png|alt=Release Step 3 - Triggering a sub build for validation]] 

The final step is as before, publishing to the VSTS marketplace as a public extension, letting the world know and updating the extension build's version variable to make sure any future releases have a higher version number.
[[images/releasephase4.png|alt=Release Step 4]] 

## Summary

This build process is constantly under review, so this WIKI may lag what you find in the code, but it should give a good broad overview of the local and CI/CD processes
