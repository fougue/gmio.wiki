# Using CMake

gmio build system is CMake (>= v2.8).
Tested compilers are GCC, MinGW and Visual C++. Although not tested Clang should be supported too.

The CMake configuration (through cmake-gui for example) has several options :
* `-DBUILD_SHARED_LIBS` (default: OFF)  
If ON then a DLL (gmio.dll on Windows) is generated at the end of build, otherwise this is a static library.
* `-DBUILD_STRICT_C90` (default: OFF)  
Forces compiler to C90 mode. This turns off all features that are incompatible with ISO C90 in gmio, such as POSIX and C99 (strtof(), Bool, ...) as well as intrinsics (eg builtin byteswap functions).  
Note that Visual C++ does not support strict C90 mode.
* `-DBUILD_WITH_LIBSTL` (default: ON)  
Enables the libstl module to be built in gmio. The libstl module provides I/O functions for the STL(STereoLithography) file format.

An example of cmake invokation to configure building of gmio with default values for main options :
~~~~~~~~~~~~~
    cmake /opt/lib/gmio
          -DCMAKE_BUILD_TYPE=Release
          -DCMAKE_INSTALL_PREFIX=/opt/build/gmio
~~~~~~~~~~~~~

If you chose "makefiles" CMake generator (as in the example above), once configured, then type:
~~~~~~~~~~~~~
    (n)make
    (n)make install
~~~~~~~~~~~~~

Although use of CMake is encouraged, it can be easily replaced by other build systems. Just take care to create a `config.h` header within the gmio_core folder (see `gmio_core/config.h.cmake` for the definitions to be set).

# Run unit tests

After having successfully built gmio, you should run unit tests to see if gmio works fine (especially if you plan to use it on specific configurations, compilers, OS, ...).  
To run unit tests, just type `(n)make check`  
This will produce text output for each test. If everything goes fine you should see the last lines :
~~~~~~~~~~~~~
    100% tests passed, 0 tests failed out of X
    Total Test time (real) =   ...
~~~~~~~~~~~~~

# Note on gmio_support
gmio_support is the bridge between gmio and other 3rd-party libraries (eg. OpenCascade, Qt, ...), allowing seamless integration. Nonetheless, to avoid the gmio library being dependent of some other binaries, compilation of gmio_support is left to the developer.
For example if Qt streams are needed then the target project must build somehow `gmio_support/stream_qt.cpp`  
All gmio_support source files are copied with install target (ie by doing `(n)make install`) to `PREFIX/src/gmio_support`

# Generate HTML reference manual
When using the "makefiles" CMake generator then the `doc` target is available, so just type:
~~~~~~~~~~~~~
    (n)make doc
~~~~~~~~~~~~~
and this will produce the HTML reference manual in $BUILD_DIR/doc/html.
Note that Doxygen is required for that step.