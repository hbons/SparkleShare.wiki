To use Putty **Pageant **instead of **ssh-agent**

    1. Download full Putty file: http://the.earth.li/~sgtatham/putty/latest/x86/putty-0.62-installer.exe
    2. Install it
    3. Import the key at %appdata%\Sparkleshare\YOUR_EMAIL.key with PuttyGen -> Conversion -> Import Key -> put the .key in. Then "Save Private Key" wherever you remember.
    4. Open Putty\pageant (Putty SSH Agent) and "Add Key" using the file you saved in step 3.
    5. Configure git to use plink (Putty SSH Backend): You should set up a environment var GIT_SSH pointing to "C:\Programs Files (x86)\Putty\plink.exe" (or wherever you installed in Putty). Further instructions http://www.mainelydesign.com/blog/view/git-plink-for-ssh-on-windows
    6. Close SparkleShare and run it again (to get the environment GIT_SSH loaded).
    7. Add the Repo

