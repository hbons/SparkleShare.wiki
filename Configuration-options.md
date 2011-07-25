The options marked in bold are optional, the rest is mandatory.

```
<?xml version="1.0" encoding="UTF-8"?>
<sparkleshare>
  <user>
    <name>Hylke Bons</name>
    <email>hylkebons@gmail.com</email>
  </user>
  <folders_path>/home/user/custom/path</folders_path> // Optional
  <notifications>True</notifications> // Optional
  <folder>
    <name>SparkleShare-Design-Corner</name>
    <url>ssh://git@github.com/hbons/SparkleShare-Design-Corner</url>
    <backend>Git</backend>
  </folder>
  <folder>
    <name>SparkleShare</name>
    <url>ssh://git@github.com/hbons/SparkleShare</url>
    <backend>Git</backend>
    <announcements_url>irc://your-irc-server:1234</announcements_url> // Optional
  </folder>
  <folder>
</sparkleshare>
```