## Run Issues

###Windows 7
1. Close sparkleshare.exe and ssh-agent.exe
2. Remove %userprofile%\Sparkleshare and %userprofile%\AppData\Roaming\Sparkleshare
3. Re-run Sparkleshare

(Maybe you want to try: [Putty Pageant](https://github.com/hbons/SparkleShare/wiki/Using-putty-pageant-as-ssh-agent) instead ssh-agent.exe)

###Windows xp
1. Close sparkleshare.exe and ssh-agent.exe
2. Remove %USERDATA%\Sparkleshare and %USERDATA%\AppData\Roaming\Sparkleshare
3. Re-run Sparkleshare

## Sync Issues

###Windows
1. Remove/re-add repo
2. Check if github is working
3. Doublecheck [permissions](https://github.com/hbons/SparkleShare/wiki/Permissions) are correct according to [this document](https://github.com/hbons/SparkleShare/wiki/How-to-set-up-your-own-server).

> Note: Sparkleshare 0.8.4 has a known bug with non-ASCII characters.

###Mac
Whenever you see issue with the sync, consult the debug log: `~/.config/sparkleshare/debug_log.txt`

###Git
1. Git does not work with symbolic links, so if you have any in a project it will not sync.
2. Git must have permissions on the files in a project.
