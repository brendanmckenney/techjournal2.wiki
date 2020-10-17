Deliverable 5.  Research and Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group, Document this process in your tech-journal.  Provide:

Screenshot showing your gpresults
Screenshot of the mapped drive.
Link to your tech-journal article


- This process took quite a bit of research on my part in order to complete it properly

The first thig I completed in this process was the editing of a few settings in Group Policy Management so that there would be a location to make changes. When I first opened GPM, there was no group for the Sales group that I created in Active Directory, so I created this group in the same location of the domain and linked it to the original group I created so that changes made to the group policy would take effect globally. 

I then edited the group members once again, to include user Alice and give that user Full Control in the group. 

Once again in Group Policy Management Editor, I created a new mapped drive in User Configuration > Preferences > Windows Settings > Drive Maps
Once here, I completed the assignment by updating the characteristics of the Sales drive to be mapped to the S:\ drive. 






