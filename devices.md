![Device Configuration Dialog](img/img_deviceConfigDialog.png)

- *URL Path*  
  This is the full URL to the JSON or XML data source. It can be
an online resource or a local file. The path should be constructed 
like this:
  - Online Resource  
  `http://www.website.com/filename.json`
  `http://www.website.com/filename.xml`
  - Local File  
  `file:///Users/username/filename.json`
  `file:///Users/username/filename.xml`

- *Feed Type*  
  The plugin presently supports two types of data sources--JSON
and XML. Choose the proper feed type using the dropdown list.

- *Refresh Frequency*  
  The refresh frequency controls how often you would like to have
the data updated.  It is recommended that you set this value
to the longest useful time. Some data sources may only need
to be updated once per day.

- *Enable Substitutions*  
  The plugin supports variable substitutions for customizing 
the resource feed even more.

  First, create the Indigo variable that will contain
the custom setting.  Second, within the GhostXML device
configuration dialog box, tick the Enable Substitutions box
(if it's not already ticked). Enter the variable ID into the
appropriate box and add the substitution to the URL by 
including it in brackets like so `[A]` (see the image below).
![Plugin Configuration Dialog](img/img_url_substitutions.png)

- *Use Digest Auth*  
 The plugin supports resources that require a user name and 
password as long as the resource supports digest authentication.
If authentication is required for your resource, tick the 
Use Digest Auth box and enter the appropriate user name and
password.
