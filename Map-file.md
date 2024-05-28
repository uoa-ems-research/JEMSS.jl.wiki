The map file specifies the bounding box for the city in WGS84 (latitude, longitude) coordinates.
All simulation objects (calls, stations, hospitals, roads) should lie within the bounding box.

The example table below is from the 
[Auckland map file](https://github.com/uoa-ems-research/JEMSS.jl/blob/master/data/cities/auckland/models/1/maps/map_1.csv).
`xMin` and `xMax` are the minimum and maximum longitude, `yMin` and `yMax` are the minimum and maximum latitude.
It is ok if the bounding box is a bit larger than needed, but too large and the algorithm used to find the nearest network node to a point becomes less efficient.
`xScale` (`yScale`) is approximately how far 1° longitude (latitude) is in kilometres, this is used when approximating distances between two points for an ambulance travelling off the road network.
Leave `yScale = 111.32 km/°` and set `xScale = 40075/360*cosd(average longitude) km/°`.

| map | | | | | |
| - | - | - | - | - | - |
| xMin | xMax | yMin | yMax | xScale | yScale |
| 174.24405 | 175.38357 | -37.34747 | -36.41008 | 88.99 | 111.32 |
