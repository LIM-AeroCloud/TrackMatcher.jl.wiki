# [Home](Home)


Software details
----------------

### Software availability and installation

_TrackMatcher_ is written in Julia and tested against the latest long-term support (LTS, currently version `1.0.5`) and the latest stable release (version `1.4.2` for _TrackMatcher_ version `0.2`). The software can be installed as unregistered Julia package with

```julia
julia> ]
pkg> add https://github.com/pb866/TrackMatcher.jl.git
pkg> instantiate
pkg> ← (backspace)
julia> import TrackMatcher
```

Julia needs to be linked to MATLAB, if MATLAB is not installed in the
standard directory for software on your OS. A description on how to do it can be
found in the next subsection.

_TrackMatcher_ is available on GitHub under the GNU general public license version 3.0:

> https://github.com/pb866/TrackMatcher.jl.git

_TrackMatcher_ is an open source project, where feature requests can be made and
issues reported using the GitHub issue tracking system. Pull requests with improvements
on the software are also welcome.


### Software dependencies

#### External software

The _TrackMatcher_ software uses _MATLAB_ as dependency (tested against version 2016 and
2019a) for the flight track interpolation with the PCHIP method and reading HDF4 files.
However, PCHIP is also available in Python's SciPy package and the software should be easily adjustable to use this open source software. Pull requests with any updates are welcome.

If MATLAB is not installed in the standard directory, you need to give the
[Julia MATLAB package](https://github.com/JuliaInterop/MATLAB.jl) the MATLAB main
folder of your installation. This is not the `bin` folder with the executable, but
usually the folder containing the `bin` folder named after a version number or year.

In order to use MATLAB with Julia, set the environment variable `MATLAB_HOME` to
the MATLAB main folder and include the folder path in your exported `PATH` variable.
You can simply add the following lines to your `.bashrc`, where you replace the
path with that of your installation:

```sh
export MATLAB_HOME=/opt/MATLAB/2019b
export PATH="$PATH:$MATLAB_HOME"
```

Further help can be directly found in the README of the
[MATLAB package](https://github.com/JuliaInterop/MATLAB.jl).


#### Julia packages

The following packages/package versions are used in _TrackMatcher_:
- CSV (v0.7.1)
- DataFrames (v0.21.4)
- Geodesy (v0.5.0)
- MATLAB (v0.7.3)
- ProgressMeter (v1.3.1)
- TimeZones (v1.2.0)


Additionally, the following packages are imported from Julia Base:
- Dates
- Statistics
- Logging


Data Formats
------------

_TrackMatcher_ uses satellite and flight-track data from various sources and calculates
intersections between satellite and flight tracks, which are returned as `Intersection`
data.


### Satellite data

_TrackMatcher_ uses CALIOP lidar measurements onboard the CALIPSO satellite as
provided by the [AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/).
The current version uses cloud layer and profile data (`CLay`/`CPro`) version 4.x.

`CLay` cloud layer data include:
- `time` (`DateTime` in UTC)
- `lat`/`lon` (`Vector{<:AbstractFloat}`)
- `layer` (vector of vectors with `NamedTuple`s with `top` and `base` heights 
  of each layer at each time step)
- `feature` (`Vector{Vector{Symbol}}` with atmospheric conditions for each layer and time step)
- `OD` (`Vector{Vector{<:AbstractFloat}}` with optical depth for each layer and time step)
- `IWP` (`Vector{Vector{<:Union{Missing,<:AbstractFloat}}}` with ice water paths 
  for each layer and time step)
- `Ttop` (`Vector{Vector{<:AbstractFloat}}` with layer top temperatures)
- `Htropo` (`Vector{<:AbstractFloat}` with tropopause heights)
- `night` (`BitVector` with flags for night-time measurements)
- `averaging` (`Vector{Vector{Int}}` with horizontal averaging in meters 
  for each layer and time step)

`CPro` cloud profile data include:
- `time` (`DateTime` in UTC)
- `lat`/`lon` (`Vector{<:AbstractFloat}`)
- `feature` (`Vector{Vector{<:Union{Missing,Symbol}}}` with atmospheric conditions 
  for each profile height and time step)
- `EC532` (`Vector{Vector{<:Union{Missing,<:AbstractFloat}}}` with extinction coefficient
  at 532 nm for each profile height and time step)


There are switches to save satellite data only in a certain height range 
(below 15,000 meters by default) or exclude flight data below an altitude threshold
(5,000 meters by default), which can be useful, for example, if investigations 
focus on contrail effects on cirrus clouds.

Further switches, e.g. for the occurrences of clouds, will be added along with more
fields to store satellite and/or flight data.


### Flight data

For flight track data, users can choose between three different database types:
- _VOLPE AEDT_ Fuel Consumption and Emissions Inventory
- _FlightAware_ archived data
- _FlightAware_ online data

Access to the first two datasets is restricted and data must be obtained commercially.
Therefore, a third option exists, where flight track data publicly available on
https://flightaware.com/ can be copied to text files and is subsequently processed
by the programme.

Despite different database formats, all flight data are stored in the same `FlightData`
format as described in [the FlightDB section](FlightDB).
Additional data is ignored and missing data is saved with `missing` values of data type `Missing`.

For more details about the differences in the raw data of the databases, see [here](Input=Data).



###### Navigation
[🏠 Home](Home) | [🔝 back to top](Overview)  
[⏩ Manual](Manual)
