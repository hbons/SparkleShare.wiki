# Notification Service

SparkleShare uses a small script that handles update notifications between clients. By default it uses the one running on notifications.sparkleshare.org. The only information sent to this service is a hash of a folder identifier and a hash of the current revision. The service then tells the other connected clients that are subscribed to a folder that they can pull new changes from wherever your repository is hosted.

# Running your own

Having a centralised service to handle notifications is needed for a pleasant user experience. If you do feel uncomfortable with this you are able to run your own. Just run on your own server and edit the SparkleShare configuration to point to it: 
```
<folder>
   ...other stuff...
  <announcements_url>tcp://your-server:1234</announcements_url>
</folder>
```