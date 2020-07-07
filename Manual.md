# [Home](Home)


Data formats
------------

### Input data

The current version of _TrackMatcher_ is able to process input data from the
following flight database sources, which are described in detail in the following
subsections (follow the link):

- [VOLPE AEDT Fuel Consumption and Emissions Inventory](VOLPE-Inventory)
- [FlightAware Archive](FlightAware-Archive)
- [FlightAware Online Data](FlightAware-Online-Data)

Only the last dataset is available for free. Data sheets can be copied from the
[FlightAware website](https://flightaware.com/) and stored in tab-separated text
files (`.dat`/`.txt`). The other datasets are delivered as comma-separated `csv`
files.

CALIPSO satellite data from the CALIOP lidar is available for free from the
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/)
after registration and can be downloaded as `HDF4` files. The data format is
described in the [satellite data subsection](CALIPSO-Data).
_TrackMatcher_ considers cloud layer (`CLay`) and cloud profile (`CPro`) data,
respectively, but only uses one or the other subset to find
intersections between satellite and flight trajectories.


### Data processing

Regardless of the file format of the flight input data, each flight in a dataset
is stored as a `FlightData` struct described in detail in the
[flight data section](Flight-Data). Missing data are stored as `missing` of
type `Missing` while additional data are ignored.

`FlightData` of all flights in a dataset are combined in vector and are stored
in a `FlightDB` struct with a field for every database type. Additionally, both
`FlightData` and `FlightDB` store `metadata` in a separate field.

Satellite data processing is described in detail [here](Satellite-Data). 
Temporal and spatial information relevant for the calculation of trajectory intersections
are stored in a `SatData`, while additional CALIOP cloud layer and profile measurements
in the vicinity of intersections are saved in structs `CLay` and `CPro`, respectively,
which are part of the `tracked` field in the `Intersection` struct
(see [below](#calculation-of-intersections) and the 
[section about `Intersection` data](Intersection-Data)).


### Calculation of intersections

From the `FlightData` in `FlightDB` and the `SatData`, _TrackMatcher_ calculates 
the intersections between the satellite and flight trajectories. Various parameters 
exist, which allow a tolerance of a time delay between the satellite overpass and 
aircraft passage at the intersection, set thresholds for the considered data range 
or control the accuracy of the results as a compromise of the 
performance of the software. All parameters that control the calculations are 
described in the [section about `Intersection` data](Intersection-Data).  
This section also describes the output format of the `Intersection` data. Spatial
and temporal information about intersections within the given tolerance are
stored in a struct together with the original flight and satellite data in the
vicinity of the intersections and information about the accuracy of the
calculations.


Using the software and examples
-------------------------------

An example script of how to apply the _TrackMatcher_ Julia package can be found in
[this section](Using-the-Software). The section also details how to store the
obtained intersections or post-process the data.



###### Navigation
[🏠 Home](Home) | [▼ Input Data](Input-Data) | [🔝 back to top](Manual)  
[⏪ Overview](Overview) | [▶ VOLPE inventory](VOLPE-Inventory) | [⏩ Software Details](Software-Details-and-Adjustments)
