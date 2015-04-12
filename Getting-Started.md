## Setup the IDE
At first you have to [set up your IDE](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/wiki/Setup-your-IDE) (load the library etc). After you have done that we can start with the first example.

## First example (without gui) - LogLineCounter
As a first example we want to create a plugin that simply counts the logged lines. 
To get that plugin we create a new class the `LogLineCounter` that extends the `thobe.logfileviewer.plugin.Plugin`. On extending the `Plugin` we have to implement a bunch of methods. Most of them are needed to give some information about the specific plugin (such as a description, name, version, ...). 

### Constructor
```Java
public LogLineCounter( )
{// LogLineCounter - the name of the plugin and the corresponding thread
// LogLineCounter - the name of the log-channel for the plugin 
super( "LogLineCounter", "LogLineCounter.logging" );}
```
### Methods for obtaining the log-lines
These are the important methods. At this point you get the data you want to process and visualize.

```Java
public void onNewLine( ILogLine line )
{ // deprecated. nothing to do, since the LogFileViewer uses 
//onNewBlockOfLines instead
}

public void onNewBlockOfLines( List<ILogLine> blockOfLines )
{// here we can count and print out the number of lines
 this.numLogLines++;
 System.out.println( "#LLs=" + this.numLogLines );}
```
### Plugin life-cycle methods
```Java
public boolean onStarted( )
{// called on starting the plugin 
// other plugins might no be available at this point
return true;}

public boolean onRegistered( IPluginAccess pluginAccess )
{// called when this plugin is registered 
// other plugins are available at this point and can be
// referenced via IPluginAccess
return true;}

public void onLogStreamOpened( )
{// called whenever a new logstream (file or over ip) is opened
this.numLogLines = 0;}

public void onPrepareCloseLogStream( )
{// called whenever the current logstream will be closed
}

public void onLogStreamClosed( )
{// called whenever the current logstream is closed
}

public void onUnRegistered( )
{// called when this plugin is unregistered
}

public boolean onStopped( )
{// called when this plugin is stopped
return true;}
```

### Common information methods 

```Java
public int getMajorVersion( )
{return 0;}

public int getMinorVersion( )
{return 1;}

public int getBugfixVersion( )
{return 0;}

public String getPluginDescription( )
{return "Plugin counting log-lines";}

public String getNameOfMemoryWatchable( )
{return "LogLineCounter";}

public long getMemory( )
{// nothing to do since we don't consume mem
  return 0;}

public void freeMemory( )
{// nothing to do since we don't consume mem
}
```

### Configuration methods

```Java
public Pattern getLineFilter( )
{ // return null to get all log-lines,
  // use a pattern to get only specific log-lines
  return null;}

public IPluginUIComponent getUIComponent( )
{  // just return null since we have no gui
  return null;}
```

### The complete class
```Java
import java.util.List;
import java.util.regex.Pattern;

import thobe.logfileviewer.plugin.Plugin;
import thobe.logfileviewer.plugin.api.IPluginAccess;
import thobe.logfileviewer.plugin.api.IPluginUIComponent;
import thobe.logfileviewer.plugin.source.logline.ILogLine;

/*
 *  Copyright (C) 2014, Thomas Obenaus. All rights reserved.
 *  Licensed under the New BSD License (3-clause lic)
 *  See attached license-file.
 *
 *	Author: 	Thomas Obenaus
 *	EMail:		obenaus.thomas@gmail.com
 *  Project:    MyPlugin
 */

/**
 * @author Thomas Obenaus
 * @source LogLineCounter.java
 * @date Apr 12, 2015
 */
public class LogLineCounter extends Plugin
{
	private long	numLogLines;

	/* Constructor */
	public LogLineCounter( )
	{ // LogLineCounter - the name of the plugin and the corresponding thread
		// LogLineCounter - the name of the log-channel for the plugin 
		super( "LogLineCounter", "LogLineCounter.logging" );
	}

	/* Common information methods */
	@Override
	public int getMajorVersion( )
	{
		return 0;
	}

	@Override
	public int getMinorVersion( )
	{
		return 1;
	}

	@Override
	public int getBugfixVersion( )
	{
		return 0;
	}

	@Override
	public String getPluginDescription( )
	{
		return "Plugin counting log-lines";
	}

	@Override
	public String getNameOfMemoryWatchable( )
	{
		return "LogLineCounter";
	}

	@Override
	public long getMemory( )
	{
		// nothing to do since we don't consume mem
		return 0;
	}

	@Override
	public void freeMemory( )
	{
		// nothing to do since we don't consume mem
	}

	/* Configuration methods */
	@Override
	public Pattern getLineFilter( )
	{
		// return null to get all log-lines,
		// use a pattern to get only specific log-lines
		return null;
	}

	@Override
	public IPluginUIComponent getUIComponent( )
	{
		// just return null since we have no gui
		return null;
	}

	/* Methods for obtaining the log-lines*/
	@Override
	public void onNewLine( ILogLine line )
	{
		// deprecated. nothing to do, since the LogFileViewer uses onNewBlockOfLines instead
	}

	@Override
	public void onNewBlockOfLines( List<ILogLine> blockOfLines )
	{
		// here we can count and print out the number of lines
		this.numLogLines++;
		System.out.println( "#LLs=" + this.numLogLines );
	}

	/* Plugin life-cycle*/
	@Override
	public boolean onStarted( )
	{
		// called on starting the plugin 
		// other plugins might no be available at this point
		return true;
	}

	@Override
	public boolean onRegistered( IPluginAccess pluginAccess )
	{
		// called when this plugin is registered 
		// other plugins are available at this point and can be
		// referenced via IPluginAccess
		return true;
	}

	@Override
	public void onLogStreamOpened( )
	{
		// called whenever a new logstream (file or over ip) is opened
		this.numLogLines = 0;
	}

	@Override
	public void onPrepareCloseLogStream( )
	{
		// called whenever the current logstream will be closed
	}

	@Override
	public void onLogStreamClosed( )
	{
		// called whenever the current logstream is closed
	}

	@Override
	public void onUnRegistered( )
	{
		// called when this plugin is unregistered
	}

	@Override
	public boolean onStopped( )
	{
		// called when this plugin is stopped
		return true;
	}

}
```





