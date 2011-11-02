## Backend
* **DONE** Allow different backends
* **DONE (using plain TCP and an occasional poll)** Have a more robust notification system. Possibly using XMPP (possibly http://www.zeromq.org/intro:read-the-manual) or Telepathy. Experimentation with 0mq and tcp is going on here: https://github.com/alexhudson/SparkleShare-Server-RnD
* **DONE** Allow plugins for various hosting services
* Support a new backend that focuses more on space efficiency instead of history (SFTP/Unison/rsync/git-annex to be decided)


## Windows support
There's a branch that compiles and runs on Windows: https://github.com/wimh/SparkleShare/tree/windows . 
However, it requires msysgit and openssh to be manually installed (install howto : https://github.com/wimh/SparkleShare/wiki ). SparkleShare's backend should already work with very little adjustments. There are a couple of things that need to be done before we can roll out a beta version for Windows:

* Integrate a status icon
* Gradually port the UI parts to using Windows Forms/WPF instead of GTK. (The Mac and Linux UI code can be used as a template, so only the widgets need to be replaced with the native versions). Integrate with Windows 7 well.
* Bundle msysgit
* Create a user friendly installer.

Help with the Windows port would be very welcome.

## Common UI
* **DONE** Aggregate all logs into one window with the ability to filter. Different colours for every folder event.
* **DONE (you can add notes in the event log)** Integrated messaging system like http://frenzyapp.com/
* Load new entries whilst scrolling through the log.
* Emblems on files in the file manager to indicate sync status.

## Mac UI
* **DONE** Use Growl notifications 
* **DONE** Translations
* Add SparkleShare to the Services menu to check out history of files and copy URLs
* Find a way to add SparkleShare to the Finder bookmarks. Code is there, but blocks on NSMutableArray/Dictionary support in MonoMac.

## Linux UI
* Integrate into GNOME Shell and **DONE** Unity