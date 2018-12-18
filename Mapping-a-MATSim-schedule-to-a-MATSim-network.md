### Public Transit Mapper
To map a transit schedule to a MATSim network, a config file for all input parameters is necessary. A default config file can be created via
    
    org.matsim.pt2matsim.run.CreateDefaultPTMapperConfig
    
The whole schedule is mapped to the network. In cases where only subsets should be used (e.g. for a region), 
the schedule needs to be filtered beforehand.

The Public Transit Mapper is run via

    org.matsim.pt2matsim.run.PublicTransitMapper

with a config file as input argument.

[Overview of the mapping algorithm](https://github.com/matsim-org/pt2matsim/wiki/PTMapper-algorithm-and-config-parameters)

[Explanation of the config parameters](https://github.com/matsim-org/pt2matsim/wiki/PTMapper-algorithm-and-config-parameters#config-parameters-and-implementation)

### Coordinate Systems
If your mapped schedule/network has an unexpectedly high number of artificial links or the public transit network is not in the same area as the road network, make sure that the coordinate system you used is correct. You have to use a projected coordinate system in which one unit in X/Y coordinate is 1 meter. In addition, make sure the network and the unmapped schedule use the same coordinate system.

OSM and GTFS use WGS84 which is a geographic coordinate system with latitude and longitute and thus not suitable for mapping and all subsequent MATSim processes. It's best to look up the EPSG code of a coordinate system that covers your area of interest and use it as a parameter for the network and schedule conversion.

### Check Mapped Schedule Plausibility
While the TransitScheduleValidator is a good first indicator of the quality of a schedule, it does not check how plausible a transit route is. Possible implausibilities are for example if a route has loops, if sudden direction changes happen between links (u-turns) or if the travel times given by the schedule are cannot be met. If the travel time between two stops is higher than the scheduled time this points to either a too long (i.e. wrong) route or too low freespeed values on the network.

The package provides a plausibility check via 

    org.matsim.pt2matsim.run.CheckMappedSchedulePlausibility
    
that looks for implausible parts of a route and warns accordingly. It needs the input:
    
    [0] schedule file
    [1] network file
    [2] coordinate system (of both schedule and network)
    [3] output folder

The following files are created in the output folder:

- _allPlausibilityWarnings.csv_: shows all plausibility warnings in a csv file
- _stopfacilities.csv_: the number of child stop facilities for all stop facilities as csv
- _stopfacilities_histogram.png_: a histogram as png showing the number of child stop facilities
- _plausibilityWarnings.geojson_: Contains all warnings for groups of links
- _schedule_transitRoutes.geojson_: Transit routes of the schedule as lines
- _schedule_stopFacilities.geojson_: Stop Facilities as points
- _schedule_stopFacilities_refLinks.geojson_: The stop facilities' reference links as lines
- _network.geojson_: Network as geojson file containing nodes and links

Geojson files can be viewed in a GIS, a recommended open source application is [QGIS](https://www.qgis.org). It allows drag and drop loading and viewing of the plausibility results, network and schedule files.

#### Travel Time Warning
Warns if the travel time given by the schedule cannot be achieved by a transit route. This indicates that the network's freespeed values or link lengths are not suitable for the given transit route. A warning can also point to large detours due to one-way or missing links.

#### Artificial Link Warning
Warns if a link is an artificial link (i.e. created by the pt mapper). To prevent these warnings, edit the network before pt mapping in a way that every stop - that should not use artificial links - has a feasible link nearby.

#### Loop warning
Warns if a transit route's link sequence passes a node twice. This might be intended behaviour if a route really has loops. Otherwise it might indicate detours due to wrongly chosen link candidates.

#### Direction Change Warning
Warns if a link sequence has abrupt direction changes. This means by default >60° for bus and >30° for rail. Whether they point to real problems depends on network accuracy. Abrupt direction changes in itself do not impact a simulation.