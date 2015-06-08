# STL read/write using the the high-level API

The "high-level" API is intended for the straightforward case: read/write a STL file with stdio.
The STL file path is given through the common `const char*` ie null-terminated C string.
Behind the scene the high-level API creates a `gmio_transfer_t` object fitted for the I/O operation to be executed.

## Read a STL file

Just give the STL filepath and an initialized `gmio_mesh_creator_t` object to `gmio_stl_read_file()`.
The `gmio_mesh_creator_t` object holds pointers to the callback functions invoked during the read operation.
These callbacks functions creates the final mesh object.

Here is a complete example:
~~~~~~~~~~~~~{.c}
#include <gmio_core/error.h>
#include <gmio_stl/stl_io.h>

/* This is a user-defined structure, to be passed as a "cookie" to
 * gmio_stl_mesh_creator */
typedef struct my_stl_mesh
{
    /* Mesh data here ... */
} my_stl_mesh_t;

/* Define callbacks here ... */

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
        /* -- The cookie object, to be passed to callbacks of gmio_mesh_creator */
        mesh_creator.cookie = &my_mesh;
        /* -- Functions called when a mesh(solid) is going to be read from
         * -- ascii or binary STL contents */
        mesh_creator.ascii_begin_solid_func = &my_stl_ascii_begin_solid;
        mesh_creator.binary_begin_solid_func = &my_stl_binary_begin_solid;
        /* -- Function called sequentially for each triangle in the STL mesh */
        mesh_creator.add_triangle_func = &my_stl_process_triangle;
        /* -- Function called at the end of the STL mesh read */
        mesh_creator.end_solid_func = &my_stl_end_solid;
        /* Read !
         * Note: no progress report here, so the task_iface arg is NULL */
        error = gmio_stl_read_file(filepath, &mesh_creator, NULL);
        if (error != GMIO_ERROR_OK)
            fprintf(stderr, "gmio error: 0x%X\n", error);
    }
    return 0;
}


/* Callback procedure invoked when a mesh(solid) is going to be read 
 * from ascii STL contents */
static void my_stl_ascii_begin_solid(
        void* cookie, size_t stream_size, const char* solid_name)
{
}

/* Callback procedure invoked when a mesh(solid) is going to be read 
 * from binary STL contents */
static void my_stl_binary_begin_solid(
            void* cookie, uint32_t tri_count, const gmio_stlb_header_t* header)
{
}

/* Callback procedure invoked sequentially for each triangle in the STL mesh
 * Just do something with the "triangle" passed in, eg add to your own mesh
 * structure object */
static void my_stl_process_triangle(
        void* cookie, uint32_t triangle_id, const gmio_stl_triangle_t* triangle)
{
    my_stl_mesh_t* my_mesh = (my_stl_mesh_t*)cookie;
}

/* Callback procedure invoked at the end of the STL mesh read */
void my_stl_end_solid(void* cookie)
{
}
~~~~~~~~~~~~~