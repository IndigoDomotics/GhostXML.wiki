![Device Configuration Dialog](img/img_deviceConfigDialog.png)

- *Feed Type*  
  The plugin presently supports two types of data sources--JSON
and XML. Choose the proper feed type using the dropdown list.

- *Refresh Frequency*  
  The refresh frequency controls how often you would like to have
the data updated.  It is recommended that you set this value
to the longest useful time. Some data sources may only need
to be updated once per day.

- *Timeout*  
  The timeout frequency controls how long the plugin will wait for your
data source to respond. If the data source hasn't responded within the 
set time, the process call will be killed. The device will try again at
regular intervals. You will receive a log message if the plugin has found 
a need to kill a process call.

- *URL/Path*  
  This is the full URL to the JSON or XML data source. It can be
an online resource or a local file. The path should be constructed 
like this:
  - Online Resource  
  `http://www.website.com/filename.json`  
  `http://www.website.com/filename.xml`
  - Local File  
  `file:///Users/username/filename.json`  
  `file:///Users/username/filename.xml`

- *Use Authentication*  
  The plugin supports resources that require a username and 
password as long as the resource supports basic, digest, or token  
authentication. If authentication is required for your 
resource, select the appropriate method and enter the 
required credentials. It is up to you to determine whether
basic, digest or token authentication is appropriate for your
resource. (Note that older versions of the plugin also required users
to tick the 'Use Authentication' box. This is no longer required.)  

  Token auth: Supports a limited token authentication scheme in which:  
  1) the token is requested in an HTML POST request is sent to the URL 
provided in Link URL in the form: "pwd": "{{<PASSWORD>}}} and  
  1) The token can be added at the end of each request in the form: 
?access_token=<TOKEN>

  This has been demonstrated to work with the RainMachine irrigation 
controller. Other services might also work. Post questions to the Indigo forum.


- *Enable Substitutions*  
  The plugin supports variable substitutions for customizing 
the resource feed even more.

  First, create the Indigo variable that will contain
the custom setting.  Second, within the GhostXML device
configuration dialog box, tick the Enable Substitutions box
(if it's not already ticked). Enter the variable ID into the
appropriate box and add the substitution to the URL by 
including it in brackets like so `[A]` and `[B]`
(see the image below).

![Plugin Configuration Dialog](img/img_url_substitutions.png)

