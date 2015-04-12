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
public void onNewBlockOfLines( List<ILogLine> blockOfLines )
{// here we can count and print out the number of lines
 this.numLogLines += blockOfLines.size();
 System.out.println( "#LLs=" + this.numLogLines );}
```
### Plugin life-cycle methods 
There are several methods for handling the plugins life-cycle. At this point we only need to know the point at which the log-stream (file or ip-connection) was opened. The remaining methods will be described in the following examples.
```Java
public void onLogStreamOpened( )
{// called whenever a new logstream (file or over ip) is opened
this.numLogLines = 0;}
```

### Common information methods 
The following methods you have to implement at least. The remaining methods will be explained in one of the following examples.
```Java
public int getMajorVersion( )
{return 0;}

public int getMinorVersion( )
{return 1;}

public int getBugfixVersion( )
{return 0;}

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
```

### The complete class
```Java
package thobe.logfileviewer.plugins.examples.llcounter;

import java.util.List;

import thobe.logfileviewer.plugin.Plugin;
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

	/* Methods for obtaining the log-lines*/
	@Override
	public void onNewBlockOfLines( List<ILogLine> blockOfLines )
	{
		// here we can count and print out the number of lines
		this.numLogLines += blockOfLines.size( );
		System.out.println( "#LLs=" + this.numLogLines );
	}

	/* Plugin life-cycle methods*/
	@Override
	public void onLogStreamOpened( )
	{
		// called whenever a new logstream (file or over ip) is opened
		this.numLogLines = 0;
	}
}
```

## Result
As a result you can see that this simple plugin prints the read lines to console.

![LogLineCounter in action](https://github.com/ThomasObenaus/LogFileViewerPluginAPI/blob/master/wiki/coding/getting-started/LogFileCounter_WO_GUI.png)