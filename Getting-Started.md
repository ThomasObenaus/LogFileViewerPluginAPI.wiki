## Setup the IDE
At first you have to [set up your IDE](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/wiki/Setup-your-IDE) (load the library etc). After you have done that we can start with the first example.

## Examples
* [LogLineCounter - an example without gui](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/wiki/LogLineCounter)

## Create / publish your plugin
You have to create a jar-file containing all needed classes including the ones of the used plugin-api and other referenced libraries. Therefore you can simply use this [ant-script](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/wiki/coding/getting-started/build_plugin.xml). 
### Adjust the ant-script
1. Change the attribute `name` to your project-name (this name will be the name of the generated jar-file).
```XML
<project name="YOUR.PROJECT.NAME" basedir="." default="create-jar">
```
2. Set the correct values for the following properties:
```XML
<property name="LLC.Program-Version" value="0.1.0" />
<property name="LLC.License" value="YOUR LICENSE" />
<property name="LLC.Copyright" value="YOUR COPYRIGHT" />
<property name="LLC.Author" value="YOUR NAME" />
<property name="LLC.Contact" value="YOUR EMAIL" />
```
3. Add all referenced libraries you need (thobe.logfileviewer.plugin.api.jar is already added). 
```XML
<unzip src="${LLC.eclipse.lib.dir}/thobe.logfileviewer.plugin.api.jar" dest="${LLC.jar.dir}" />
<unzip src="${LLC.eclipse.lib.dir}/ANOTHER.LIB.jar" dest="${LLC.jar.dir}" />
```

## Use the plugin in the LogFileViewer

To use your plugin you just have to copy the generated jar-file into the plugin-directory of the LogFileViewer. Typically it is configured as the folder `plugins` in the root folder of your LogFileViewer (-> `LocationOfYourLogFileViewer/plugins`).





