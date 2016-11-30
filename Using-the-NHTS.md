The NHTS user guide is available [here](http://nhts.ornl.gov/2009/pub/UsersGuideV2.pdf).
The Codebook is available [here](http://nhts.ornl.gov/2009/pub/Codebook.pdf).

# Linking Different Datasets
Here is the scheme for how the files relate to each other:
![](https://github.com/khof312/autonomous_vehicles/blob/master/figures/NHTS_schema.PNG)

Here are the IDs that correspond to different entities.

Variable| Contents| Notes
----|----|---
HOUSEID | Household ID number |
PERSONID | Person ID number|
VEHID | Vehicle ID number|
TDTRPNUM | Trip number |

From the NHTS user guide:

> Each unit (e.g., households, persons) in the survey has its unique identification number (ID). Specifically, each household is identified by a unique eight digit household ID (HOUSEID). Within each household, household members are identified by a two digit person number (PERSONID) and, similarly, household vehicles are identified by a two digit vehicle number (VEHID). Again, trips taken by an individual are numbered by a trip number (TDTRPNUM) for a travel day trip.

An example of how to link files:
![](https://github.com/khof312/autonomous_vehicles/blob/master/figures/Linking_files.PNG)

# Codes

Code | Value | Notes
----|----|----
Legitimate skip | -1
Refuse | -7
Don't know | -8
Not ascertained | -9


Other:

Data type | Notes |
----|----|----
Times | Military times 0000 to 2359
Yes/No | 1=yes, 2=no
