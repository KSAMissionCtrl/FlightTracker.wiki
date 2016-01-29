This page will give you details on all the fields for all the databases used by the Flight Tracker and Crew Roster, some of which are shared between the two, others are used exclusively by one or the other.

**Shared Databases**  
[dbCatalog](#dbcatalog)  
[dbEvents](#dbevents)  

**Crew Roster Databases**  
[db[Kerbal Name]](#db[kerbalname])  

**Flight Tracker Databases**  
[dbBodies](#dbbodies)  
[dbMaps](#dbmaps)  
[db[Craft ID]](#db[craftid])

# dbBodies

These recordsets contain information that allows for the display of [orbital trajectory images](http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbol-System) to let people see where craft and planets are in their orbits at a given time.

It is tied indirectly to the menu on the right through the name of the recordsets (no spaces!).

If a body has no vessels in orbit, it does not need a recordset. Nor does an existing recordset *have* to be referenced.

Recordsets that are made to display the body only (and give access to a surface map) must only be named after the body. Other views (like an [overview of the Kerbin system](http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin-System)) can be named anything.

## Fields

`UT` - the time at which the data in this recordset should be displayed, in seconds since the start of the game  
`HTML` - the image map code that will display the image and links (images 840px wide)  
`UTC` - the text to print out in the time box that lets people know what time/date this orbital data displays  
`Key` - the position of the Key showing what color means what type of craft, in CSS top/bottom, left/right format  
`UTCPos` - same as above, used to keep both text areas clear of obstructing orbital lines as much as possible  
`Map` - if checked, it allows a dynamic map to be displayed containing various layers/overlays for that body (see [dbMaps documentation](#dbmaps) below)  
`[Relief]` - if checked, the dynamic map will allow the user to see satellite imagery of the body  
`[Slope]` - if checked, the dynamic map will allow the user to see slope data of the body  
`[Biome]` - if checked, the dynamic map will allow the user to see biome data of the body

The last three fields do not have to be included in a recordset of `Map` is always unchecked, as they will never be looked for in that instance.

# dbCatalog

Planets recordset contains all planets in the Kerbol system, each given a name and assigned a unique ID. Can include any additional planets, not just stock. This also contains all details needed for calculating orbital plots.

Moons recordset contains all moons in the Kerbol system, each given a name and assigned a unique ID. Their reference field links them to the planet they orbit. Like planets there can be additional moons besides stock. This also contains all details needed for calculating orbital plots.

Crafts recordset contains data on crafts within certain SOIs.

## Crafts Fields

`ID` - a unique number, used only for the database record. Can be anything as long as it's unique  
`DB` - the name of the database containing the craft information, minus the "db" prefix  
`Vessel` - the printed name of the vessel to appear in the menu tree  
`Type` - the name of a vessel description that corresponds to a PNG image file on the server, should match all in-game types (ship, probe, debris, etc)  
`Desc` - a description of the vessel that will appear as pop-up text when the link is hovered over. Text is constrained to within the menu area so description can be verbose, but shorter is better   
`Collection` - the ID for a twitter collection created in Tweetdeck and made into a widget  
`UT#` - the time in seconds from 0 epoch (UT) at which the vessel is within this SOI. A value of -1 moves vessel to the Inactive list. A value of -2 removes it from both Active & Inactive listings  
`Ref#` - the unique planet or moon ID that identifies the SOI the vessel is within  

Adding additional UT/Ref field pairs will cause the vessel to move from one SOI to another as the UT for that transition is passed. UT/Ref fields can be extended as much as needed, maintaining the paired values. They do not need to be named UT2/Ref2, UT3/ref3 etc. They do not need to contain a value, so long as any empty fields are at the end of a continuous run of field pairs.

## Moon/Planet Fields

`ID` - the reference number vessels use to determine what SOI they are within at a certain time. 0-49 for planets. 50+ for moons  
`Body` - the name of the body  
`[Ref]` - available and required only for moons, which links them to the planet that they orbit  
`Gm` - the gravitational constant for this body, taken from KSPTOT's bodies.ini file  
`Radius` - the radius of the body, in km, taken from KSPTOT's bodies.ini file  
`RotPeriod`- the rotational period of the body, in seconds, taken from KSPTOT's bodies.ini file  
`RotIni` - the amount the body is rotated at epoch 0, in degrees, taken from KSPTOT's bodies.ini file  
`AllowPlot` - checked if this body is supported by KSP.Leaflet (everything except Jool, Kerbol and any custom bodies)  

# dbEvents

Launches recordset contains a list of all future launches that will be displayed on the event clock
Maneuvers recordset contains a list of all future maneuvers that will be displayed on the event clock

## Events Fields

`UT` - the date at which this scheduled event will appear on the clock  
`CraftName` - the name of the craft that will be performing this event  
`CraftLink` - link to the craft page  
`EventDate` - date string in VBScript date format (dd-mmm-yyyy hh:mm:ss) for the time of the event (in local time!)
