# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing)

Load flight data
----------------

Flight data is loaded to the `FlightDB` struct by specifying the database type and
the corresponding directory, where the data files are stored. You can specify none,
one or several directories for every database type. If no directory is specified,
an empty array of `FlightData` will be saved in the respective field of `FlightDB`.

Database types are specified as characters or numbers in a `String` with the following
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
FlightDB(DBtype::String, folder::String...; altmin::Int=5000, remarks=nothing, odelim::Union{Nothing,Char,String}=nothing) -> struct FlightDB
```

Vararg `folder` needs as many entries as there are characters
(numbers `1`, `2` or `3`; or letters `i`, `a` or `o`) in `DBtype`.

Optionally, you can specify a minimum threshold `altmin`, which ignores all flight data
below the given altitude in feet.  
Delimiters of the database files are determined automatically, however, when tempering
with the online data, which is typically stored in tab-separated text files, it can
happen that some editors remove all trailing whitespace, thus deleting
empty columns in those files. As a consequence, tabs are not recognised as the column
separator and must be manually specified with the kwarg `odelim`. By default,
automatic recognition is used.

Furthermore, you can attach any comments or further data to the metadata of FlightDB
with the kwarg `remarks.`

In `FlightDB`, data is stored to the fields `inventory`, `archive`, and `onlineData`
as Vectors of `FlightData`. Additional information is saved in the `metadata` as
indicated in the schematic below.

In each `FlightData` with information about the individual flights, relevant time-resolved
variables are stored in a `DataFrame` as field `data`. Relevant data regarding the
overall information of the flight is stored in the `metadata` of `FlightData`
together with additional information needed to derive intersections with the satellite
tracks.

![Overview of flight data structs](FIG/FlightData.png)


Examples
--------

Assume the following folder structure for all your database files:

- `Data`
  - `VOLPE1`
  - `VOLPE2`
  - `FlightAware`
    - `archive`
    - `online`

VOLPE data is stored as `csv` files in 2 folders in the `Data` folder:
`Data/VOLPE1` and `Data/VOLPE2`. `FlightAware` data is split
into 2 subfolders for the `archive` and `online` data.

As `FlightDB` searches recursively for data files in all subfolders, it is enough
to specify the top folder of a directory, if no other data files with the same
file extension exist in that folder.  
As both the VOLPE and FlightAware archive use `csv` files, you need to specify the
full path for VOLPE data and hand over both directories `Data/VOLPE1` and
`Data/VOLPE2` separately. For the different FlightAware
archives, it is not necessary to list the subfolders as the archived data uses
`csv` files while the online data uses text files with the `.dat` or `.txt` extension.
Therefore, it is sufficient to use `Data/FlightAware` as directory for both
datasets. Nevertheless, 2 entries are needed as the number of directories must
match the characters in the string specifying the database types.  
However, for performance reasons it can be useful to specify the subfolders
if the remaining data folders hold a lot of subfolders and files as `FlightDB` will
search all those subfolders and files for possible data files.

Thus, you can load your data with one of the following commands, the first one
using the letter notation and minimum path requirements and the latter one using
number notation and optimal path specifications.

```julia
data1 = FlightDB("iiao", "Data/VOLPE1", "Data/VOLPE2", "Data/FlightAware", "Data/FlightAware")
data2 = FlightDB("1123", "Data/VOLPE1", "Data/VOLPE2", "Data/FlightAware/archive", "Data/FlightAware/online")
```

In fact, you could also mix the number and character notations, although, for clarity,
it is advised to stick to one of the two nomenclatures. Furthermore, the order of
directories must not be in the order of the fields in the `FlightDB` struct, it is
only important that the order of the directories is the same as the identifiers
in the first `String`.

```julia
data = FlightDB("o2i1", "Data/FlightAware/online", "Data/FlightAware/archive", "Data/VOLPE1", "Data/VOLPE2")
```

You can, of course, load only subsets and use keyword arguments to refine the
data loading and attach comments or additional data:

```julia
archive = FlightDB("ao", "Data/FlightAware/archive", "Data/FlightAware/online", odelim='\t', altmin=18_000, remarks="FlightAware data only")
```


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](FlightDB)  
[⏪ Overview](Overview) | [▶ SatData](SatData) | [⏩ Software Details](Software-Details-and-Adjustments)
