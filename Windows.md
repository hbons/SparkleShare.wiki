## Windows support
	 	
There's a branch that compiles and runs on Windows: https://github.com/wimh/SparkleShare/tree/windows . 
	 	
However, it requires msysgit and openssh to be manually installed (install howto : https://github.com/wimh/SparkleShare/wiki ). SparkleShare's backend should already work with very little adjustments. There are a couple of things that need to be done before we can roll out a beta version for Windows:

* Integrate a status icon 	
* Gradually port the UI parts to using Windows Forms/WPF instead of GTK. (The Mac and Linux UI code can be used as a template, so only the widgets need to be replaced with the native versions). Integrate with Windows  well.
* Bundle msysgit
* Create a user friendly installer.
	 		 	
Help with the Windows port would be very welcome.