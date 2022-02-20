# [Home](Home) / [Manual](Manual) / Type Tree

Type tree
---------

All data in _TrackMatcher_ is organised in a type tree.

![TrackMatcher type tree](FIG/TMtypetree.png)

In the above figure, abstract types to classify data structs are shown in dark blue and concrete
types that store the data are given in green. For some types of data a concrete type with further
subtypes is needed, e.g. for metadata. In these cases, an abstract type exists within the type tree
that has a concrete subtype tied to it with a slightly different name. A constructor of the abstract
type exists for the concrete type, so data types can be instantiated with the constructor of either
the abstract or concrete type. Hence, data can be stored in these types, but further children are
possible as well. Those types are give in light blue in the above figure with the name of the
abstract type at the top in white and the name of the concrete type at the bottom in grey.
All structs with an constructor to initiate a _TrackMatcher_ process such as loading input data or
caluclating intersections are circled in purple.

All Data is part of a `DataSet`. The modified `DataSet` constructor can be used to initiate a
complete _TrackMatcher_ run with import of input data and calculation of intersections.
The `DataSet` is divided into `MeasuredSet` and `ComputedSet`. `MeasuredSet` holds all input track
data and all observations. A constructor of `MeasuredSet` exist to load all input data at once and
store it in the `MeasuredData` struct.

Input data in _TrackMatcher_ is divided into _primary_ and _secondary_ data. _Primary_ data include
individual tracks (currently aircraft and cloud data) that are compared to a single continuous long
trajectory of the _secondary_ data (currently only satellite data).

Primary data consists of a `PrimarySet`, which can bei either a `FlightSet` or a `CloudSet`. Both
sets include `PrimaryMetadata`. In each `PrimarySet`, data from one or more sources are stored as
vectors of `PriamryTrack` data in separate fields for different data sources. A `PrimaryTrack`
consists of either `FlightTrack` or `CloudTrack` data with the respective `FlightMetadata` and
`CloudMetadata`.

Satellite data to compute intersections is stored as secondary data in a `SatSet` as part of the
`SecondarySet` together with the `SecondaryMetadata`. For performance reasons, sat data is split
into granules stored in `SatTrack` struct as part of `SecondaryTrack`.

Satellite observations near intersections are stored in `CPro` or `CLay` structs for satellite
profile and layer data, respectively. These data structs are part of the `ObservationSet`.

Computed intersections are stored as `XData` together with the `XMetadata` as part of `Intersection`
and the `ComputedSet`.

All _TrackMatcher_ structs are parametric types. With the struct parameter `{T}`, the floating point
precision is set. By default, single precision (`Float32`) is used unless otherwise defined in the parameter.



###### Navigation

[🏠 Home](Home) | [⏫ Manual](Manual) | [🔝 back to top](Type-Tree)  
[⏪ Overview](Overview) | [▶ VOLPE inventory](VOLPE-inventory) | [⏩ Software Details](Software-Details-and-Adjustments)
