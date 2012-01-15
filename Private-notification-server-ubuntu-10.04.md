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
