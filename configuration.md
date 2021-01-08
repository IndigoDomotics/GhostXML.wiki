## Configuration
  All settings that affect the plugin’s overall operations are 
  found in the Plugin Configuration dialog. The settings are 
  divided into three sections: Server Timeout, Update 
  Notification Settings, and Debugging. Let’s look at each of 
  these in turn.
  ![Plugin Configuration Dialog](img/img_pluginConfigDialog.png)

## Server Timeout  
  The server timeout setting controls how long the plugin will 
  wait for each data source to respond. If the timeout is 
  reached, the plugin will cancel the update and try at the
  next scheduled update time. This way, an individual device 
  will not be stuck forever waiting for a source that isn't
  there.

### Update Notification  
  The plugin update notification settings tell the plugin to 
  alert you when a new version of the plugin is available. To 
  enable notifications, check the appropriate box and enter a 
  valid email address. This facility also requires that the 
  user enable Indigo’s ability to send and receive email 
  messages. The plugin does not send messages on its own or 
  collect any information about usage. All personal information 
  is stored on the user’s machine.

### Debugging  
  If things aren't working the way that you expect them to, 
  turning on the debugging facility within the plugin can help 
  us isolate the cause, and the output is tremendously useful 
  when reporting bugs. There are three levels of debug 
  logging—-Low, Medium and High. Selecting Low, provides a 
  minimal amount of debug logging (still a lot, really.) Medium 
  provides for a pretty massive amount of logging (but keeps 
  all sensitive data from being displayed.) A setting of High 
  will allow this sensitive information to be logged. Always 
  use care when posting log results to a public place.
