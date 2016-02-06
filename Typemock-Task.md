##Typemock Task##

This task takes all the same argument as the standard VSTest build task (as it will normally be used as direct replacement for the VSTest task), with the addition of

- The company the instance of Typemock is licensed to
- The licensed key
- The path to the Typemock autodeployment folder in source control

A discussion of the development and usage of this Typemock task can be found in [this blog post](http://blogs.blackmarble.co.uk/blogs/rfennell/post/2015/09/08/Running-Typemock-Isolator-based-tests-in-TFS-vNext-build.aspx).

Typemock provide documentation on the general use Isolator in build systems in their [online documentation](http://www.typemock.com/docs?book=Isolator&page=Documentation%2FHtmlDocs%2Fintegratingwiththeserver.htm) 
