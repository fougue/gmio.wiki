gmio is a reusable C library whose purpose is to provide complete I/O
support for various CAD file formats (eg. STL)

gmio aims to be fast, portable (ISO-C90 conformance) and feature-rich.
Main highlights:

  * "Abstract" streams that does not tie the user to C stream (`FILE*`).
    gmio provides a general stream structure based on callbacks, so that
    any kind of device can be used (memory, file, socket, ...)
  * Operations can be easily aborted
  * Buffering of input/ouput for efficient device usage
  * Available under the CeCILL-B license, which is fully BSD compatible

Current version only supports STL file format (STereoLithography). Support of
STL is complete:

  * Binary(little/big endian) and ASCII formats
  * Header data and "attribute byte count" for binary format
  * Name of solid for ASCII format
  * Detection of the input data format

In addition, the STL module has the following advatanges:

  * The user keeps its own geometry data structures, no conversion needed.
    This reduces the effort so that the user just specifies callbacks for
    retrieval/creation of geometry data
  * No dynamic memory allocations
  * Extended support of OpenCascade's `StlMesh_Mesh`