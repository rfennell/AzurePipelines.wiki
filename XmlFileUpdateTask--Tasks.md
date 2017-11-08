## Update XML file 

This task edits the value if an attribute in a XML file based on a XPath filter. This task is written in Typescript (Node.JS) so is cross platform supporting both Windows, Linux and Mac build/release agents

The prime use for this is to set environment specific value in web.config or app.config files

### Usage

- Filename e.g. $(SYSTEM.ARTIFACTSDIRECTORY)\myfile.dll.config [can include wildcards $(SYSTEM.ARTIFACTSDIRECTORY)\*.config]
- XPath e.g. /configuration/appSettings/add[@key='A variable']
- Attribute e.g. value [optional: if left blank the InnerText on the selected node will be updated]
- Value e.g. 'the new value'
- Recurse e.g. True (whether any wildcards in the filename should be searched for recursivally)