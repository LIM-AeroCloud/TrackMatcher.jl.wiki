# [Home](Home) / [Manual](Manual) / [Data Processing](Data-Processing) / CloudSet

Load cloud-track data
---------------------

Cloud-track data are stored in a `CloudSet` with the fields `tracks` for the track data of the
individual tracks and a `metadata` field for additional information concerning all tracks.

`CloudSet` currently only stores the essential information needed to derive intersections, i.e.
- `time` in `UTC` derived from the `UTC_Profile_Time`
- `lat` in degrees
- `lon` in degrees

Currently, data processed by
[Seelig et al. (2021)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2021JD035577) are the
only source for cloud-track data. The are read from `mat` files using the modified constructor of
`CloudSet`. The only input needed are one or more directories given as strings in a `vararg`:

```julia
function CloudSet{T}(
  folders::String...;
  savedir::Union{String,Bool}="abs",
  structname::String="cloud",
  remarks=nothing
) where T
```

The current structure of cloud-track data is as given in the figure below.

![Overview of CloudSet structs](FIG/CloudSet.png)

Examples for loading cloud-track data are:

```julia
cloud = CloudSet("cloud")
clouds = CloudSet{Float64}("cloud/2015/", "cloud/2016", savedir="rel", 
  remarks="only years 2015 & 2016; floating point precision increased to double")
```


###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [▲ Data Processing](Data-Processing) | [🔝 back to top](CloudSet)  
[⏪ Overview](Overview) | [◀ FlightSet](FlightSet) | [▶ SatSet](SatSet) | [⏩ Software Details](Software-Details-and-Adjustments)
