CDPK tests

| Test | Description | 
|-----------------|----------------|
| cpdkMalloc-test-api ||
| cpdkMalloc-test-api-fill ||
| cpdkMalloc-test-stress ||
| cpdk_HelloContinent ||
| cpdk_HelloGalaxy ||
| cpdk_HelloHemisphere ||
| cpdk_HelloMars ||
| cpdk_HelloMoon ||
| cpdk_HelloSaturn ||
| cpdk_HelloWorld ||
| cpdk_basic_test ||
| cpdk_create_basic ||
| skipList-container-test ||
| skipList-map-compare-test ||
| skipList-mt-test ||
| skipList-test ||




Exec   name | Test name | Number of threads | Number of objects | Additional pages per object | Number of words in a page that utilized in test | Data   test algorithm | Data object location | Sync object location
-- | -- | -- | -- | -- | -- | -- | -- | --
dataTestBaseIndependent | dataTestBaseIndependent64 | dataTestSimpleHashStatic | dataTestSimpleDynamic | dataTestSimpleHashIndependent
cpdk_HelloWorld | HelloWorld | Number of HW cores | 2 | 3 | 256 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloContinent | HelloContiment | 1 | 1 | 1 | 8 |   | v |   |   |   | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloHemisphere | HelloHemisphere | 1 | 2 | 0 | 4 | v |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMoon | HelloMoon | Number of HW cores | 2 | 3 | 16 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMars | HelloMars | Number of HW cores | 512 | 0 | 8 |   | v |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloSaturn | HelloSaturn | Number of HW cores | 1024 | 3 | 32 |   |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloGalaxy | HelloGalaxy | Number of HW cores | Tests to all CXL   memory | 3 | 32 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present

