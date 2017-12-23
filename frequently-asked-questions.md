**_My Device Appears to be Stuck on 'Processing'. What Gives?_**  

There are at least two conditions that can lead this to occur:
1) If a data source takes longer to parse than the refresh cycle 
time set in the device's preferences, it may never actually finish
a refresh before being called to start the next one. The plugin 
attempts to control for this, but the best action to take is to 
increase the refresh time to give the device a chance to finish 
its job. 
1) The data source is so incredibly large that the time it takes 
to iterate over its contents can seem interminably long. 
The refresh should eventually finish, but that's probably an 
indication that the GhostXML plugin is not the right tool for the
job.

In either case, any other GhostXML devices should not be affected.

**_My Device's Authentication Doesn't Appear to be Working. What 
Gives?_**  
  
If your feed's data source requires authentication, it might be
one of two types: digest or basic.

- *Digest Authentication*  
  The GhostXML plugin supports digest authentication within 
the device configuration. Enable digest authentication by 
checking the appropriate box and entering your username and 
password. If digest authentication doesn't work for you, you 
should try basic authentication (described below). Digest 
authentication is the preferred authentication method becuase 
it sends your username and password as encrypted text.

- *Basic Authentication*  
  Basic authentication using the plugin is achieved by adding 
your username and password as a part of the feed's URL. This 
is done using the following convention: 
`https//username:password@www.resource.com/foo.xml`
Note that digest authentication is the preferred method since 
basic authentication sends your username and password as 
clear text (unencrypted text) which may be viewed by anyone.

**_I See the Plugin Supports Both XML and JSON. So why is it 
Called GhostXML?_**  

That's a good question.  When the plugin was originally 
introduced, it only supported XML. After it was released, 
someone suggested adding JSON to the plugin's repertoire.
It was thought that renaming the plugin would cause unnecessary 
confusion.
