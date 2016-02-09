# Table of Contents

[What is the Flight Tracker?](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#what-is-the-flight-tracker)  
|--> Cookies  
[Body Overviews](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#body-overviews)  
[Surface Map](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#surface-map)  
|--> [Map Base Layers](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#map-base-layers)  
|--> [Map Overlays](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#map-overlays)  
||||--> [Flags](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#flags)  
||||--> [Points of Interest](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#points-of-interest)  
||||--> [Anomalies](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#anomalies)  
||||--> [Labels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#labels)  
||||--> [Orbiting Vessels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#orbiting-vessels)  
||||--> [Ground Vessels](https://github.com/Gaiiden/FlightTracker/wiki/Flight-Tracker-Documentation#ground-vessels)  
Vessel Details  
|--> General Features  
||||--> Infobox  
||||--> Data Display  
||||--> Content Area  
||||--> Event Calendar  
||||--> Menu & Filters  
||||--> Mission Stream  
|--> State-Specific Features  
||||--> Prelaunch  
||||--> Launch/Ascent  
||||--> Orbital  
||||--> Propulsive  
||||--> Landed  

# What is the Flight Tracker?

The Flight Tracker gives you the ability to visualize the planets, moons, vessels and more that exist in the Kerbal Space Agency universe. Instead of having to be told constantly what is happening, you can come here and see for yourself!

The Flight Tracker works similar to how Kerbal Space Program works. It takes [keplerian orbital elements](https://en.wikipedia.org/wiki/Orbital_elements#Keplerian_elements) for the vessel/planet at a given state and calculates the position, altitude and velocity of the spacecraft based on the current time. There are a number of other calculations performed based on the current time and vessel position, such as solar energy output and signal delay. There is no server-side KSP game running all the time, you're simply seeing various saved vessel states. This image will provide an example of how the Flight Tracker's calculations match up to what is happening at the same time in the game:

[![](http://i.imgur.com/fTgODPx.png)](http://i.imgur.com/fTgODPx)

In addition to letting you know where a vessel or planet is, the Flight Tracker also provides additional information to help keep track of missions and generally help you to stay on top of what's going on in the Kerbol System (and beyond?)

# Body Overviews

To get an idea of what the entire Kerbol system looks like, you can use the [body overview page](http://www.kerbalspace.agency/Tracker), which is also the default view of the Flight Tracker. From here, you can set out and explore all the planets and moons in the system by hovering your mouse cursor over the circles that represent them on the map. The circles will be various sizes depending on the scale of the map being shown. If you are able to move in for a closer look at a body, the mouse cursor will turn into a pointer hand. If there are any spacecraft visible in the current view, their circles and orbits will match the key visible on the map. You can also hover over their circles to get an overview of the vessel and click them to proceed to their vessel details.

![Kerbol System](http://i.imgur.com/D8i8vIs.png)  
**System-Wide Overview** - hover over circles to see details, click where the mouse cursor changes to a pointer to zoom in on the system/planet/moon

![Kerbin System](http://i.imgur.com/JcH52gK.png)  
**Planetary System Overview** - hover over circles to see details, click where the mouse cursor changes to a pointer to zoom in on the planet/moon

![Kerbin Overview](http://i.imgur.com/iV2NGrR.png)  
**Planetary Overview** - hover over circles to see details, click where the mouse cursor changes to a pointer to view the vessel details or surface map. Jump to other bodies in the system at the top

![Kerbin Surface Map](http://i.imgur.com/v9NaVRn.png)
**Surface Map** - more details in the next section

![Tooltips](http://i.imgur.com/EWfOifG.png)  
**Tooltips** - data on planetary bodies and orbiting vessels are displayed when you hover over their circles

Other than the surface map, these maps are not automatically generated, so they are not updated often. The Kerbol System overview is updated once per week, the Inner-Kerbol System overview is updated once per day and the Planetary Systems and Planetary Overviews are updated only when there is a major change/addition/removal to orbits that are displayed. A time stamp is visible on all maps to let you know when it was last updated.

You can also use the menu on the right to jump straight to a planet/moon/system overview if you are viewing another page that doesn't otherwise have a means of getting you there.

# Surface Map

The surface map is only available to planets & moons that have been explored by the KSA, mainly by SCANSat mapping satellites. Surface maps also do not exist for gas planets. You can access the surface map directly from a vessel details page if it is in orbit over the body, or you can access the surface map through the body overview. You can close the map with the X in the upper-right corner. You can jump to any specific point on the map on load by supplying lat/lng coordinates using the `loc` variable. For example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&loc=-0.1099,-74.6191` will center the map over KSC. By default it is loaded centered on the meridian and equator. Including the `map` option set to `true` will open the map upon page load. If this is not included, the `loc` command (and others below) will still happen, but you will just have to open the map yourself to see it.

## Map Base Layers

![Base Layers](http://i.imgur.com/zoIlB01.png)

Depending on what type of scans have been done of the planet, you will be allowed to select various base layers including Relief (terrain), Slope and Biome from the layers control in the upper-right corner of the map. All maps that are available to be viewed will have a Satellite layer as default. You can link to a specific layer by including the `base` option in the URL - for example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&base=biome` will load the map with the Biome layer selected (if it is available).

## Map Overlays

![Overlays](http://i.imgur.com/QchWINF.png)

Depending on the body, what has been explored and what is in orbit around it, you will have various options below the base layers, any or all of which can be active together to show more information on the map. You can load a map with any number of overlays already selected using the `layers` variable in the URL - for example `http://www.kerbalspace.agency/Tracker/body.asp?db=bodies&body=Kerbin&map=true&layers=probe,flags,POI` will show the map with the Flags, Points of Interest and a vessel layer already visible (when available to be rendered).

### Flags

![Flags Overlay](http://i.imgur.com/pVz0X5c.png)

Any flags that have been planted on the surface of the body will show up at their locations, and you can click on each of them to learn more about the flag and possibly jump to a mission report or image that provides additional context and information.

![KSC Flags](http://i.imgur.com/Rcni8Pq.png)

In the special case of Kerbin, a flag marker will appear at KSC's location. Clicking on it will display an aerial image of KSC showing any flags planted in the immediate vicinity of the space center. Hovering over the flags will bring up additional information and a link to a mission report or image that provides additional context and information.

### Points of Interest

![POI Overlay](http://i.imgur.com/Xa53hiu.png)

Locations on the surface that one might find interesting are marked with these pins. Clicking on them will reveal what makes this location worth mentioning.

### Anomalies

![Anomalies Overlay](http://i.imgur.com/zlsRgDG.png)

Strange signatures picked up by orbiting probes are marked with these pins. Clicking on them will reveal whatever additional information, if any, has been collected about this signature.

### Labels

![Labels Overlay](http://i.imgur.com/ct4UW5B.png)

The names of craters, rivers, lakes, cities, etc will be marked with labels. Hovering over the label marker will show the name of the feature, clicking on it will center and zoom the map all the way in on that location. Got a cool name for something? Send it and lat/lng coordinates to [dkerman@kerbalspace.agency](mailto:dkerman@kerbalspace.agency) for consideration.

### Orbiting Vessels

![Orbiting Vessels Overlay](http://i.imgur.com/FEsbC75.png)

There are 5 types of orbiting vessels that the surface map can show ground plots for: Ship, Probe, Debris, Station and Asteroid. Only the types of vessels in orbit over the body will be available to select for display. When the page initially loads, all vessel plots are computed asynchronously one after another. This allows the rest of the page and browser to function, but means it could take several seconds for all orbits to load. The layers control on the map will say "Loading Vessels..." if more vessel types are waiting to finish loading.

![Vessel Selection](http://i.imgur.com/Q3rJChH.png)

Once all vessels of a type are loaded, their ground plots can be displayed. Because this can make the map cluttered, you can either click on the vessel marker or a vessel ground plot and it will show the accompanying information box and highlight the entire orbit to make it easier to see among the rest. The information box will give you an overview of the vessel, its current position, altitude and speed, and a link to its vessel details.

If you leave the surface map open and a vessel runs to the end of its orbit, another orbit will be calculated without refreshing the entire page.

### Ground Vessels

[image]

There are 3 types of ground vessels that the surface map can show locations for: Rover, Base and Lander. Only the types of vessels landed on the surface of the body will be available to select for display. Each will be shown with a marker icon, clicking on them will bring up an information box that will give you an overview of the vessel and a link to its vessel details.