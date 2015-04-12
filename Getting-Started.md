## Set up your development environment

In this description we use Eclipse 4.4.1 as IDE. Since there are no really complex steps needed to configure your IDE for developing plugins for the LogFileViewer the description it should be possible to adopt the explanation easily to other IDE's. 

### 1. Create a new Java Project
Click `File>New>Java Project`
For example call it _MyPlugin_.

![create a new java project](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/wiki/coding/getting-started/NewJavaProject.png)

### 2. Download the plugin-api

* load the [library (thobe.logfileviewer.plugin.api.jar)](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/thobe.logfileviewer.plugin.api.jar?raw=true)
* load the [javadoc (thobe.logfileviewer.plugin.api_doc.zip)](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/thobe.logfileviewer.plugin.api_doc.zip?raw=true)
* load the [sources (thobe.logfileviewer.plugin.api_src.zip)](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/thobe.logfileviewer.plugin.api_src.zip?raw=true)

And copy these three files into a folder within your project-directory (e.g. `MyProject/libs`).

### 3. Add the library to your class-path
Click with the right mouse-button on your project (_MyPlugin_). On the context-menu chose `Build Path>Configure Build Path...`. Now in the opening dialog click `Add JARs...` and select the `thobe.logfileviewer.plugin.api.jar` from the directory `MyPlugin/libs`.

![Add library to project](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/wiki/coding/getting-started/ConfigureBuildPath.png)

### 4. Add source and javadoc 
Now publish the place where your IDE can find the sources and the javadoc of the plugin-api. Click with the right mouse-button on your project (_MyPlugin_). On the context-menu chose `Build Path>Configure Build Path...`. Now in the opening dialog expand the entry `thobe.logfileviewer.plugin.api.jar` and double-click on `Source attachment: (None)` to add the `thobe.logfileviewer.plugin.api_src.zip` and on `Javadoc location: (None)` to add the `thobe.logfileviewer.plugin.api_doc.zip`. 

