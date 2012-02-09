# Implementing a backend

By default, SparkleShare uses Git to store and sync files. However, you can implement a custom backend to suit your needs with relative ease. It's possible to use an other version control system or some other custom protocol. This page tries to explain how to go about this.

## Overview

There are two abstract classes that need extending to get a working backend:

* <tt>SparkleFetcherBase</tt> takes care of the initial fetching of a remote repository,
* <tt>SparkleRepoBase</tt> implements the syncing algorithm and handles notifications between clients.

Here's an overview of all the members that need an implementation:

### SparkleRepoBase
```C#
// Constructors
public SparkleRepoGit (string path);

// Methods
public abstract bool SyncUp ();
public abstract bool SyncDown ();
public abstract List<SparkleChangeSet> GetChangeSets (int count);
protected void OnProgressChanged (double progress_percentage, string progress_speed);

// Properties
public abstract string Identifier { get; }
public abstract string CurrentRevision { get; }
public abstract bool HasRemoteChanges { get; }
public abstract bool HasLocalChanges { get; }
public abstract double Size { get; }
public abstract double HistorySize { get; }
```

### SparkleFetcherBase
```C#
// Constructors
public SparkleFetcherBase (string server, string remote_folder, string target_folder);

// Methods
public abstract bool Fetch ();
public abstract void Stop ();
protected void OnProgressChanged (double percentage);

// Properties
public abstract string [] Warnings { get; }
```

## Getting started

Put your files in <tt>SparkleLib/</tt>. You can create a subdirectory for your backend if you want (like the default backend <tt>Git/</tt>). Just make sure the files are added to the <tt>Makefile.am</tt> file for compilation.

It's important that your files and classes are named properly. For example: if your backend is called <tt>hg</tt>, then name your extended classes <tt>SparkleRepoHg</tt> and <tt>SparkleFetcherHg</tt>.

## Notes
All implemented members need to be blocking/synchronous.

## Testing
You can specify a backend type to use by appending it's name to the <tt>Remote Path</tt> value in the <tt>Add Hosted Project</tt> dialog. For example:

* <tt>/home/project.git</tt> uses the classes <tt>SparkleRepoGit</tt>, <tt>SparkleFetcherGit</tt> as its backend
* <tt>/home/project.hg</tt> uses the classes <tt>SparkleRepoHg</tt>, <tt>SparkleFetcherHg</tt> as its backend

## Explanation of Class Members

### SparkleRepoBase
#### Methods

```C#
public abstract bool SyncUp ();
// Sends changes to the remote repository
// Returns <tt>true</tt> on success, <tt>false</tt> on failure
// Git example: <tt>git add -A</tt>, <tt>git commit</tt> and <tt>git push</tt>
```

```C#
public abstract bool SyncDown ();
// Gets changes from the remote repository
// Returns <tt>true</tt> on success, <tt>false</tt> on failure
// Git example: <tt>git fetch</tt>, <tt>git rebase</tt> and resolve any conflicts
```

```C#
public abstract bool SyncUp ();
// Sends changes to the remote repository
// Returns <tt>true</tt> on success, <tt>false</tt> on failure
// Git example: <tt>git add -A</tt>, <tt>git commit</tt> and <tt>git push</tt>
```

```C#
List<SparkleChangeSet> GetChangeSets (int count)
// Returns a list of SparkleChangeSet objects describing the history of the project, limited by a count.
// Return null if your backend doesn't keep track of history
// Git example: parses <tt>git log</tt>
```

```C#
protected void OnProgressChanged (double progress_percentage, string progress_speed);
// Call this method from SyncUp () and SyncDown () when the syncing progresses
// This gives the frontend information about the progress. Optional.
```


2. SparkleFetcherBase
  * sdfsdfsd
  * dfgffddf