# [Home](Home) / [Manual](Manual)

Introduction to Intersection Data
---------------------------------

Intersections between aircraft and satellite trajectories can be calculated from
the flight and satellite data in `FlightDB` and `SatDB`, respectively, and are
stored in a struct `Intersection`. A convenience constructor exists that calculates
the intersections from the given data and stores relevant data for later analysis
to the `Intersection` struct all in one step.

Flags exist to set parameters for the calculations, compromise between accuracy
of results and computation time, and decide on the scale of the saved data.


Calculation of Intersection data
--------------------------------

Intersections are calculated automatically from the `FlightDB` and `SatDB` data
by instantiating an `Intersection` struct with:

```julia
Intersection(flights::FlightDB, sat::SatDB, sattype::Symbol=:CLay; kwargs...) -> struct Intersection
```

For the calculation, all the flight data from the fields `inventory`, `archive`,
and `onlineData` are used. From the satellite data, only one of the `CLay` _or_ `CPro`
data is needed. By default `CLay` is used as the layer data is less complex. If
data is insufficient for the calculation of intersections, _TrackMatcher_ tries
to find `CPro` data instead. If you only stored `CPro` data or have a more comprehensive
`CPro` than `CLay` dataset, you can switch to `CPro` as default data for the calculation
by setting the optional third argument `sattype` to the `Symbol` `:CPro`.
This prevents _TrackMatcher_ from trying the calculations with `CLay` data first
and increases performance.

### Keyword arguments of Intersection

Calculations of the intersection data can be refined with the following kwargs:

- `maxtimediff::Int=30`
- `flightspan::Int=0`
- `satspan::Int=15`
- `stepwidth::Float64=0.01`
- `Xradius::Real=5000`
- `remarks=nothing`

The most important switch that influences the calculation of intersections in the
trajectories of aircrafts and satellites is the `maxtimediff` threshold. This tolerance
sets the maximum time difference in minutes that is allowed between the aircraft
passage and the satellite overpass at an intersection of trajectories.

If an intersection is found exact temporal and spatial coordinates are saved.
For a detailed analysis, the closest measured data point of the tracked `FlightData`
is saved as well. With the `flightspan` kwarg this can be expanded to ± additional
data points.  
For satellite measurements, a wider data range is already saved with the closest
CALIPSO measurement ± 15 data points (31 data points in total). The range can be
change with the `satspan` kwarg. When set to `0`, only the closest CALIPSO
measurement will be saved. Data will be saved as `SatDB` with the fields `CLay`
and `CPro` as available and the `metadata` from the original `SatDB`.

Performance can be influenced with the `stepwidth` parameter. Flight and satellite
tracks are interpolated with MATLAB's Piecewise Cubic Hermite Interpolating Polynomial
(`PCHIP`) method. _TrackMatcher_ uses equidistant data points from the interpolated
tracks and finds the four points with the minimal distance. In the final step, the
analytic solution of the intersection of the linear interpolations of the point pairs
of each trajectory is determined.  
The `stepwidth` parameter is used to set the distance between the interpolated data
points in each track. Units are in degrees at equator, thus, the default `stepwidth`
of `0.01°` corresponds to roughly 1.11 km. The `stepwidth` is also used to determine
whether a analytic solution of the four closest points was found. Only intersections
within the `stepwidth` distance are considered a solution.

The `Xradius` is obsolete in version `0.2` of _TrackMatcher_. Previously, it was
used to exclude duplicate matches of intersections. As MATLAB's PCHIP method needs
strictly monotonic x data, track data needs to be split in segments. If an intersection
is close to on of the segment bounds, it can happen that the intersection is found
on either side of the segment boundary within the allowed precision. Therefore,
only one entry with the minimum time difference is allowed within an `Xradius`
in kilometers.

As for the database structs, any data or comments can be attached to the `metadata`
of `Intersection` with the kwarg `remarks`.


Format of output data
---------------------

`Intersection` has 3 data fields `data`, `tracked`, and `accuracy`, and an additional
`metadata` field as depicted in the schematic below. The data fields consist of a
`DataFrame` with the contents explained in the following.

![Structure of Intersection data](FIG/Intersection.jpg)


### Intersection.data

Data holds the actual exact, i.e. calculated, temporal and spatial coordinates of
each intersection. Each intersection is given an `id`, identifying the database
type and id within that database a count for the occurrences of different intersections
within one flight. Times are saved as overpass time of the aircraft and the satellite
at the intersection as well as time difference between them. A `feature` column
exists listing the condition at flight level (`clear` sky or cloud/aerosol type).

The following columns exist in data in the given order:
- `id`
- `lat`
- `lon`
- `tdiff`
- `tflight`
- `tsat`
- `feature`


### Intersection.tracked

This field hold a `DataFrame` with the same number of rows as in `Intersection.data`.
The first column `id` is identical to `Intersection.data` to allow the connection
between the two DataFrames. Two more columns exist holding the original measured
`FlightData` and `SatDB` data with the data point closest to the intersection
and additional data points as specified by the `flightspan` and `satspan` parameters,
respectively.

The column names and order are:
- `id`
- `flight`
- `sat`


### Intersection.accuracy

Data related to the precision of the calculations is stored in a `DataFrame` in
`Intersection.accuracy`. Again, the number of rows and the first `id` column are
identical to link the data to the other fields. Furthermore, the following data
are stored:

- `id`
- `intersection`
- `flightcoord`
- `satcoord`
- `flighttime`
- `sattime`

The accuracy of the intersection calculation is stored in the `intersection` column.
The accuracy is derived by taking the x data from the analytical solution (latitude
for satellite data and latitude or longitude for flight data depending on main flight
direction, see [Software Details section](Software-Details-and-Adjustments)) and
using the PCHIP interpolator for the flight track and sat track data to calculate
the coordinate pairs for the intersection.
The accuracy is defined as the distance in meters between the intersection coordinates
calculated from the interpolated flight data and the intersection calculated from
the interpolated sat data. It is not a proper error calculation as errors in the
flight or sat data are not considered.

The `flightcoord` and `satcoord` columns give the distance in meters between the
calculated intersection and the closest tracked flight coordinate or CALIPSO measurements.
It is a measure for the reliability of intersection estimate. Over the open ocean,
flights are sometimes not tracked for several hundred kilometers yielding a large
uncertainty for intersections found in the middle of those untracked sections.

The `flighttime` and `sattime` columns are the temporal pendants to `flightcoord`
and `satcoord`. They define the minimum time difference between the calculated
time of the aircraft or satellite at the intersection and the closest measurements.



###### Navigation
[🏠 Home](Home) | [⏫ Manual](Manual) | [🔝 back to top](Intersection-Data)  
[⏪ Overview](Overview) | [◀ SatDB](SatDB) | [⏩ Software Details](Software-Details-and-Adjustments)
