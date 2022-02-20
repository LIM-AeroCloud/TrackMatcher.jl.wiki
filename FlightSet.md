# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing) / FlightSet

Load flight data
----------------

Flight data is loaded to the `FlightSet` struct by specifying the database type and
the corresponding directory, where the data files are stored. You can specify none,
one or several directories for every database type. If no directory is specified,
an empty array of `FlightData` will be saved in the respective field of `FlightSet`.

Data sources are specified by the keywords in keyword arguments of the constructor as given in the
list below. The directory, in which the data for the specified source is stored, is handed over as
string or in case of more than one directory for data of the same source as vector of strings.

- `volpe`: VOLPE AEDT emission and fuel consumption inventory
- `flightaware`: FlightAware archive
- `webdata`: FlightAware online data

`FlightSet` will search this directory
and all subdirectories recursively for data files (`csv` files or text files for the
online data) and load the data from these files. __Therefore, it is important that
all the files in the given directory are of the specified database type.__

```julia
  function FlightSet{T}(;
    volpe::Union{String,Vector{String}}=String[],
    flightaware::Union{String,Vector{String}}=String[],
    webdata::Union{String,Vector{String}}=String[],
    altmin::Real=5000,
    odelim::Union{Nothing,Char,String}=nothing,
    savedir::Union{String,Bool}="abs",
    remarks=nothing
  ) where T -> struct FlightSet{T}
```

`T` is of type `Float` to specify the floating point precision of all floats in FlightSet.
It can be ommited. By default, `T` is `Float32`.

Optionally, you can specify a minimum threshold `altmin`, which ignores all flight data
below the given altitude in meters.  
Delimiters of the database files are determined automatically, however, when tempering
with the online data, which is typically stored in tab-separated text files, it can
happen that some editors remove all trailing whitespace, thus deleting
empty columns in those files. As a consequence, tabs are not recognised as the column
separator and must be manually specified with the kwarg `odelim`. By default,
automatic recognition is used.

Furthermore, you can attach any comments or further data to the metadata of FlightDB
with the kwarg `remarks.`

In `FlightSet`, data is stored to the fields `volpe`, `flightaware`, and `webdata`
as Vectors of `FlightData`. Additional information is saved in the `metadata` as
indicated in the schematic below.

In each `FlightData` with information about the individual flights, relevant time-resolved
variables are stored in a `DataFrame` as field `data`. Relevant data regarding the
overall information of the flight are stored in the `metadata` of `FlightData`
together with additional information needed to derive intersections with the satellite
tracks.

![Overview of flight data structs](FIG/FlightSet.png)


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
if the remaining data folders hold a lot of subfolders and files as `FlightSet` will
search all those subfolders and files for possible data files.

Thus, you can load your data with one of the following commands:

```julia
data1 = FlightSet(volpe = ["Data/VOLPE1", "Data/VOLPE2"], flightaware = ["Data/FlightAware", "Data/FlightAware"])
data2 = FlightSet(volpe = ["Data/VOLPE1", "Data/VOLPE2"], flightaware = "Data/FlightAware/archive", webdata = "Data/FlightAware/online")
```

You can, of course, load only subsets and use keyword arguments to refine the
data loading and attach comments or additional data:

```julia
archive = FlightSet(flightaware = "Data/FlightAware/archive", webdata = "Data/FlightAware/online", odelim='\t', altmin=18_000, remarks="FlightAware data only")
```


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](FlightSet)  
[⏪ Overview](Overview) | [▶ CloudSet](CloudSet) | [⏩ Software Details](Software-Details-and-Adjustments)
