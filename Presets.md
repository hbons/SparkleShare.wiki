The preset feature makes it possible to add your own presets file.
It is possible to preset an address or a complete address and repository.

**Example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<sparkleshare>
  <preset>
    <info>
      <name>YourRepoName</name>
      <description>Short description</description>
      <icon>image.png</icon>
      <backend>Git</backend>
    </info>
    <address>
      <value>ssh://git@domain.com/</value>
      <example></example>
    </address>
    <path>
      <value></value>
      <example>/project</example>
    </path>
  </preset>
</sparkleshare>
```