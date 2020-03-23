# Manual / Data Processing

Load flight data
----------------

Flight data is loaded to the `FlightDB` struct by specifying the database type and
the corresponding directory, where the data files are stored. You can specify none,
one or several directories for every database type. If no directory is specified,
an empty array of `FlightData` will be saved in the respective field of `FlightDB`.

Database types are specified as characters or numbers in `String` with the following
meaning:

- `1` or `i`: VOLPE inventory
- `2` or `a`: FlightAware archive
- `3` or `o`: FlightAware online data

For each database identifier in the `String`, a directory must be passed to `FlightDB`
as `String` in a `vararg` in the same order. `FlightDB` will search this directory
and all subdirectories recursively for data files (`csv` files or text files for the
online data) and load the data from these files. __Therefore, it is important that
all the files in the given directory are of the specified database type.__

```julia
FlightDB(DBtype::String, folder::Union{String, Vector{String}}...; altmin::Int=15_000, remarks=nothing, odelim::Union{Nothing,Char,String}=nothing) -> FlightDB struct
```

Vararg `folder` needs as many entries as there are characters
(numbers `1`, `2` or `3`; or letters `i`, `a` or `o`) in `DBtype`.

Optionally, you can specify a minimum threshold `altmin`, which ignores all flight data
below the given altitude in feet.  
Delimiters of the database files are determined automatically, however, when tempering
with the online data, which is typically stored in tab-separated text files, it can
happen that some editors remove all whitespace at the end of the line, thus deleting
empty columns in those files. As a consequence, tabs are not recognised as the column
separator and must be manually specified with the kwarg `odelim`. By default,
automatic recognition is used.

Furthermore, you can attach any comments or further data to the metadata of FlightDB
with the kwarg `remarks.`

In `FlightDB`, data is stored to the fields `inventory`, `archive`, and `onlineDAta`
as Vectors of `FlightData`. Additional information is saved in the `metadata` as
indicated in the [schematic](FIG/DB.jpg) of the last [section](Data-Processing).

In each `FlightData` with information of the individual flights, relevant time-resolved
variables are stored in a `DataFrame` as field `data`. Relevant data regarding the
overall information of the flight is stored in the `metadata` of `FlightData`
as shown in the [schematic](FIG/DB.jpg) [before](Data-Processing).


___EXAMPLE:___

Assume the following folder structure for all your database files:

- `VOLPE`
  - `year1`
  - `year2`
- `FlightAware`
  - `archive` with subfolders for `route1`, `route2` and `route3`
  - `onlineData1`
  - `onlineData2`

VOLPE data is stored in the `VOLPE` folder arranged by year. A `FlightAware` folder
exists with a subfolder `archive`, where data is stored in subfolders for every route,
while online data for 2 different routes is directly saved in the `FlightAware` folder.

As `FlightDB` searches recursively, you can give it the directory `VOLPE` to load
load all the data from `year1` and `year2`. For the archived FlightAware data, you
can give the folder path `FlightAware/archive`.  
As all data in all subfolders must be of the specified database type, you cannot
pass the `FlightAware` directory to `FlightDB` to load online data. Instead, you must
give each folder separately to ensure, the archived data is not misinterpreted as
online data: `FlightAware/onlineData1`, `FlightAware/onlineData2`.

Thus, you can load your data with one of the following commands:

```julia
data1 = FlightDB("iaoo", "VOLPE", "FlightAware/archive", "FlightAware/onlineData1", "FlightAware/onlineData2")
data1 = FlightDB("1233", "VOLPE", "FlightAware/archive", "FlightAware/onlineData1", "FlightAware/onlineData2")
```

In fact, you could also mix the number and character notations, although, for clarity,
it is advised to stick to one of the two nomenclatures. Also, the order of directories
must not be in the order of the fields in the `FlightDB` struct, it is only important
that the order of the directories is the same as the identifiers in the first `String`.

```julia
data1 = FlightDB("a1o3", "FlightAware/archive", "VOLPE", "FlightAware/onlineData2", "FlightAware/onlineData1")
```


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](Data-Processing)  
[⏪ Overview](Overview) | [▶ SatDB](SatDB) | [⏩ Software Adjustments](Software-Adjustments)
