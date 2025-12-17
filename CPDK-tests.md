CDPK tests



Exec   name | Test name | Number of threads | Number of objects | Additional pages per object | Number of words in a page that utilized in test | Data   test algorithm | Data object location | Sync object location
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
cpdk_HelloWorld | HelloWorld | Number of HW cores | 2 | 3 | 256 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloContinent | HelloContiment | 1 | 1 | 1 | 8 |   | v |   |   |   | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloHemisphere | HelloHemisphere | 1 | 2 | 0 | 4 | v |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMoon | HelloMoon | Number of HW cores | 2 | 3 | 16 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMars | HelloMars | Number of HW cores | 512 | 0 | 8 |   | v |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloSaturn | HelloSaturn | Number of HW cores | 1024 | 3 | 32 |   |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloGalaxy | HelloGalaxy | Number of HW cores | Tests to all CXL   memory | 3 | 32 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present

Algorithm   Name | Description
-- | --
dataTestBaseIndependent | Tests 8,16,32 and 64 bit processor access   across other parameters.  Meant to   validate cache partial word operations operate correctly with respect to   memory.      Each thread operates on an independent object.  Reversible hash is utilized to tie unique   data pattern for each address to an address.
dataTestBaseIndependent64 | Meant to validate full cache line access with   respect to memory.  Each thread   operates on an independent object.    Reversible hash is utilized to tie unique data pattern for each address   to an address.
dataTestSimpleHashIndependent | Unique 64 bit data values across address,   iteration and thread.  Reversible hash   is utilized to tie unique data pattern for each address to an address.
dataTestSimpleHashStatic | Parallel static multi-thread algorithm that   divides thread activity between shared cache lines and page.  Reversible hash is utilized to tie unique   data pattern for each address to an      address.
dataTestSimpleDynamic | Parallel dynamic algorithm where each thread   takes a turn updating a shared data structures across cache lines and pages   utilzing store and fetch-and-swap instructions.      Fully validates cache and memory atomic activity.

Number   of objects | Each object has a base size in pages based on   the cache size and organization.    Number of Object Multiple specifies a multiple on the base size,        for example value of 3 indicates the object is 3 times the base value.  CPDK configures tests appropriately based   on the base times multiple.       Value of 0, automatically generates enough objects to test all of detected   CXL memory
-- | --
Additional   pages per object | Specifies additional pages   as part of the base size that is derived by the cache configuration. This   will increase cache thrashing in some cases.
Number of   words in a page that utilized in test | Specifies   the maximum number of 64 bit words accessed in each page.  Minimum value is 2 and maximum value is   512.      Smaller values are useful in focusing runtime on maximizing CXL   transactions across different pages at the slight expense of complete   coverage.
Data Objects   vs Sync Objects | All   tests operate on two types of objects, data objects and sync objects.  Sync objects coordinate the phases of   testing and between threads.       Data objects populate the actual memory under test.  Usually the number of data objects is much   larger than the number of sync objects.         The number of objects per thread is either specified by the test or   configured to create the appropriate number of objects and threads to test   all of memory.
