# Requisites:
* Windows Vista/7

# Installation:
1. Download and install node.js for Windows from nodejs.org.
2. Download NSSM (non-sucking service manager) from http://nssm.cc/download/?page=download 
3. Download fanout.js from https://github.com/hbons/fanout.node.js

# Run the server as a service

1. Open Control Panel and go to Firewall settings, then to Exceptions tab and click on Add port.
2. Enter name (for example SparkleShareNotificationServer) and port (default: 1986).
3. Click ok and ok again.
4. Open command line as an administrator.
5. Enter: nssm.exe install <name_of_your_service> c:\<path-to-nodejs>\node.exe c:\<path-to-fanout>\fanout.js
6. Enter: net start <name_of_your_service>
7. There's no seventh step.