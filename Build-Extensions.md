###Build the Extensions
The extensions are built using the [tfx client](https://www.npmjs.com/package/tfx-cli).

There are two scripts to do this that can be found in the **extensions **folder
- package.ps1 - builds using PowerShell
- gulpfile.js - uses gulp (gulp must be [setup as per building the task](https://github.com/rfennell/vNextBuild/wiki/Build-Tasks))

Both do the same job, they build the .VSIX files using tfx into the **extensions **folder 