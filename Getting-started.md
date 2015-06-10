# STL read/write using the high-level API

The "high-level" API is intended for the straightforward case: read/write a STL file with stdio.
The STL file path is given through the common `const char*` ie null-terminated C string.
Behind the scene the high-level API creates a `gmio_transfer_t` object fitted for the I/O operation to be executed.

## Read a STL file

Just give the STL filepath and an initialized `gmio_stl_mesh_creator_t` object to `gmio_stl_read_file()`.
The `gmio_stl_mesh_creator_t` object holds pointers to the callback functions invoked during the read operation.
These callbacks functions creates the final mesh object.

Here is a complete example:
~~~~~~~~~~~~~{.c}
#include <gmio_core/error.h>
#include <gmio_stl/stl_io.h>

/* User-defined structure, to be passed as a "cookie" to gmio_stl_mesh_creator */
typedef struct my_stl_mesh
{
    /* Mesh data here ... */
} my_stl_mesh_t;

/* Callback procedure invoked sequentially for each triangle in the STL mesh
 * Just do something with the "triangle" passed in, eg add to your own mesh
 * structure object */
static void my_stl_process_triangle(
        void* cookie, uint32_t triangle_id, const gmio_stl_triangle_t* triangle)
{
    my_stl_mesh_t* my_mesh = (my_stl_mesh_t*)cookie;
    /* ... */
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
        /* -- The cookie object, to be passed to callbacks of gmio_stl_mesh_creator */
        mesh_creator.cookie = &my_mesh;
        /* -- Function called sequentially for each triangle in the STL mesh */
        mesh_creator.add_triangle_func = &my_stl_process_triangle;
        /* Read !
         * Note: no progress report, so the 'task_iface' arg is NULL */
        error = gmio_stl_read_file(filepath, &mesh_creator, NULL);
        if (error != GMIO_ERROR_OK)
            fprintf(stderr, "gmio error: 0x%X\n", error);
    }
    return 0;
}
~~~~~~~~~~~~~

## Write a STL file

Just give the STL filepath and an initialized `gmio_stl_mesh_t` object to `gmio_stl_write_file()`.
The `gmio_stl_mesh_t` object defines the interface to access to the underlying user mesh.

Here is a complete example:
~~~~~~~~~~~~~{.c}
#include <gmio_core/error.h>
#include <gmio_stl/stl_io.h>

/* User-defined structure, to be passed as a "cookie" to gmio_stl_mesh */
typedef struct my_stl_mesh
{
    /* Mesh data here ... */
} my_stl_mesh_t;

/* Callback procedure invoked sequentially for each triangle in the STL mesh
 * Just transfer the triangle of index 'tri_id' into 'triangle' */
static void my_stl_get_triangle(
            const void* cookie, uint32_t tri_id, gmio_stl_triangle_t* triangle)
{
    const my_stl_mesh_t* my_mesh = (const my_stl_mesh_t*)cookie;
    *triangle = /* Example : my_mesh->triangles[tri_id] */;
}

int main(int argc, char** argv)
{
    if (argc > 1) {
        /* Path to the STL file */
        const char* filepath = argv[1];
        /* User-defined mesh object */
        my_stl_mesh_t my_mesh = { 0 };
        /* Interface object over 'my_mesh' */
        gmio_stl_mesh_t mesh = { 0 };
        /* Will hold the result of the write operation */
        int error = GMIO_ERROR_OK;

        /* Initialize the mesh interface object */
        /* -- The cookie object, to be passed to the callback of gmio_stl_mesh */
        mesh.cookie = &my_mesh;
        /* -- Count of triangles in the mesh */
        mesh.triangle_count = /* my_mesh.<triangle_count> */;
        /* -- Pointer on a function that retrieves a triangle from the mesh */
        mesh.get_triangle_func = &my_stl_get_triangle;
        /* Write !
         * Notes:
         *     - STL binary little-endian -> GMIO_STL_FORMAT_BINARY_LE
         *     - no progress report, so the 'task_iface' arg is NULL
         *     - no use of options(take defaults), so the 'options' arg is NULL */
        error = gmio_stl_write_file(
                    GMIO_STL_FORMAT_BINARY_LE, filepath, &mesh, NULL, NULL);
        if (error != GMIO_ERROR_OK)
            fprintf(stderr, "gmio error: 0x%X\n", error);
    }
    return 0;
}
~~~~~~~~~~~~~

# STL read/write using the low-level API

The low-level API gives full control of the I/O operation through a `gmio_transfer_t` object that aggregates a stream and a buffer.
The stream can operate on any I/O device, provided the developer sets the right callbacks. gmio comes with builtin support of stdio `FILE*` but is not limited too and virtually compatible with any library (eg. Qt streams in gmio_support).  
The buffer is used to obtain fast I/O operations : contents is read/written by chunks of size that fits in the buffer. The `gmio_buffer_t` object can be bound to any addressable memory(eg. stack or heap allocated) so it scales to any requirement.

~~~~~~~~~~~~~{.c}
#include <gmio_core/error.h>
#include <gmio_stl/stl_io.h>

int main(int argc, char** argv)
{
    if (argc > 1) {
        /* Path to the STL file */
        const char* filepath = argv[1];
        /* An stdio stream object */
        FILE* file = NULL;
        /* Stack-allocated memory to be used for I/O buffering */
        uint8_t buffmem[64 * 1024]; /* 64KB */
        /* Aggregates the stream and buffer for I/O */
        gmio_transfer_t transfer = { 0 };
        /* User-defined mesh object */
        my_stl_mesh_t my_mesh = { 0 };
        /* Interface object over 'my_mesh' */
        gmio_stl_mesh_t mesh = { 0 };
        /* Will hold the result of the write operation */
        int error = GMIO_ERROR_OK;

        /* Open the file */
        file = fopen(filepath, "rb");
        if (file == NULL) {
            perror(stderr, "fopen() error:");
            return -1;
        }
        /* Initialize the transfer object */
        transfer.stream = gmio_stream_stdio(file);
        transfer.buffer = gmio_buffer(&buffmem[0], sizeof(buffmem), NULL);
        /* Initialize the mesh interface object */
        mesh.cookie = &my_mesh;
        mesh.triangle_count = /* my_mesh.<triangle_count> */;
        mesh.get_triangle_func = &my_stl_get_triangle;

        /* Write !
         * Note: no use of options(take defaults), so the 'options' arg is NULL
         */
        error = gmio_stl_write(
                    GMIO_STL_FORMAT_BINARY_LE, &transfer, &mesh, NULL);
        fclose(file);
        if (error != GMIO_ERROR_OK) {
            fprintf(stderr, "gmio error: 0x%X\n", error);
            return error;
        }
    }
    return 0;
}
~~~~~~~~~~~~~