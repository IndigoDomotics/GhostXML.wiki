*My Device Appears to be Stuck on 'Processing'. What Gives?*  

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

