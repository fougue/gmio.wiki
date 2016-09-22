# v0.4
* Renamings(improve API consistency) :  

       Current                           |  New
     ------------------------------------|-----------------------------------------
      `gmio_stl_infos_get()`             | `gmio_stl_infos_probe()`
      `gmio_stla_infos_get_streamsize()` | `gmio_stla_infos_probe_streamsize()`
      `gmio_stl_infos_get_options()`     | `gmio_stl_infos_probe_options()`

* Add "overload" function `gmio_stl_infos_probe_file()`

* Add AMF file format support(export only)

* Add OpenCascade `Poly_Triangulation` support for `gmio_stl`
