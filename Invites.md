SparkleShare can open invites issued by servers. When the user accepts an invite, SparkleShare is automatically configured to use a repository, and the user's public key is automatically uploaded.

NB: Invites are not yet implemented in the Windows build, and will therefore only work on Linux and Mac. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sparkleshare>
  <invite>
    <address>ssh://git@github.com/</address>
    <remote_path>/hbons/Stuff</remote_path>
    <accept_url>https://www.sparkleshare.org/accept.php</accept_url> // Optional
    <announcements_url>tcp://notifications.sparkleshare.org:1986</announcements_url> // Optional
  </invite>
</sparkleshare>
```

Invite file names must end with the ".xml" extension. _address_ and _remote_path_ are the values you would normally fill in into the "Add Remote Project" window. _accept_url_ is the url SparkleShare sends the user's public key to using HTTP POST (var named "pubkey"). You want to make sure this url is only valid for a short period of time and uses HTTP Secure.

Systems that have SparkleShare installed listen to the sparkleshare:// protocol handler. This way you can simply point to your invite file on the web, and the SparkleShare client will handle the rest. For example:

```xml
<a href="sparkleshare://path/to/the/invite.xml">Click here to add this project to SparkleShare</a>
```

Where _sparkleshare://_ will be replaced by _https://_.

In the latest sources it is also possible to use the sparkleshare-unsafe:// protocol handler this will get the invite file over http.
This should only be used for development purposes, since this will reveal the whole URL to someone in between you and the server. 

```xml
<a href="sparkleshare-unsafe://path/to/the/invite.xml">Click here to add this project to SparkleShare</a>
```