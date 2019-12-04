# Distance
The Distance class is used to represent distance in the program. Its base unit is meters, but can be converted to any distance type (i.e. inches, feet, etc.).

***
## Creating a Distance:

The Distance class can be created in two different ways, directly from a meter value (the base unit), or from any Distance Unit.

`Distance oneMeter = new Distance(1); // Create a distance from a meter value`

`Distance tenInches = new Distance(10, DistanceUnits.INCH); // Create a distance from a inch value`
***