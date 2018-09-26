Data typing is one of the things that keep hanging up smooth data manipulation from the binary out of the instrument to a polished CF file suitable for modeler use.  

### Python typecodes:

In python we have:
http://unidata.github.io/netcdf4-python/

From http://www.thegeekstuff.com/2013/08/python-array

>     ‘b’ -> Represents signed integer of size 1 byte
>     ‘B’ -> Represents unsigned integer of size 1 byte
>     ‘c’ -> Represents character of size 1 byte
>     ‘u’ -> Represents unicode character of size 2 bytes
>     ‘h’ -> Represents signed integer of size 2 bytes
>     ‘H’ -> Represents unsigned integer of size 2 bytes
>     ‘i’ -> Represents signed integer of size 2 bytes
>     ‘I’ -> Represents unsigned integer of size 2 bytes
>     ‘w’ -> Represents unicode character of size 4 bytes
>     ‘l’ -> Represents signed integer of size 4 bytes
>     ‘L’ -> Represents unsigned integer of size 4 bytes
>     ‘f’ -> Represents floating point of size 4 bytes
>     ‘d’ -> Represents floating point of size 8 bytes

More on netCDF and python

netCDF variables behave much like python multidimensional array objects supplied by the numpy module. However, unlike numpy arrays, netCDF4 variables can be appended to along one or more 'unlimited' dimensions. To create a netCDF variable, use the createVariable method of a Dataset or Group instance. The createVariable method has two mandatory arguments, the variable name (a Python string), and the variable datatype. The variable's dimensions are given by a tuple containing the dimension names (defined previously with createDimension). To create a scalar variable, simply leave out the dimensions keyword. The variable primitive datatypes correspond to the dtype attribute of a numpy array. You can specify the datatype as a numpy dtype object, or anything that can be converted to a numpy dtype object. Valid datatype specifiers include: 'f4' (32-bit floating point), 'f8' (64-bit floating point), 'i4' (32-bit signed integer), 'i2' (16-bit signed integer), 'i8' (64-bit signed integer), 'i1' (8-bit signed integer), 'u1' (8-bit unsigned integer), 'u2' (16-bit unsigned integer), 'u4' (32-bit unsigned integer), 'u8' (64-bit unsigned integer), or 'S1' (single-character string). The old Numeric single-character typecodes ('f','d','h', 's','b','B','c','i','l'), corresponding to ('f4','f8','i2','i2','i1','i1','S1','i4','i4'), will also work. The unsigned integer types and the 64-bit integer type can only be used if the file format is NETCDF4.

### netCDF data types
The netCDF data types are:
http://www.unidata.ucar.edu/software/netcdf/docs/data_type.html
The atomic external types supported by the netCDF interface are:

    NC_BYTE 8-bit signed integer API# 1
    NC_UBYTE 8-bit unsigned integer API# 7
    NC_CHAR 8-bit character byte API# 2
    NC_SHORT 16-bit signed integer API# 3
    NC_USHORT 16-bit unsigned integer * API# 8
    NC_INT (or NC_LONG) 32-bit signed integer API# 4
    NC_UINT 32-bit unsigned integer * API# 9
    NC_INT64 64-bit signed integer * API# 10
    NC_UINT64 64-bit unsigned integer * API# 11
    NC_FLOAT 32-bit floating point API# 5
    NC_DOUBLE 64-bit floating point API# 6
    NC_STRING variable length character string * API# 12

Remarks
    {* These types are available only for CDF5 (NC_CDF5) and netCDF-4 format (NC_NETCDF4) files. All the unsigned ints (except NC_CHAR), the 64-bit ints, and string type are for CDF5 or netCDF-4 files only.}

### netcdf, C and FORTRAN equivalents
The following table gives the correspondence between netCDF data types and C and FORTRAN data types:

garbled until I figure out markup on github for tables

> netCDF/  |        C           |                FORTRAN               |
> CDL Data |  Data      API     |         Data                  API    |
>  Type    |  Type    Mnemonic  |         Type                Mnemonic |Bits | API #
> ---------|--------------------|--------------------------------------|----
> byte     | char     NC_BYTE   | BYTE, LOGICAL*1 (INTEGER)   NCBYTE   |  8 | 1
> char     | char     NC_CHAR   | CHARACTER                   NCCHAR   |  8 |  2
> short    | short    NC_SHORT  | INTEGER*2 (INTEGER)         NCSHORT  | 16 |  3
> long     | nclong   NC_LONG   | INTEGER*4 (INTEGER)         NCLONG   | 32 | 4 
> float    | float    NC_FLOAT  | REAL*4 (REAL)               NCFLOAT  | 32 |  5
> double   | double   NC_DOUBLE | REAL*8 (DOUBLEPRECISION)    NCDOUBLE | 64 |  6

### MATLAB data type conversion functions
And data type definitions
> double	Convert to double precision
> single	Convert to single precision
> int8	Convert to 8-bit signed integer
> int16	Convert to 16-bit signed integer
> int32	Convert to 32-bit signed integer
> int64	Convert to 64-bit signed integer
> uint8	Convert to 8-bit unsigned integer
> uint16	Convert to 16-bit unsigned integer
> uint32	Convert to 32-bit unsigned integer
> uint64	Convert to 64-bit unsigned integer


