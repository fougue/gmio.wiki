# Read a STL file using high-level API

~~~~~~~~~~~~~{.c}
#include <gmio/error.h>
#include <gmio/stl_io.h>

static void stl_process_triangle(
        void* cookie, uint32_t triangle_id, const gmio_stl_triangle_t* triangle)
{
    my_igeom_t* my_igeom = (my_igeom_t*)(cookie);
    if (my_igeom != NULL)
        ++(my_igeom->facet_count);
}

int main(int argc, char** argv)
{
    gmio_stl_mesh_creator_t mesh_creator = { 0 };
    int error = GMIO_ERROR_OK;

    mesh_creator.cookie = &cookie;
    mesh_creator.add_triangle_func = &stl_process_triangle;
    error = gmio_stl_read_file(filepath, &mesh_creator, NULL);
    if (error != GMIO_ERROR_OK)
        fprintf(stderr, "GeomIO error: 0x%X\n", error);
    return 0;
}
~~~~~~~~~~~~~