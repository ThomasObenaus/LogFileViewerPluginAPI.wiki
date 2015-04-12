## Setup the IDE
At first you have to [set up your IDE](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/wiki/Setup-your-IDE) (load the library etc). After you have done that we can start with the first example.

## First example - LogLineCounter
As a first example we want to create a plugin that simply counts the logged lines. 
To get that plugin we create a new class the `LogLineCounter` that extends the `thobe.logfileviewer.plugin.Plugin`. On extending the `Plugin` we have to implement a bunch of methods. Most of them are needed to give some information about the specific plugin (such as a description, name, version, ...). 






