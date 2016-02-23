#Building the Build Tasks
This repo uses the same structure as the [Microsoft VSO tasks repo](https://github.com/Microsoft/vso-agent-tasks). This means that the walkthroughs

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
2. Login to your TFS server "tfx login --auth-type basic" (you need the basic auth for on prem)

`tfx login --auth-type basic --service-url http://server:8080/tfs --username administrator --password yourpwd`

3. Use tfx to upload the task to your instance "tfx build tasks upload 

`tfx build tasks upload --task-path .\_build\Tasks\StyleCop\ --overwrite`

Remember that to use tfx you need to use alternate credentials on VSTS or enable basic authentication if using TFS on premises ([see tfx-cli documentation](https://www.npmjs.com/package/tfx-cli))  
  
