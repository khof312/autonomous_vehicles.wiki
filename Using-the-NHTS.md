The NHTS user guide is available [here](http://nhts.ornl.gov/2009/pub/UsersGuideV2.pdf).
The Codebook is available [here](http://nhts.ornl.gov/2009/pub/Codebook.pdf).

Here is the scheme for how the files relate to each other:
![](https://github.com/khof312/autonomous_vehicles/blob/master/figures/NHTS_schema.PNG)

Variable| Contents| Notes
----|----|---
HOUSEID | Household ID number |
PERSONID | Person ID number|
VEHID | Vehicle ID number|
TDTRPNUM | Trip number |

From the NHTS user guide:

> Each unit (e.g., households, persons) in the survey has its unique identification number (ID). Specifically, each household is identified by a unique eight digit household ID (HOUSEID). Within each household, household members are identified by a two digit person number (PERSONID) and, similarly, household vehicles are identified by a two digit vehicle number (VEHID). Again, trips taken by an individual are numbered by a trip number (TDTRPNUM) for a travel day trip.

![](https://github.com/khof312/autonomous_vehicles/blob/master/figures/Linking_files.PNG)