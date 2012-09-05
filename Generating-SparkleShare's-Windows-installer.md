This page decsribes how to create an installer.  
Users (and most developers) don't need to care about this.

1. Set up variable %wixBinDir%
2. Run build.cmd

<!--
1. Download and compile SparkleShare if you haven't done it yet.
2. Download and install WiX from http://wixtoolset.org
3. Add WiX's `bin` directory to your system `PATH`.
4. Open a terminal in the `SparkleShare/Windows` directory.
5. Run `candle SparkleShare.wxs`
6. Run `light -ext  WixUlExtension SparkleShare.wixobj`
-->