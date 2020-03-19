Software details
================

Software availability and installation
--------------------------------------

_TrackMatcher_ is written Julia and tested against the latest long-term support (LTS, currently version `1.0.5`) and the latest stable release (version `1.4.0` for _TrackMatcher_ version `0.1.x`). The software can be installed as unregistered Julia package with

```julia
julia> ]
pkg> add https://github.com/pb866/TrackMatcher.jl.git
pkg> instantiate
pkg> ← (backspace)
julia> import TrackMatcher
```

_TrackMatcher_ is available on GitHub under the GNU general public license version 3.0:

> https://github.com/pb866/TrackMatcher.jl.git

_TrackMatcher_ is an open source project, where feature request can be made and
issues reported using the GitHub issue tracking system. Pull requests with improvements
on the software are also welcome.


Software dependencies
---------------------

### External software

The _TrackMatcher_ software uses _MATLAB_ as dependency (tested against version 2016 and
2019a) for the flight track interpolation with the PCHIP method and reading HDF4 files.
However, PCHIP is also available in Python's SciPy package and the software should be easily adjustable to use this open source software. Pull requests with any updates are welcome.

### Julia packages

The following packages/package versions are used in _TrackMatcher_:
- CSV (v0.5.25)
- DataFrames (v0.20.2)
- Geodesy (v0.5.0)
- MATLAB (v0.7.3)
- ProgressMeter (v1.2.0)
- TimeZones (v1.0.1)


Additionally, the following packages are imported from Julia Base:
- Dates
- Statistics
- Logging


Data Formats
============

_TrackMatcher_ uses satellite and flight-track data from various sources and calculates
intersections between satellite and flight tracks, which are returned as `Intersection`
data.


Satellite data
--------------

_TrackMatcher_ uses CALIOP lidar measurements onboard the CALIPSO satellite as
provided by the [AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/).
The current version uses cloud layer and profile data (`CLay`/`CPro`) version 4.x.

Currently, only latitude/longitude and time are stored in version `0.1`.
There are switches to exclude flight data below a certain altitude threshold (15,000 ft by default), which can be useful, for example, if investigations focuses on contrail effects on cirrus clouds, which do not occur below the default threshold.

Further switches, e.g. for the occurrences of clouds, will be added as well as more
fields to store satellite and/or flight data.


Flight data
-----------

For flight track data, users can choose between three different database types:
- _VOLPE AEDT_ Fuel Consumption and Emissions Inventory
- _FlightAware_ archived data
- _FlightAware_ online data

Access to the first two datasets is restricted and data must be obtained commercially.
Therefore, a third option exists, where flight track data publicly available on
https://flightaware.com/ can be copied to text files and is subsequently processed
by the programme.

Despite different database formats, all flight data are stored in the same `FlightData`
format as described in <span style="color:blue">sect. _FlightDB_</span>.
Additional data is ignored and missing data is saved with `missing` values of data type `Missing`.

For more details about the differences in the raw data of the databases, see <span style="color:blue">sect. _inventories_</span>.



###### Navigation
[⏪ Home](Home) | [🔝 back to top](Overview) | [⏩ Manual](Manual)
