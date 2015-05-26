# Epiphany chip programming commands

Disclaimer: Not all epiphany chip commands are listed within this wiki, just those that are being used as part of the project. It is therefore liable to updates. Please see the official Adapteva documentation to see all of the epiphany commands.

Official Adapteva documentation found [here](http://www.adapteva.com/docs/epiphany_sdk_ref.pdf)

## Epiphany library file:

`#include <e-hal.h> `

## Epiphany Object types

`e_platform_t`

The Epiphany platform information is stored internally in an e_platform_t type object. It 
contains the data on the various chips, external memory segments and geometry comprising the 
system.

`e_epiphany_t`

The core group data is saved in the provided e_epiphany_t type object.

If an object of type e_epiphany_t is given, then the row and col arguments specify the 
relative target eCore coordinates in the workgroup.

`e_mem_t`

The external memory buffer data is saved in the provided e_mem_t type object.

## Epiphany chip initialisation:

`int e_init(char *hdf); `

The Epiphany platform information is stored internally in an e_platform_t type object. It 
contains the data on the various chips, external memory segments and geometry comprising the 
system. Some of this data can be retrieved through this function.

`int e_get_platform_info(e_platform_t *platform);`

The Epiphany platform information is stored internally in an e_platform_t type object. It 
contains the data on the various chips, external memory segments and geometry comprising the 
system. Some of this data can be retrieved through this function.

## Reset cores:

`int e_reset_system();`

Use this function to perform a full hardware reset of the Epiphany platform, including the 
Epiphany chips and the FPGA glue logic. Special care must be taken when using this function in a multiprocessing environment not to disrupt working tasks, possibly launched by other applications.

`int e_reset_chip();`

What does this function do?

`int e_reset_group(e_epiphany_t *dev);`

Use this function to perform a soft reset of a workgroup.

Special care must be taken when using this function, as resetting the eCore while memory 
transactions that were generated with a core read instruction from the global memory space 
(either LDR instruction or an instruction fetch from outside of the core) are not concluded can 
bring the system to an undefined state.

## Shared memory allocation / freeing

`int e_alloc(e_mem_t *mbuf, off_t base, size_t size);`

This function defines a buffer in external memory. The buffer is defined in terms of the relative 
from the beginning of the external memory segment, defined in the e_init() call. The 
argument base defines the offset, starting at 0. The base and size gives the buffer’s size.
The external memory buffer data is saved in the provided e_mem_t type object mbuf.

Subsequent accesses to the buffer (e.g., for read and write of data) are done using a reference to 
the mbuf object.

`int e_free(e_mem_t *mbuf);`

The resources allocated by the _e_alloc()_ call are released here. Use this function before reallocating an external memory space to a new buffer.

## Opening / Closing cores:

`int e_open(e_epiphany_t *dev, unsigned row, unsigned col,unsigned rows, unsigned cols);`

This function defines an eCore workgroup. The workgroup is defined in terms of the coordintaes 
relative to the platform’s effective chip area. The arguments row and col define the place of the 
group’s origin eCore. The origin is set relative to the Epiphany platform’s origin, defined in the 
e_init() call. The arguments rows and cols give the group’s size, defining the work 
rectangle. A work group can be as amall as a single core or as large as the whole available 
effective chip area. The core group data is saved in the provided e_epiphany_t type object 
dev. Subsequent accesses to the core group (e.g., for read and write of data) are done using a 
reference to the dev object.

`int e_close(e_epiphany_t *dev);`

The function closes the eCore workgroup. The resources allocated by the e_open() call are 
released here. Use this function before re-allocating an eCore to a new workgroup

## Loading objects to run onto cores:

`int e_load(char *executable, e_epiphany_t *dev, unsigned row,unsigned col, e_bool_t start);`

This function loads an Epiphany program onto a workgroup core. The executable string 
specifies the path to the program’s image. The target core workgroup is specified by the dev
argument. The target core is specified by the row and col coordinates, relative to the 
workgroup.

Optionally, a loaded program can be started immediately after loading, according to the start
parameter. When the start parameter is e_true, the program is launched after load. If it is 
e_false, the program is not launched.

Program load should be performed only when the core is in an idle or halt state. A safe way to 
achieve this is to use the e_reset_system(), e_reset_group() or ee_reset_core() APIs before the load.

`int e_load_group(char *executable, e_epiphany_t *dev, unsigned row, unsigned col, unsigned rows, unsigned cols, e_bool_t start);`

This function loads an Epiphany program onto a subgroup of a workgroup. The executable
string specifies the path to the program’s image. The target workgroup is specified by the dev
argument. The target cores subgroup for loading the image is specified by the row and col
coordinates, relative to the workgroup origin. The rows and cols parameters specify the size of 
the subgroups. All cores in the subgroup are loaded with the same program image.

Optionally, the loaded programs can be started immediately after loading on all cores in the 
subgroup, according to the start parameter. When the start parameter is e_true, the 
programs are launched after load. If it is e_false, the programs are not launched.

Program load should be performed only when the core is in an idle or halt state. A safe way to 
achieve this is to use the e_reset_system(), e_reset_group() or ee_reset_core() APIs before the load.

## Reading data from shared buffer / Cores:

`void *e_read(void *remote, void *dst, unsigned row, unsigned col, const void *src, size_t bytes);`

Copy `bytes` bytes of data from a remote source `src` to a local destination `dst`. The remote 
source can be either a core on the caller core’s workgroup, or an External Memory buffer. The 
`remote` parameter must be either `e_group_config` or `e_emem_config`, specifying the nature of the source.

If the `remote` parameter is `e_group_config`, then the source core is specified by its 
(`row`, `col`) coordinates in the caller core’s workgroup. If the `src` address is a global address, 
then it is used unmodified.

If the remote parameter is `e_emem_config`, then the source address is given relative to the 
External Memory base address. In this case, the `row` and `col` parameters are ignored.

## Close connection to epiphany chip:

`int e_finalize();`

Use this function to finalize the connection with the Epiphany system. Some resources that were 
allocated in the e_init() call are released here.
