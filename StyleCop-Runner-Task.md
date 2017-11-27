This tasks is available in the [VSTS Marketplace](https://marketplace.visualstudio.com/items?itemName=richardfennellBM.BM-VSTS-StyleCop-Task)

# Versions
There are two major versions of this task that wrapper different versions of StyleCop

- 1.x - A tasks to run [StyleCop 4.7.52.0](https://stylecop.codeplex.com/),which are deployed to as part of the build task
- 2.x - A tasks to run [StyleCop 5.0.6419.0](https://stylecop.codeplex.com/),which are deployed to as part of the build task

# Usage
This was originally a vNext Build task wrapper as discussed in [the blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2016/02/06/A-VSTS-vNext-build-task-to-run-StyleCop.aspx). It uses the wrapper assemblies for StyleCop that can be found in [the StyleCopCmdLine repo](https://github.com/rfennell/StyleCopCmdLine). This has since been moved into a [VSTS Extension](https://marketplace.visualstudio.com/items?itemName=richardfennellBM.BM-VSTS-StyleCop-Task)

The task takes the following arguments
- TreatStyleCopViolationsErrorsAsWarnings - Treat StyleCop violations errors as warnings (default false).

And on the advanced panel
- MaximumViolationCount - Maximum violations before analysis stops (default 1000)
- ShowOutput - Sets the flag so StyleCop scanner outputs progress to the console (default false)
- CacheResults - Cache analysis results for reuse (default false)
- ForceFullAnalysis - Force complete re-analysis (default true)
- AdditionalAddInPath - Path to any custom rule sets folder, the directory cannot be a sub directory of current directory at runtime as this is automatically scanned. This folder must contain your custom DLL and the Stylecop.dll and Stylecop.csharp.cs
- SettingsFile - Path to single settings files to use (as opposed to settings.stylecop files in project folders)
- LoggingFolder - Path to location for log files (default to build artifact)
- SummaryFileName - Name for the markdown summary file
- DetailedSummary - If true all the violations are listed in the build summary. If false (the default) only a count of violation by project is shown.