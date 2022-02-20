# [Home](Home) / [Software Details and Adjustments](Software-Details-and-Adjustments) / Dependencies

Dependencies
------------

### External software

_TrackMatcher_ uses satellite data from the 
[AERIS/ICARE Data and Services Centre](http://www.icare.univ-lille1.fr/). Input data is provided in
HDF4 files. As Julia does not support HDF4 file reading, _MATLAB_ is used for this purpose.
The _MATLAB_ package interfaces with a _MATLAB_ installation on your system as described in the
section about the [CALIPSO data](CALIPSO-Data). Please follow the instructions of the _MATLAB_
package, if you have trouble linking _MATLAB_ with _Julia_.

### Other packages within the _TrackMatcher_ framework

Track interpolation is an important process in _TrackMatcher_ with a significant proportion of
source code. Therefore, track interpolation has been outsourced to a separate package 
[PCHIP.jl](https://github.com/LIM-AeroCloud/PCHIP.jl.git), which is a pure _Julia_ implementation of
the Piecewise Cubic Hermite Interpolating Polynomial.

### Other Julia packages

_TrackMatcher_ utilises the following Julia packages:

- CSV (v0.9.10)
- DataFrames (v1.2.2)
- DataStructures (v0.18.10)
- Distances (v0.10.5)
- IntervalArithmetic (v0.20.0)
- IntervalRootFinding (v0.5.10)
- MAT (v0.10.1)
- MATLAB (v0.8.2)
- PCHIP (v0.2.0)
- ProgressMeter (v1.7.1)
- TimeZones (v1.6.2)

Additionally, the following packages are imported from Julia Base:

- Dates
- Logging
- Statistics



###### Navigation
[🏠 Home](Home) | [⏫ Software Details and Adjustments](Software-Details-and-Adjustments) | [🔝 back to top](Dependencies)  
[⏪ Manual](Manual) | [◀ Source files](Source-Files) | [⏩ Acknowledgements](Acknowledgements)
