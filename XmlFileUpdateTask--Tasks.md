## Update XML file 

This task edits the value if an attribute in a XML file based on a XPath filter

The prime use for this is to set environment specific value in web.config or app.config files

###Usage

- Filename e.g. $(SYSTEM.ARTIFACTSDIRECTORY)\myfile.dll.config
- XPath e.g. /configuration/appSettings/add[@key='A variable']
- Attribute e.g. value
- Value e.g. 'the new value'
