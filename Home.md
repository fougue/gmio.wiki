# How to build

gmio build system is CMake (>= v2.8).
Supported compilers are GCC, Clang and Visual C++.

The CMake configuration (through cmake-gui for example) has several options :
* `-DBUILD_SHARED_LIBS` (default: OFF)  
If ON then a DLL (gmio.dll) is generated at the end of build, otherwise this is a static library.
* `-DBUILD_STRICT_C90` (default: OFF)  
Forces compiler to C90 mode. This will disable all non-ANSI features in gmio, like POSIX and C99 (strtof(), Bool, ...) as well as intrinsics (eg builtin byteswap functions).  
Note that Visual C++ does not support strict C90 mode.
* `-DBUILD_WITH_LIBSTL` (default: ON)  
Enables the libstl module to be built in gmio. The libstl module provides I/O functions for the STL(STereoLithography) file format.

Although use of CMake is encouraged, other build systems can be easily used. Just take care to create a `config.h` header within the gmio_core folder (see `gmio_core/config.h.cmake` for the definitions to be set).

# Run unit tests

After having successfully built gmio, you should run unit tests to see if gmio works fine (especially if you plan to use it on specific configurations, compilers, OS, ...).  
To run unit tests, just type `(n)make check`  
This will produce text output for each test, if everything goes fine, then you should see some last lines like :
~~~~~~~~~~~~~{.sh}
    100% tests passed, 0 tests failed out of X
    Total Test time (real) =   ...
~~~~~~~~~~~~~
