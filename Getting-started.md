# Read a STL file using high-level API

~~~~~~~~~~~~~{.c}
#include <gmio/error.h>
#include <gmio/stl_io.h>

static void stl_process_triangle(
        void* cookie, uint32_t triangle_id, const gmio_stl_triangle_t* triangle)
{
    /*  This is a callback procedure, invoked sequentially for each triangle in
     *  the STL mesh
     *  "cookie" is the user-provided data attached to gmio_stl_mesh_creator
     *  Just do something with the "triangle" passed in, eg add to your own mesh
     *  structure object
     */
}

int main(int argc, char** argv)
{
    if (argc > 0) {
        const char* filepath = argv[1];
        gmio_stl_mesh_creator_t mesh_creator = { 0 };
        int error = GMIO_ERROR_OK;

        mesh_creator.add_triangle_func = &stl_process_triangle;
        error = gmio_stl_read_file(filepath, &mesh_creator, NULL);
        if (error != GMIO_ERROR_OK)
            fprintf(stderr, "GeomIO error: 0x%X\n", error);
    }
    return 0;
}
~~~~~~~~~~~~~