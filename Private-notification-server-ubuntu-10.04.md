# Private notification server ubuntu 10.04
# Requisites

* Ubuntu 10.04 LTS Server (You can also use Desktop or other flavour as long as it is 10.04)

# Prepare packages

```
sudo apt-get install python-software-properties
sudo add-apt-repository \
ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install npm
sudo mkdir /usr/local/sparkleshare_notification_server/
cd /usr/local/sparkleshare_notification_server/
sudo npm install winston
```
# Obtain fanout.node.js
Now let's get latest version of fanout.node.js and let's save into our custom sparkleshare notification server directory.

```
sudo wget "https://github.com/hbons\
/fanout.node.js/raw/master/fanout.js" \
-O /usr/local/sparkleshare_notification_server\
/fanout.js
```
# Create script to run fanout.node.js

```
sudo nano /usr/local/bin\
/sparkleshare_notification_server.sh
```

with the following contents:
```
#!/bin/bash
cd /usr/local/sparkleshare_notification_server
node fanout.node.js
```

Let's give it executable permissions:
```
sudo chmod +x /usr/local/bin\
/sparkleshare_notification_server.sh
```
# Run the server at boot

There are many ways of doing it. One the easiest ways is to edit:
```
/etc/rc.local
```
file.

And add this line
```
/usr/local/bin\
/sparkleshare_notification_server.sh &
```
just before:
```
exit 0
```
line.

# Notification port

Default notification port is 1986.

You can edit this line:
```
var client_port = 1986;
```
near at the bottom of:
```
fanout.js
```
file to change it to suit your needs.

# Manual run

If you want to run the server without having to reboot it (When you reboot it /etc/rc.local is run) you will just have to type:
```
/usr/local/bin\
/sparkleshare_notification_server.sh &
```