# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing)

Load satellite data
-------------------

`SatData` stores the essential information needed to derive intersections, i.e.
- `time` in `UTC` derived from the `UTC_Profile_Time`
- `lat` in degrees
- `lon` in degrees
- `fileindex` with a dictionary in the `metadata` pointing to the file with the
  corresponding granule
  
Any additional satellite information for cloud layer or profile data is saved in
structs `CLay` and `CPro`, respectively, within the `Intersection` structs (see
[next subsection](Intersection-Data)).

For `SatData`, a convenience constructor exists similar to `FlightDB`.
In contrast to `FlightDB`, it is not necessary to specify the data type (`CLay`
or `CPro`). This will be derived from the file name. __Therefore, all cloud
layer data must include `CLay` in the file name and all cloud profile data must
include `CPro` in the file name. If you want to store both detailed `CLay` _and_ 
`CPro` data, file names of the layer and profile data must be identical only with
the keywords `CLay` and `CPro` swapped.__ 

It is recommended to leave the folder structure and file names of the 
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/)
to ensure the programme processes all data correctly. Any number of directories can
be passed to the constructor of `SatData` as `String`. As for the flight database, 
any remarks can be attached to `metadata` of `SatData` with the keyword argument `remarks`.

Instantiate `SatData` with:

```julia
SatDB(folders::String...; type::Symbol=:undef, remarks=nothing) -> struct SatDB
```

Only one type of data (`CLay` or `CPro`) can be stored in `SatData`. The data type
is determined automatically based on the file names of the first 50 files (~2 days)
found in `folders` unless specifically given as `Symbol` `:CLay` or `:CPro` with
the keyword argument `type`.


The data structure of the satellite data is given below.

![Overview of satellite data structs](FIG/SatData.png)


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](SatData)  
[⏪ Overview](Overview) | [◀ FlightDB](FlightDB) | [▶ Intersection data](Intersection-Data) | [⏩ Software Details](Software-Details-and-Adjustments)
