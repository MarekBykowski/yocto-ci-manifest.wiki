CDPK tests



Exec   name | Test name | Number of threads | Number of objects | Additional pages per object | Number of words in a page that utilized in test | Data   test algorithm | Data object location | Sync object location
-- | -- | -- | -- | -- | -- | -- | -- | --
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
