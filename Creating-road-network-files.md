JEMSS requires the road network be provided in two csv files for the nodes and arcs.
For example, see the nodes.csv and arcs.csv files in [JEMSS/data/cities/auckland/models/1/travel/roads/roads.zip](https://github.com/uoa-ems-research/JEMSS.jl/blob/master/data/cities/auckland/models/1/travel/roads/roads.zip).

The road network data we have so far comes from [OpenStreetMap](https://www.openstreetmap.org).
To export OSM data, go to [OpenStreetMap export](https://www.openstreetmap.org/export), if the export is too large then other options are available there such as using the Overpass API.
The downloaded file will be a .osm file which requires processing to keep only the relevant roads and to calculate travel times along each arc and save to csv files.

A useful tool in removing non-road objects from the osm file is [Osmfilter](https://wiki.openstreetmap.org/wiki/Osmfilter).
The code below (for windows batch file) are to only keep the road objects (named "highways" in osm data).
```bat
set input="..\map.osm"
set output="map_highways.osm"
set options=--keep="highway="
osmfilter.exe %input% %options% -o=%output%
```


