# PNGFile
Class for handling the manipulation of image data in the PNG format, Data in the class is all decompressed and reconstructed (filtering).

* Constructors
> The constructors for this class are internal, to create an instance of this class see PNGFileFactory.

* ToArray( )
> Returns a PNGFile represented as a byte array, the array is only used for object comparisons. It is not in a PNG format.

* ToDatastream( )
> Returns a stream with data properly formatted for PNG.


# PNGFileFactory
Singleton Class for creating PNGFiles

* Save ( )
> Take an incoming PNGFile and write it to an outgoing stream in a PNG Format

* Load ( )
> Produce a PNGFile from and incoming datastream