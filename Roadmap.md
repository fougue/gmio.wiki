# v0.4
* Renamings(improve API consistency) :  

          | Version  | Arch/compiler | Linkage  | Note
------------|----------|---------------|----------|-----------------------------
gmio        | v0.3.1   | x64/vs2013    | Static   | See build options below `(*)`
Assimp      | v3.1.1   | x64/?         | DLL      | Official "release" binaries from sourceforge
OpenCascade | v7.0.0   | x64/vs2013    | DLL      | Official "release" binaries
Lib3MF      | #a466df4 | x64/vs2013    | Static   | Rebuilt as a static library

       Current                           |  New
     ------------------------------------|-----------------------------------------
      `gmio_stl_infos_get()`             | `gmio_stl_infos_probe()`
      `gmio_stla_infos_get_streamsize()` | `gmio_stla_infos_probe_streamsize()`
      `gmio_stl_infos_get_options()`     | `gmio_stl_infos_probe_options()`

* Add "overload" function `gmio_stl_infos_probe_file()`

* Add AMF file format support(export only)

* Add OpenCascade `Poly_Triangulation` support for `gmio_stl`
