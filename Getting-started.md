# Read a STL file using high-level API

~~~~~~~~~~~~~{.c}
#include <gmio_core/error.h>
#include <gmio_stl/stl_io.h>

/* This is a user-defined structure, to be passed as a "cookie" to
 * gmio_stl_mesh_creator */
typedef struct my_stl_mesh
{
    /* Mesh data here ... */
} my_stl_mesh_t;

/* Callback procedure invoked when a mesh(solid) is going to be read 
 * from ascii STL contents */
static void stl_ascii_begin_solid(
        void* cookie, size_t stream_size, const char* solid_name)
{
}

/* Callback procedure invoked when a mesh(solid) is going to be read 
 * from binary STL contents */
static void stl_binary_begin_solid(
            void* cookie, uint32_t tri_count, const gmio_stlb_header_t* header)
{
}

/* Callback procedure invoked sequentially for each triangle in the STL mesh
 * Just do something with the "triangle" passed in, eg add to your own mesh
 * structure object */
static void stl_process_triangle(
        void* cookie, uint32_t triangle_id, const gmio_stl_triangle_t* triangle)
{
    my_stl_mesh_t* my_mesh = (my_stl_mesh_t*)cookie;
}

int main(int argc, char** argv)
{
    if (argc > 1) {
        /* Path to the STL file */
        const char* filepath = argv[1];
        /* User-defined mesh object, to be constructed */
        my_stl_mesh_t my_mesh = { 0 };
        /* Object holding the callbacks invoked during read operation */
        gmio_stl_mesh_creator_t mesh_creator = { 0 };
        /* Will hold the result of the read operation */
        int error = GMIO_ERROR_OK;

        /* Initialize the callback object */
        mesh_creator.cookie = &my_mesh;
        mesh_creator.ascii_begin_solid_func = &stl_ascii_begin_solid;
        mesh_creator.binary_begin_solid_func = &stl_binary_begin_solid;
        mesh_creator.add_triangle_func = &stl_process_triangle;
        /* Read ! */
        error = gmio_stl_read_file(filepath, &mesh_creator, NULL);
        if (error != GMIO_ERROR_OK)
            fprintf(stderr, "GeomIO error: 0x%X\n", error);
    }
    return 0;
}
~~~~~~~~~~~~~