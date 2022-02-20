# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing) / SatSet

Load satellite data
-------------------

`SatSet` stores the essential information needed to derive intersections, i.e.
- `time` in `UTC` derived from the `UTC_Profile_Time`
- `lat` in degrees
- `lon` in degrees

For performance reasons, `SatSet` stores data for every granule separately in a `SatData` struct.
All graunules are combined in a `Vector{SatData}` and are stored in the field granules.
The `metadata` gives an overview of the valid time frame and the area covered in a granule and the
data file, where the observations were retrieved from.  
  
Any additional satellite observations that are only interesting in the vicinity of intersections are
stored in separate structs for cloud layer or profile data – `CLay` and `CPro`, respectively.
These structs are part of the `observations` field in the `Intersection` structs (see [next subsection](Intersection-Data)).

For `SatSet`, a convenience constructor exists similar to `FlightSet`.
In contrast to `FlightSet`, it is not necessary to specify the data type (`CLay`
or `CPro`). This will be derived from the file name. __Therefore, all cloud
layer data must include `CLay` in the file name and all cloud profile data must
include `CPro` in the file name. If you want to store both detailed `CLay` _and_ 
`CPro` data, file names of the layer and profile data must be identical only with
the keywords `CLay` and `CPro` swapped.__ 

It is recommended to leave the folder structure and file names of the 
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/)
to ensure the programme processes all data correctly. Any number of directories can
be passed to the constructor of `SatSet` as `String`. As for the flight database, 
any remarks can be attached to `metadata` of `SatSet` with the keyword argument `remarks`.
More the data type (layer or profile) can be forced with the keyword `type` and the way directories
are saved in the `metadata` are influenced by the keyword `savedir`.

Instantiate `SatSet` with:

```julia
function SatSet{T}(
  folders::String...;
  type::Symbol=:undef,
  savedir::Union{String,Bool}="abs",
  remarks=nothing
) where T -> struct SatDB
```

Only one type of data (`CLay` or `CPro`) can be stored in `SatSet`. The data type
is determined automatically based on the file names of the first 50 files (~2 days)
found in `folders` unless specifically given as `Symbol` `:CLay` or `:CPro` with
the keyword argument `type`.


The data structure of the satellite data is given below.

![Overview of satellite data structs](FIG/SatSet.png)


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](SatSet)  
[⏪ Overview](Overview) | [◀ CloudSet](CloudSet) | [▶ Intersection data](Intersection-Data) | [⏩ Software Details](Software-Details-and-Adjustments)
