There are a number of basic types used across Avalanche Project classes. 
These types are declare in **mutils** unit. (The Pascal compiler should support "advanced records" aka records with methods in order to compile the unit)

## Vector types
* TVec2
* TVec3
* TVec4
* Arrays of Vectors
Vector types can be initialized using **Vec()** routines.

## Matix Types
* TMat2
* TMat3
* TMat4
* Arrays of Matrix 

## Utility functions
The functions are available for various types of data. The number of overloaded types is available
* **Equal(const v1, v2; AEPS = EPS )** - available for Vector and Matrix types - compares two data types and returns true, if they match close enough (the difference is below AEPS parameter). 
* **Swap(var v1, v2)** - available for Vector and Matrix types - swaps to variables the value of v1 is copied to v2 and v2 is copied to v1
* **StreamReadVecArr** - available for Vector types only - reads an array of vector from stream
* **StreamWriteVecArr** - available for Vector types only - writes an array of vector to stream

## Colors 
A color is typically passed as float-point 4-components parameter, thus **TVec4** class is used. The values are populated in the RGBA order.