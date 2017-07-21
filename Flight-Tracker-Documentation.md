# Table of Contents

[What is the Flight Tracker?](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#what-is-the-flight-tracker)  
|--> [Cookie Use Policy](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#cookie-use-policy)  
[Body Overviews](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#body-overviews)  
|--> [Controls](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#controls)  
|--> [Selected Objects](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#selected-objects)  
|--> [Figure Options](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#figure-options)  
[Surface Map](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#surface-map)  
|--> [Map Base Layers](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#map-base-layers)  
|--> [Map Overlays](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#map-overlays)  
||||--> [Flags](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#flags)  
||||--> [Points of Interest](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#points-of-interest)  
||||--> [Anomalies](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#anomalies)  
||||--> [Labels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#labels)  
||||--> [Orbiting Vessels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#orbiting-vessels)  
||||--> [Ground Vessels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#ground-vessels)  
[Vessel Details](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#vessel-details)  
|--> [Mission States](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#mission-states)  
|--> [General Features](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#general-features)  
||||--> [Infobox](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#infobox)  
||||--> [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display)  
||||--> [Content Area](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#content-area)  
||||--> [Menu & Filters](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#menu--filters)  
||||--> [Event Calendar](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#event-calendar)  
||||--> [Twitter Stream](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#twitter-stream)  
||||--> [Popout Window](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#popout-window)  
||||--> [Archive Data](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#archive-data)  
|--> [State/Vessel-Specific Features](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#statevessel-specific-features)  
||||--> [Prelaunch](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#prelaunch)  
||||--> [Launch/Ascent](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#launchascent)  
||||--> [Orbital](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#orbital)  
||||--> [Propulsive](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#propulsive)  
||||--> [Landed](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#landed)

# What is the Flight Tracker?

The Flight Tracker gives you the ability to visualize the planets, moons, vessels and more that exist in the [Kerbal Space Agency](http://www.kerbalspace.agency/) universe. Instead of having to be told constantly what is happening, you can come here and see for yourself!

The Flight Tracker works similar to how Kerbal Space Program works. It takes [keplerian orbital elements](https://en.wikipedia.org/wiki/Orbital_elements#Keplerian_elements) for the vessel at a given state and calculates the position, altitude and velocity of the spacecraft based on the current time. There are a number of other calculations performed based on the current time and vessel position, such as solar energy output and signal delay. There is no server-side KSP game running all the time, you're simply seeing various vessel states projected out to real time. This image will provide an example of how the Flight Tracker's calculations match up to what is happening at the same time in the game:

[![](http://i.imgur.com/fTgODPx.png)](http://i.imgur.com/fTgODPx)

In addition to letting you know where a vessel or body is, the Flight Tracker also provides additional information to help keep track of missions and generally help you to stay on top of what's going on in the Kerbol System (and beyond?)

For more on KSA operations, see our [About page](http://www.kerbalspace.agency/?page_id=697).

## Cookie Use Policy

The Flight Tracker uses cookies stored on your computer via the web browser to enable certain features of the website (declared in the sections below where used). It does not store tracking information nor use any third party cookies for analytics or other data gathering. The Flight Tracker's core functionality will not be affected should cookies be disabled, at the expense of certain usability features.

# Body Overviews

![](http://i.imgur.com/yIucffY.png)

To get an idea of what the orbits and positions of bodies & vessels in the Kerbol system look like, you can use the [body overview page](http://www.kerbalspace.agency/Tracker), which is also the default view of the Flight Tracker. From here, you can set out and explore all the planets and moons in the system. You can also use the menu on the right to jump straight to a planet/moon/system overview if you are viewing another page that doesn't otherwise have a means of getting you there.

## Controls

The figure requires focus to manipulate, which means you may have to click somewhere within it (and not on one of the option checkboxes or the info box) before you can alter the view.

**Rotate** - Click and hold the left or right mouse button and drag   
**Pan** - Click and hold the middle mouse button and drag   
**Zoom** - Scroll the mouse wheel. The figure will zoom in/out based on the current location of the mouse cursor   
**Selection** - Areas that can be left-clicked will become highlighted when the mouse cursor is over them   
**Reset** - Clicking on the refresh icon in the upper-right corner will reset the figure to the state it was when the page was first loaded

## Selected Objects

### Planets & Moons

When you click on a planet or moon, an info box will appear in the upper-left corner containing data for that body. You will also get options depending on the body:

**Show/Hide Nodes** - Make the Ap/Pe/AN/DN nodes visible for this orbit only. Selecting this option will override the global option, and the nodes will remain visible until they are toggled off again through the info box (if the box is closed, the setting will remain & be remembered the next time it is opened).   
**View System** - If the body has moons, you can jump to a new figure that will show the orbits of these moons, as well as any vessels in the system.   
**View Body** - If the body has any vessels in orbit lower than a certain altitude, you can jump to a new figure to see these orbits.   
**View Surface** - If the body has a [Surface Map](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#surface-map) available, you can load it from here.

Some moons are too small to be seen easily when zoomed out and names are hidden, so you are able to click on their orbit lines to bring up the info box, which will also display their name to mark their location as long as the info box remains open.

### Vessels/Asteroids

When you click on a vessel or an asteroid, an info box will appear in the upper-left corner containing data for that object. You will also get options depending on the object:

**Show/Hide Nodes** - Same as for planets/moons.   
**View Craft Page** - Jump to the [Vessel Details](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#vessel-details) for this object.

## Figure Options

At the bottom are some checkboxes and also a Vessel Key depending on the figure.

**Show Nodes** - Makes visible/hidden all the nodes in the figure. When unselected, any nodes made visible for individual orbits via the info box will remain visible.   
**Show Names** - Makes visible/hidden the labels for all the bodies and objects in the figure.   
**Reference Line** - makes visible/hidden the line running through the plane of the system. Clicking on it when visible will cause the view to re-orient along the X-Y axis.   
**Vessel Key** - When numerous types of craft are visible in the figure, this key in the lower-right corner will appear to identify what colors represent what types of vessels and allow you to show/hide individual types to declutter the view.

# Surface Map

The surface map is only available to planets & moons that have been explored by the KSA, mainly by [SCANSat](http://forum.kerbalspaceprogram.com/threads/80369-0-23-5-SCANsat-v6-0-Real-Scanning-Real-Science-at-Warp-Speed%21-May-17) mapping satellites. Surface maps also do not exist for gas planets. You can access the surface map directly from a [Vessel Details](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#vessel-details) page dynamic map if it is in orbit over the body, or you can access the surface map through the body overview by clicking on the body itself. You can close the map with the X in the upper-right corner. 

You can jump to any specific point on the map on load by supplying lat/lng coordinates using the `center` variable. For example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&center=-0.1099,-74.6191` will center the map over KSC. By default it is loaded centered on the meridian and equator. Including the `map` option set to `true` will open the map upon page load. If this is not included, the `center` command (and others below) will still happen, but you will just have to open the map yourself to see it.

You can also place a pin on the map with the `loc` variable, and attach text or HTML that will show up in a popup as well. For example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&loc=-0.1099,-74.6191,<a href="going nowhere">Look a link!</a><br><b>It's a trap!</b>` You can chain together as many `loc` variables as you want

## Map Base Layers

![Base Layers](http://i.imgur.com/zoIlB01.png)

Depending on what type of scans have been done of the planet, you will be allowed to select various base layers including Relief (terrain), Slope and Biome from the layers control in the upper-right corner of the map. All maps that are available to be viewed will have a Satellite/Aerial layer as default. 

You can link to a specific layer by including the `base` option in the URL - for example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&base=biome` will load the map with the Biome layer selected (if it is available).

## Map Overlays

![Overlays](http://i.imgur.com/QchWINF.png)

Depending on the body, what has been explored and what is in orbit around it, you will have various options below the base layers, any or all of which can be active together to show more information on the map. 

You can load a map with any number of overlays already selected using the `layers` variable in the URL - for example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&layers=probe,flags,POI` will show the map with the Flags, Points of Interest and a vessel layer already visible (when available to be rendered).

### Flags

![Flags Overlay](http://i.imgur.com/pVz0X5c.png)

Any flags that have been planted on the surface of the body will show up at their locations, and you can click on each of them to learn more about the flag and possibly jump to a mission report or image that provides additional context and information.

![KSC Flags](http://i.imgur.com/Rcni8Pq.png)

In the special case of Kerbin, a flag marker will appear at KSC's location. Clicking on it will display an aerial image of KSC showing any flags planted in the immediate vicinity of the space center. Hovering over the flags will bring up additional information and a link to a mission report or image that provides additional context and information.

This layer can be shown with the `flags` option added to the `layers` URL variable.

### Points of Interest

![POI Overlay](http://i.imgur.com/Xa53hiu.png)

Locations on the surface that one might find interesting are marked with these pins. Clicking on them will reveal what makes this location worth mentioning.

This layer can be shown with the `poi` option added to the `layers` URL variable.

### Anomalies

![Anomalies Overlay](http://i.imgur.com/zlsRgDG.png)

Strange signatures picked up by orbiting probes are marked with these pins. Clicking on them will reveal whatever additional information, if any, has been collected about this signature.

This layer can be shown with the `anomalies` option added to the `layers` URL variable.

### Labels

![Labels Overlay](http://i.imgur.com/ct4UW5B.png)

The names of craters, rivers, lakes, cities, etc will be marked with labels. Hovering over the label marker will show the name of the feature, clicking on it will center and zoom the map all the way in on that location. Got a cool name for something? Send it and lat/lng coordinates to [dkerman@kerbalspace.agency](mailto:dkerman@kerbalspace.agency) for consideration.

This layer can be shown with the `labels` option added to the `layers` URL variable.

### Orbiting Vessels

![Orbiting Vessels Overlay](http://i.imgur.com/FEsbC75.png)

There are 5 types of orbiting vessels that the surface map can show ground plots for: Ship, Probe, Debris, Station and Asteroid. Only the types of vessels in orbit over the body will be available to select for display. When the page initially loads, all vessel plots are computed asynchronously one after another. This allows the rest of the page and browser to function, but means it could take several seconds for all orbits to load. The layers control on the map will say "Loading Vessels..." if more vessel types are waiting to finish loading.

![Vessel Selection](http://i.imgur.com/Q3rJChH.png)

Once all vessels of a type are loaded, their ground plots can be displayed, including any upcoming maneuver node or SOI exit event. Because this can make the map cluttered, you can either click on the vessel, SOI or maneuver node marker or a vessel ground plot and it will show the accompanying information box and highlight the entire orbit to make it easier to see among the rest. The information box will give you an overview of the vessel, its current position, altitude and speed, a link to its [Vessel Details](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#vessel-details) and timing information for any maneuver or SOI escape event along its current orbit.

If you leave the surface map open and a vessel runs to the end of its orbit, another orbit will be calculated without refreshing the entire page (unless that vessel is exiting the SOI of the body, then it will not be redrawn).

These layers can be shown with their name added as an option to the `layers` URL variable.

### Ground Vessels

There are 3 types of ground vessels that the surface map can show locations for: Rover, Base and Lander. Only the types of vessels landed on the surface of the body will be available to select for display. Each will be shown with a marker icon, clicking on them will bring up an information box that will give you an overview of the vessel and a link to its [Vessel Details](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#vessel-details).

These layers can be shown with their name added as an option to the `layers` URL variable.

### Terminator & Celestial Bodies

![](http://i.imgur.com/oKwiCEW.gif)

You can opt to view the position of the Sun, and when it is visible you will also see the terminator lines marking the transition from night to day along the surface.

If the body is orbited by any moons, you can opt to show them as well once their orbits have been calculated after any orbiting vessels are plotted.

These layers can be shown with their name added as an option to the `layers` URL variable.

# Vessel Details

Each vessel has its own page that contains everything you would need to know about it. This page represents the core of the Flight Tracker and is very extensive in what it can display based on the type of vessel and the current state of the vessel being viewed. Still, it sticks to a standard format for displaying vessel details and we'll familiarize ourselves with the general functionality before delving into the specifics of certain vessel types and states.

## Mission States

The most important thing to understand about the Flight Tracker, and partially explained in the [introduction section](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#what-is-the-flight-tracker) at the beginning of this article, are mission states. Each vessel's history is comprised of various states, which represent a change to the vessel's properties at a specific point in time. From that information, the Flight Tracker derives the data to show you what the craft is doing _now_ as opposed to just when that state occurred. A typical state transition example for an orbital vessel would be prelaunch -> launch/ascent -> orbit. From that point, depending on the mission, state updates could be frequent or infrequent. 

![](http://i.imgur.com/i6fQprg.png)

The Flight Tracker gives you the ability to not only see the current state of the vessel, but page back through all previous states and essentially re-live the entire mission to date. Jumping backwards and forwards in time has various effects on the display of the page, all of which will be covered in the various sections following this one. 

## General Features

The vessel details page is broken up into several distinct areas that retain their general use across all situations. We'll cover them individually in the following sections.

### Infobox

![](http://i.imgur.com/fTysVcx.gif)

This area is used to give a visual look at the vessel as well as details about its mission and history. The visual look can come in the form of an image, a 3D model or a video. We'll discuss the video in the [Launch/Ascent State](todo) specifics, but in all other cases this area will contain a static 2D image and possibly a 3D [Sketchfab](https://sketchfab.com/KSA_MissionCtrl) model view as well.

The 2D static image will always show two things: the body this vessel is located on or in orbit around, and what the vessel currently looks like. At the bottom will be a description of the current state the vessel is in - if you click this title a text caption will scroll up to cover the image and provide additional details about the current state, perhaps with a link to even more information. It will drop back down when you move your cursor off the image.

If a 3D model of the vessel is not available, then the 2D image can be rotated 90° at a time by clicking the arrow buttons that appear when you hover your mouse cursor over the image. You will also see hotspots appear over the craft and hovering your mouse cursor over them will reveal detailed information on all the parts shown in the image.

When available, you will see a Sketchfab icon in the upper-left corner of the vessel image. It will go away if you scroll up the vessel state extended description, but come back once the text is hidden again. Clicking on this icon will hide the 2D image and show you a 3D model view of the vessel that you can rotate/pan/zoom with your mouse, as well as click to see descriptions for certain parts of the vessel. Closing the 3D view will bring back the 2D image.

### Data Display

![](http://i.imgur.com/8MRxqfo.gif)

Specifics about the vessel that are important to see at a glance are all listed together here. The contents of this area depend greatly on the type of vessel and its current state. You will also see data vary for vessels of the same type - a ship that has docking ports will show them in this area, while a ship that doesn't won't have an entry for them to say "none", it just won't exist. 

Because space is an issue given the amount of data to be shown, vessels with more than 5 resources aboard will sport scroll arrows to let you see them all on a single line. Other icon fields like crew listings will wrap to another line if needed, because scrolling through the exact same or similar icon does not work well. These fields also have a small chance of growing that large.

To also save space, a lot of data is placed in tooltips. All images in the Data Display contain tooltips with additional information that will appear when your mouse cursor is hovered over them. Additionally, any text with a dotted underline also contains additional tooltip data related to the field they represent. Some of these tooltips also update their contents in real-time.

The Data Display (with the one exception during the [Launch/Ascent State](todo) state) always contains the state transition lists that you can use to jump from state to state in the vessel's history. If you are at the current state, the Next list will be disabled, except if there is an event that has been scheduled for the future. In this case it will contain a single entry you can hover over with your mouse cursor to see a tooltip containing additional information (mobile users can select it to see the details). If there is a mission report available for the currently-selected state, you will see a link to it between the state transition lists, otherwise you will be directed to the twitter account for any latest updates (although it is better to just reference the [Twitter Stream](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#twitter-stream) to the right).

The Data Display will always contain the time stamp that lets you know when the data shown was last updated.

### Content Area

![](http://i.imgur.com/IZY6qeC.png)

The area below both the Infobox and Data Display is reserved to show more visual details about the vessel. This can come in many forms depending on the state of the vessel. Common examples are shown above, including a dynamic surface map with markers, orbital plots, a static orbit display, and blueprint images. There are no general features of the Content Area to discuss here, as whatever it shows defines its use, but it will be covered more in the [State/Vessel-Specific](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#statevessel-specific-features) sections below.

### Menu & Filters

![](http://i.imgur.com/xJJwqhC.gif)

The right-side of the screen contains the Menu, which will show you all the vessels that have ever been in operation. The Menu has two main states, the default of which shows all active vessels - which refers to any vessels that are currently undergoing missions or being tracked in orbit (debris) - and are grouped by the body that they are currently orbiting or landed on. Clicking on the filter to show inactive vessels will update the Menu to show any vessels that have been destroyed or have completed their missions (no more state updates) and group them by vessel type.

Hovering your mouse cursor over a vessel will show a tooltip containing a brief description of that vessel's mission, while clicking on a vessel will bring you straight to its details page. When viewing the Active Vessel Menu, clicking on a body like Mun or Moho will take you directly to its Planetary Overview. In the case of a body like Kerbin or Duna that contains moons, you will be taken to its System Overview. (See the [Body Overviews](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#body-overviews) section for more)

When viewing the Active Vessels Menu, in addition to the link for inactive craft you will see several additional filters. Clicking on any of them will remove all but that vessel type from the menu. If that vessel type does not exist, the menu will inform you it could not find any matching vessels. An "All" filter will allow you to bring back every vessel type. Your filter selection will persist across pages, but reset to All Active Vessels when you leave and return to the website.

At the bottom of the Menu tree there will always be a direct link to the [Crew Roster](https://github.com/Gaiiden/FlightTracker/wiki/Crew-Roster-Documentationhttps://github.com/Gaiiden/FlightTracker/wiki/Crew-Roster-Documentation).

**Notifications (Cookies Only)**

![](http://i.imgur.com/xsrmP54.jpg)

If you have cookies enabled you can see what vessels have had states updated or have been added since your last visit to the Flight Tracker. Notifications are not pushed, so you will have to refresh or visit a new page in the Flight Tracker for any new notifications to show up. Visiting that vessel's details page will remove the notification. In the future we may also add support for [push notifications](https://developer.mozilla.org/en-US/docs/Web/API/Push_API).

### Event Calendar

![](http://i.imgur.com/KiA3pyp.gif)

The Event Calendar shows you the current local time at KSC, the current UTC offset and any planned launches or maneuvers. On various devices the displayed time can vary by a few seconds, no more. For more on how time affects operations for the KSA and why you're seeing an Earth clock, see our [About page](http://www.kerbalspace.agency/?page_id=697).

Future events will show up with details on the event including exact local time and a countdown timer with a link to the vessel attached to the event. Hovering your mouse cursor over the link will display a tooltip containing a brief description about the event.

Below each active event is a checkbox you can check to tell the site you would like to be reminded of the event 5 minutes prior to its scheduled time. At that time the page will pop up an alert window giving you the option to jump straight to the vessel's detail page. This alert will steal focus off your current browser tab or cause the Flight Tracker tab to blink in order to grab your attention (browser-dependent). Once the event is closer than 5 minutes this option will disappear.

There is a known issue that leaving the Flight Tracker running in a background tab can cause it to receive a lower priority and fall behind in keeping time, which will affect this feature.

**Note:** reminders will not work if the Flight Tracker is not loaded in a tab/window when the reminder is supposed to fire. In the future we may enable support for [push notifications](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) that would remove this limitation.

**Cookie Feature:** if you have cookies enabled the Flight Tracker will save your reminder selections from session to session (leaving the site and returning). 

### Twitter Stream

Below the Event Calendar is a twitter widget that will, depending on the situation, contain a live feed from the [@KSA_MissionCtrl](https://twitter.com/KSA_MissionCtrl) account or a timeline of tweets specific to the vessel and its mission. You can use this widget to browse the timeline, add us to your follow list and tweet directly to our twitter account if you also have an account.

**Note:** The live feed version only updates every 30s or so with new tweets (this is not under our control), so during a [Launch/Ascent state](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#launchascent) you may not receive updates that are always in sync with the telemetry data being shown.

### Popout Window

In the footer links below the Content Area you have the option to open the current vessel in a separate window sized to fit the content of the vessel details page. This can be useful if you want to monitor more than one vessel at a time or just want to move it off to a separate monitor. You may be asked to allow your browser to enable the website to create new windows and maybe have to click the link a second time.

**Note:** to prevent the popup from getting hidden beneath other windows and forgotten, clicking on an external link will close the window.

### Archive Data

A tag icon next to the name of the vessel will open up additional tabs that will pull up images of the vessel that have been posted to our [flickr](https://www.flickr.com/photos/kerbal_space_agency/albums) account as well as any entries related to the vessel that have been posted on [our website](http://www.kerbalspace.agency/). This is a very useful means of quickly learning more about the vessel and its mission history.

This tag icon will also appear beside the names of bodies in the [Body Overviews](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#body-overviews) page and perform the same function.

## State/Vessel-Specific Features

Now that we have covered all the general uses and operations of the Vessel Details page, we can take a look at how it displays data for certain situations vessels can find themselves in over the course of a mission. In each state, there can also be variances in data shown based on the type of vessel.

### Prelaunch

![](http://i.imgur.com/ELsIvq9.png)

When a vessel is first added to the Flight Tracker it will be in a Prelaunch state, which can take several forms as shown in the images above.

The [Infobox](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#infobox) will show the vessel as it will appear on the launchpad or at the start of the mission, and also show you the surface of the body it will be on.

The [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display) will vary based on the type of vessel being launched and could contain resource, communications and crew information prior to launch. There may be several states of Prelaunch that show various aspects of the process to get a mission started - for example the vessel could add resources to show the on-loading of fuel, and add crew after they have boarded. If it doesn't yet have a launch date, then it will be listed here as TBD (To Be Determined), otherwise it will show the date the mission will launch/begin which you can hover your mouse cursor over to see a tooltip counting down to the start of the mission.

The [Content Area](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#content-area) will show a vessel blueprint if it is still under construction, and when the vessel is complete and assigned a launch location it will switch to a dynamic map that pinpoints and names the location. When hovering over the dynamic map you will see an icon in the upper-right corner that will take you straight to the [Surface Map](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#surface-map) for that body.

### Launch/Ascent

![](http://i.imgur.com/qf68Faa.png)
[View GIF](http://i.imgur.com/00AKvCO.gifv)

The Flight Tracker is capable of showing launch telemetry data and on-board video both in real-time when streaming data is available from the vessel or in archival playback mode for after the launch. We'll cover both modes separately after going over some general features.

**General Features**

The [Infobox](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#infobox) will appear different from all other states, with the description text slightly higher. This is because the video underneath is in a slightly different aspect ratio and the description text needs to align with its bottom. The description is also non-interactive and cannot be clicked to display more detail, it will simply update to show you the current vessel status during the launch.

The [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display) will be loaded with telemetry data in a fixed-format, so all vessels will be displaying the same type of data. The rate at which the data updates depends on the performance of the browser. The default rate is 30 FPS, but as telemetry is played if the Flight Tracker detects it is taking too long to update and falling behind, it will cut the FPS to try and catch back up. It will try a few times to get back to 30 FPS before finally settling on the best FPS for good performance. You can manually set the FPS by modifying the `fps` variable that is always automatically included in the URL. Note the page must be reloaded if this value is changed for it to take effect.

**Cookie Feature:** If you have cookies enabled your FPS will be saved from session to session, otherwise it will always load to the default 30 and try to find the best performance while the telemetry is running. If you have cookies and wish to override the setting from last time, just modify the `fps` value in the URL and press Enter to reload the page; the cookie will be set to that value.

The [Content Area](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#content-area) will show a dynamic map with a marker representing the position of the vessel and a ground plot while it is ascending. While telemetry is playing the map will not be controllable and will stay focused on the vessel while zoomed in as much as possible, changing its view as needed if the vessel moves past the boundaries of the current view. There is no marker popup, as all data is visible already in the Data Display.

**Real-Time Streaming**

Launch/Ascent states begin 2-5 minutes prior to the actual launch in order to give users time to load video data for playback. Video data will not always be available for a launch, nor will playback always cover the entire launch and ascent into orbit. Video, when available, will begin to load immediately after the page finishes loading - you may notice a slight delay in page load as the telemetry stream is set up. You will see the status of the video load in the upper-left corner of the [Infobox](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#infobox).

**Note for mobile users:** your mobile device will block auto-loading of the launch video to protect you from data charges, even when using Wi-Fi. You will need to manually start the video load by tapping on the load text in the upper-left corner of the Infobox. You will be told the size of the video file that will be downloaded and can cancel the video load if you wish to not proceed. When viewing the video on small mobile devices the video will play fullscreen and you will not be able to see any of the data telemetry. You will be given the option not to watch the video if you want to see the data telemetry, or you can press Done at any point to close the video (however you will not be able to open it again). You will also have to manually enable captions if you want to see the current state of the vessel.

If you complete buffering of the video prior to the launch a countdown timer will appear to show you how long until the live video feed begins. If you complete buffering of the video during the launch the video will automatically appear and begin playing once it has finished loading. There is a chance you can come late to a launch and not have the video load in time to see it, at which point you will be notified. You can always return to the launch state to watch the video after the launch.

If there is no video stream for the launch, the Infobox will contain static images showing the state of the vessel as it progresses up to orbit to let you know when stages detach, when it leaves the atmosphere, deploys instruments, etc. If viewing on a large enough screen you can also see these images even if video is present by choosing to hide the video via the link in the upper-left corner of the Infobox. You can hide/show the video as much as you want while the video is available.

The bottom of the [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display) allows you to monitor the status of the telemetry feed as it is running. Green text indicates that the data is updating in real-time while yellow means that the feed is falling behind and the Flight Tracker is cutting FPS (also displayed here) in an attempt to catch up. As mentioned earlier, it will eventually settle on a lower FPS that maintains real-time data updates if it cannot maintain 30 FPS.

You will not have any control over the dynamic map in the [Content Area](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#content-area), it will automatically keep the vessel in view as it ascends.

Once the vessel has attained orbit, the page will auto-update with new state data when it becomes available, which could be a few minutes later. Telemetry data will continue to stream up to that time.

**Archival Playback**

If you are visiting a Launch/Ascent state that occurred in the past you will be able to play through the telemetry and watch the video similarly to the live event except you can pause and seek through the playback as well using controls at the bottom of the [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display). By default, the seek intervals are set to 30 seconds, but you can modify this by changing the value in the `seek` variable automatically included in the URL then pressing Enter to reload the page. You cannot seek while telemetry is playing, only while it is paused. Due to limited space, the FPS status is reported in a tooltip when you hover your mouse cursor over the Play/Pause link.

The only other difference between archival and live playback is when the telemetry is paused you may control the dynamic map in the [Content Area](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#content-area). When you resume playback it will automatically re-focus view on the vessel if it is no longer visible. While playing telemetry, you will not be able to control the dynamic map.

### Orbital

Vessels in orbit will comprise the majority of Flight Tracker situations and thus have the largest variety of displays depending on the type of vessel, its current orbital state and the body it is in orbit around.

**Static Orbit Display**

![](http://i.imgur.com/DYf2Ipc.gif)

In the event the vessel is in orbit around a body that does not have an available surface map (not yet fully explored) or surface features (like gas giants/stars) you will still see a static rendering of its orbit from both a side-on (equatorial) and top-down (polar) perspective to let you see the shape if the orbit.

Once the page finishes calculating orbital data, it will display an info box atop the static orbits that will update every second with new details on the current position, speed and altitude of the vessel, in addition to when it will reach both its apoapsis and periapsis along its current orbit. If there is an upcoming maneuver node or SOI exit the timing details will be included and updated as well.

Some static orbit displays may not contain any real-time orbital data, but instead just show figures or infographics about the current orbital state of the vessel.

**Dynamic Orbit Display - Basic**

![](http://i.imgur.com/rJkPZrc.gif)

When a vessel is in orbit around a body that has a surface map available, then a dynamic map will be displayed after its orbital data has been calculated. By default the Flight Tracker will attempt to calculate data for 3 orbits, but if the orbital period or the combined time of 3 orbital periods of the vessel exceeds 100,000 seconds it will cut short at that point. You will get a notification stating the calculations were shortened to display the orbital data in a timely manner and be given the option to do a full render of 3 orbits.

Each orbit will be displayed in a different color, and you can hover your mouse cursor over the ground plots to see a popup containing information on the orbit number this line represents as well as the time and date the vessel will pass over this point. Clicking on the line will open a popup with specific location, speed and altitude details on that point similar to what is found when clicking on the vessel marker.

Ap/Pe markers show the point of apoapsis and periapsis along the vessel's current orbit. Clicking on the markers will tell you how long until the point is reached and the time and date for the apsis.

In addition to the [Surface Map](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#surface-map) icon in the upper-right corner of the dynamic map being visible when the mouse cursor is over the map, you will also see an icon to hide the dynamic map and show the static orbit images. Clicking on either static image will bring the dynamic map back.

When viewing past states that contain older orbital data, the dynamic map will not render nor will real-time data be displayed for vessels over surface-less bodies.

**Note:** all orbital data displayed via either the dynamic or static views is based on fixed data, not real-time telemetry, so it is calculated and shows the _current_ state the vessel _should_ be in. This is important to remember when considering signal delay for vessels distant from Kerbin. For example if you see a vessel in orbit around Jool reach a maneuver node, it may take a few minutes for @KSA_MissionCtrl to tweet confirmation as they are awaiting telemetry signals to arrive. This will be discussed further in the [Propulsive](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#propulsive) state details.

**Dynamic Orbit Display - Maneuver**

![](http://i.imgur.com/DcdBWpb.gif)

When the vessel has an upcoming maneuver, it is displayed on the map. You will receive a notification of being unable to see the maneuver node when you try to view it before it is visible because it would require greater than 3 orbits or 100,000 seconds to display it.

When visible, you can click on the maneuver node marker to get information, including the Δv parameters and total amount of Δv required along with the timing of the maneuver. Note that this timing indicates the start of the maneuver - read more on maneuver node timing and execution in the section covering [Propulsive](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#propulsive) state details.

Unless a rendezvous is being performed, the map will also render a single orbit of the vessel post-maneuver to give you a visual idea of how the orbit is being modified. The orbit will be rendered after the current orbit is displayed with the map, so it may take a few seconds to appear once the map is shown.

**Dynamic Orbit Display - SOI Exit**

Vessels on their way out of the current body's SOI will show the point at which they will exit via a marker on the map, with an orbital plot leading up to that point. You can click on the marker to see the exact date and time the transition will occur, as well as a countdown to that moment.

You can also tell a vessel is leaving the current SOI when you see its orbital period invalidated in the [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display). Vessels do not necessarily have to be on a hyperbolic orbit to leave the current SOI.

**Dynamic Orbit Display - Rendezvous**

![](http://i.imgur.com/Wi7DY29.gif)

If the vessel is approaching another vessel for docking or close-proximity operations the dynamic map can also be set by the current vessel state to show a single orbit of the vessel that is being approached. Generally this would happen on the same orbit the two vessels will be meeting so you can see them approaching. The marker for the other vessel can be identified via its popup when clicked on, and the secondary vessel's orbital plot can show specific details when clicked on just like the main vessel's.

If a maneuver node is present, this will suppress the rendering of the post-maneuver orbit as that orbit would closely match the vessel being rendezvoused with, which is already being shown.

When looking at this state after the event has passed, the dynamic map will not render to replay the event.

### Propulsive

![](http://i.imgur.com/o8zjZOU.gif)

When a vessel reaches a maneuver node it will enter a propulsive state to change the properties of its orbit through thrust from engines or RCS jets. The change in orbit will be shown via data telemetry, not calculated from a projected maneuver. For this reason the dynamic map, which shows calculated _actual_ craft position, will cease updating and await telemetry data. This will not be noticeable for signal delays of less than one second. Once the telemetry data arrives whatever thrust source the vessel is using will activate on the vessel image and the map will begin updating with that data to show how the maneuver is actually progressing, including a re-render of the orbit at least every second. You will also see the orbital details in the [Data Display](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#data-display) update as well, including tooltip data. Once the maneuver is completed the thrusters will turn off and entire page will be updated as the vessel transitions to a new state with updated orbital data to match what it had at the end of the maneuver.

For very long maneuvers (ion drives) it's possible to load into a vessel page while the maneuver is still being executed, in which it will behave just as described above.

You cannot replay a maneuver once it has passed by visiting the previous state.

### Landed

TODO