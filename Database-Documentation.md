This page will give you details on all the fields for all the databases used by the Flight Tracker and Crew Roster, some of which are shared between the two, others are used exclusively by one or the other.

**Shared Databases**  
dbCatalog  
dbEvents  

**Crew Roster Databases**  
db[Kerbal Name]  

**Flight Tracker Databases**  
[dbBodies](#dbbodies)  
dbMaps  
db[Craft ID]

# dbBodies

These recordsets contain information that allows for the display of orbital trajectory images to let people see what craft are doing around a body.

It is tied indirectly to the menu on the right through the name of the recordsets (no spaces!)

If a body has no vessels in orbit, it does not need a recordset. Nor does an existing recordset *have* to be referenced

Also note that the dynamic flag display depends on the recordset for an individual body being named only for that body - i.e. Duna's recordset 

should not be named "DunaOrbits" or anything like that, just "Duna" so that it can be converted to "DUNA" and be properly referenced by the dynamic

map to show Duna's surface when it loads. Anything else, like an over view of the entire Duna system or Kerbol system, can be named whatever you want

## Fields

UT - the time at which the data in this recordset should be displayed, in seconds since the start of the game
HTML - the image map code that will display the image and links (images 840px wide)
UTC - the text to print out in the time box that lets people know what time/date this orbital data displays
Key - the position of the Key showing what color means what type of craft, in CSS top/bottom, left/right format
UTCPos - same as above, used to keep both text areas clear of obstructing orbital lines as much as possible
Map - if checked, it allows a dynamic map to be displayed containing various layers/overlays for that body (see Maps db definition below)