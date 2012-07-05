There are a few default configuration options you can override by putting them in the config.xml found in the hidden ~/.config/sparkleshare/ folder (~\AppData\Roaming\sparkleshare on Windows). They are "folders_path"; the locations of the folders you want to sync, "notifications; whether you want notification bubbles to pop up (this can also be toggled in the status icon menu, important notifications will still pop up) and "announcements_url" to specify your own announcements server to announce new changes to clients so they can sync instantly (by default a public anonymous server will be used).

```
<?xml version="1.0" encoding="UTF-8"?>
<sparkleshare>
  <user>
    <name>Hylke Bons</name>
    <email>hylkebons@gmail.com</email>
  </user>
  <fetch_gravatars>False</fetch_gravatars> // Optional
  <folders_path>/home/user/custom/path</folders_path> // Optional
  <notifications>True</notifications> // Optional
  <folder>
    <name>SparkleShare-Design-Corner</name>
    <identifier>f8f7d0976075daf78ed9f456976fae33e3b9bd18</identifier>
    <url>ssh://git@github.com/hbons/SparkleShare-Design-Corner</url>
    <backend>Git</backend>
  </folder>
  <folder>
    <name>SparkleShare</name>
    <identifier>f851e0a5d3ad20d345d3eae86ec5ed1eae998405</identifier>
    <url>ssh://git@github.com/hbons/SparkleShare</url>
    <backend>Git</backend>
    <path>/some/different/place</path> // Optional
    <announcements_url>irc://your-irc-server:1234</announcements_url> // Optional
  </folder>
</sparkleshare>
```