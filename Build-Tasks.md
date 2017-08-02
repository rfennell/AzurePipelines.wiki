# Building the Build Tasks
**This repo is being rebuild as the tasks are moved into extension packages, over time the methods detailed in this page will be less important**

This repo uses the same structure as the [Microsoft VSTS tasks repo](https://github.com/Microsoft/vso-agent-tasks). This means that the walkthroughs

- [Deploying custom tasks](http://blog.devmatter.com/custom-build-tasks-in-vso/)
- [Uploading a custom task](http://realalm.com/2015/07/31/uploading-a-custom-build-vnext-task/)
 
provide good documentation for both the Microsoft repo and this one.
## Build tasks ##
1. Install Node.js and npm from [Node.js](https://nodejs.org/en/).
2. Install gulp by typing “npm install gulp -g”
3. Clone the repo [https://github.com/rfennell/vNextBuild.git](https://github.com/rfennell/vNextBuild.git)
4. In the root of the cloned repo run the command **gulp** to build the tasks
   * If the gulp command cannot be found try closing and reopening the command prompt (so files are in the path) or try a local install of gulp “npm install gulp”
   * If gulp runs but there is a error over a missing **del** function run the command “npm install” to add the missing base functions 
5. You should find the built version in **_build**


## Deploy tasks ##
1. Install tfx by typing "npm install -g tfx-cli"
2. Login to your TFS or VSTS server, you need the basic auth for on prem and a personal access token for VSTS

`tfx login --auth-type basic --service-url http://server:8080/tfs/defaultcollection --username youruid --password yourpwd`

`tfx login --service-url https://mysite.visualstudio.com/defaultcollection --token yourpersonalaccesstoken`

3. Use tfx to upload the task to your instance, the --overwrite flag is useful during development as it allows you to replace the uploaded version without incrementing the version in the manifest. WARNING - if you have your own build agent (as opposed to the Microsoft hosted one, which a rebuild for each build) it will cache the old version of the task if the version is not incremented, you need to clear this cache by hand. It is in the task folder in the build agents folder structure.   

`tfx build tasks upload --task-path .\_build\Tasks\StyleCop\ --overwrite`

[See tfx-cli documentation for more details](https://www.npmjs.com/package/tfx-cli)  
  
