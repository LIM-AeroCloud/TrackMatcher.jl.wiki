# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing)

Load satellite data
-------------------

For satellite data in `SatDB`, a convenience constructor exists similar to `FlightDB`.
In contrast to `FlightDB`, it is not necessary to specify the data type (`CLay`
or `CPro`). This will be derived from the file name. __Therefore, all cloud
layer data must include `CLay` in the file name and all cloud profile data must
include `CPro` in the file name.__ It is recommended to leave the folder structure
and file names of the [AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/)
to ensure the programme processes all data correctly. Any number of directory can
be passed to the constructor of `SatDB` as `String`.  
As for the flight database, any remarks can be attached to `metadata` of `SatDB`
with the keyword argument `remarks`.

Instantiate `SatDB` with:

```julia
SatDB(folders::String...; remarks=nothing) -> struct SatDB
```

Data will be loaded to the fields `CLay` and `CPro` depending on the data type
and the same kind of `metadata` will be attached to `SatDB` as for `FlightDB`.
Fields `CLay` and `CPro` consist of structs with the field `data` consisting of
a `DataFrame` with the time-resolved satellite data.  
A [schematic](FIG/DB.jpg) of the data structure can be found on the [data processing page](Data-Processing).


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](SatDB)  
[⏪ Overview](Overview) | [◀ FlightDB](FlightDB) | [▶ Intersection data](Intersection-Data) | [⏩ Software Details](Software-Details-and-Adjustments)
