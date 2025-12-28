I have amended the `Yocto-Ci` tests so that along running the tests it collects the tracker statistics.

How it runs:

<img width="1300" height="600" alt="image" src="https://github.com/user-attachments/assets/6f5a3d35-ea05-4194-abb1-3f1169cd1570" />

## CPDK tests transaction aware

**TODO:** Check what version I'm running. I created `2023_1215` directory on the `b2b` container but I probably run `2024.3_1` version...? 

### Copy ssh public key from Guest to Host so that Guest can pull the trackers

```
# Put your <user> below
cat ~/.ssh/id_ed25519.pub | ssh >user>@10.0.2.2 \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### CPDK tests to run
```
cd /home/root/cxl-validation-suite && ./cpdkMalloc-test-api
cd /home/root/cxl-validation-suite && ./cpdkMalloc-test-api-fill
cd /home/root/cxl-validation-suite && ./cpdkMalloc-test-stress
cd /home/root/cxl-validation-suite && ./cpdk_HelloContinent
cd /home/root/cxl-validation-suite && ./cpdk_HelloGalaxy
cd /home/root/cxl-validation-suite && ./cpdk_HelloHemisphere
cd /home/root/cxl-validation-suite && ./cpdk_HelloMars
cd /home/root/cxl-validation-suite && ./cpdk_HelloMoon
cd /home/root/cxl-validation-suite && ./cpdk_HelloSaturn
cd /home/root/cxl-validation-suite && ./cpdk_HelloWorld
cd /home/root/cxl-validation-suite && ./cpdk_basic_test
cd /home/root/cxl-validation-suite && ./cpdk_create_basic
cd /home/root/cxl-validation-suite && ./skipList-container-test
cd /home/root/cxl-validation-suite && ./skipList-map-compare-test
cd /home/root/cxl-validation-suite && ./skipList-mt-test
cd /home/root/cxl-validation-suite && ./skipList-test
```

Looks like just five of them are of interest to us:
- **cpdk_HelloWorld**
- **cpdk_HelloContinent**
- **cpdk_HelloHemisphere**
- **cpdk_HelloMoon**
- **cpdk_HelloMars**
- **cpdk_HelloSaturn**
- **cpdk_HelloGalaxy**


[Summary description of the tests](files/Summary_For_Tests.xlsx)  
[Tests Overview](files/CPDKUserOverviewRev1.1.pdf)

### What to look for to count the transactions?

* for `CXL.MEM` grep for `>>>` and filter by `M2S_REQ` in the tracker 
```
cxl_tl_rc.txt
```
* for `CXL.IO for RC`, count `Consumed by local D0_F0:` events from `tracker_tl_rc.txt`
```
tracker_tl_rc.txt
```
* for `CXL.IO for EP`, Count `==>` events from `tracker_tl_ep0.txt`
```
tracker_tl_ep0.txt
```

⚠️ Until you populate the `cxl mem region` `cxl_tl_rc.txt` won't get produced.

```
cxl create-region -d decoder0.0
{                                                                               
  "region":"region0",                                                           
  "resource":6710886400,                                                        
  "size":536870912,                                                             
  "type":"pmem",                                                                
  "interleave_ways":1,                                                          
  "interleave_granularity":256,                                                 
  "decode_state":"commit",                                                      
  "mappings":[                                                                  
    {                                                                           
      "position":0,                                                             
      "memdev":"mem0",                                                          
      "decoder":"decoder2.0"                                                    
    }                                                                           
  ]                                                                             
}                                                                               
cxl region: cmd_create_region: created 1 region    
```

Population of the region is now the first phase in the test, that is before a tests run a region gets populated, after the run it get torn down.

All the trackers I have produced so far are these:
```
mbykowsx@b2b:~/test1$ ll -rt
total 332036
-rw-rw-r-- 1 mbykowsx mbykowsx    102400 Dec 14 18:44 tracker_cfg_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx    622592 Dec 14 18:44 tracker_cfg_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx         0 Dec 14 18:44 cxl_tl_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx     24576 Dec 14 18:48 cxl_dll_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx     24576 Dec 14 18:48 cxl_dll_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   4227072 Dec 15 16:50 tracker_dll_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   1372160 Dec 15 16:50 cxl_arb_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   1388544 Dec 15 16:50 cxl_arb_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   6717440 Dec 15 16:50 tracker_tl_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx 146653184 Dec 15 16:50 tracker_phy_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx 151752704 Dec 15 16:50 tracker_phy_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   4100096 Dec 15 16:50 tracker_dll_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx   7049216 Dec 15 16:50 tracker_tl_rc.txt
```

### Run all the CPDK tests

```
17:07:38.745 INFO: Ran 16 tests in 668.231s
17:07:38.745 INFO: FAILED
17:07:38.745 INFO:  (failures=3)
17:07:38.748 INFO: RESULTS:
17:07:38.748 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloContinent: PASSED (40.98s)
17:07:38.748 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloContinent: -> CXL.IO_for_RC=(delta: 2, total: 1755), CXL.IO_for_EP=(delta: 77, total: 7349)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere: PASSED (39.55s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere: -> CXL.IO_for_RC=(delta: 0, total: 1757), CXL.IO_for_EP=(delta: 81, total: 7508)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMoon: PASSED (42.92s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMoon: -> CXL.IO_for_RC=(delta: 1, total: 1759), CXL.IO_for_EP=(delta: 81, total: 7667)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloWorld: PASSED (45.97s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloWorld: -> CXL.IO_for_RC=(delta: 1, total: 1761), CXL.IO_for_EP=(delta: 77, total: 7822)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_basic_test: PASSED (34.62s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_basic_test: -> CXL.IO_for_RC=(delta: 0, total: 1761), CXL.IO_for_EP=(delta: 0, total: 7822)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api: PASSED (44.33s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api: -> CXL.IO_for_RC=(delta: 1, total: 1762), CXL.IO_for_EP=(delta: 82, total: 7904)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api_fill: PASSED (46.03s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api_fill: -> CXL.IO_for_RC=(delta: 2, total: 1764), CXL.IO_for_EP=(delta: 77, total: 7981)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_stress: PASSED (52.51s)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_stress: -> CXL.IO_for_RC=(delta: 2, total: 1766), CXL.IO_for_EP=(delta: 77, total: 8058)
17:07:38.749 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_create_basic: PASSED (44.89s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_create_basic: -> CXL.IO_for_RC=(delta: 2, total: 1768), CXL.IO_for_EP=(delta: 82, total: 8140)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_container_test: PASSED (30.87s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_container_test: -> CXL.IO_for_RC=(delta: 0, total: 1768), CXL.IO_for_EP=(delta: 0, total: 8140)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_map_compare_test: PASSED (42.89s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_map_compare_test: -> CXL.IO_for_RC=(delta: 0, total: 1768), CXL.IO_for_EP=(delta: 0, total: 8140)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_mt_test: PASSED (35.66s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_mt_test: -> CXL.IO_for_RC=(delta: 0, total: 1768), CXL.IO_for_EP=(delta: 0, total: 8140)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_test: PASSED (34.86s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_skipList_test: -> CXL.IO_for_RC=(delta: 0, total: 1768), CXL.IO_for_EP=(delta: 0, total: 8140)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy: FAILED (42.51s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy: -> CXL.IO_for_RC=(delta: 2, total: 1757), CXL.IO_for_EP=(delta: 78, total: 7427)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMars: FAILED (43.11s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMars: -> CXL.IO_for_RC=(delta: 1, total: 1758), CXL.IO_for_EP=(delta: 78, total: 7586)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloSaturn: FAILED (46.54s)
17:07:38.750 INFO: RESULTS - transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloSaturn: -> CXL.IO_for_RC=(delta: 1, total: 1760), CXL.IO_for_EP=(delta: 78, total: 7745)
17:07:38.760 INFO: SUMMARY:
17:07:38.760 INFO: runtime () - Ran 16 tests in 668.232s
17:07:38.760 INFO: runtime - FAIL - Required tests failed (successes=13, skipped=0, failures=3, errors=0)
```

### Run CPDK hello* tests

```
14:10:21.871 INFO: ----------------------------------------------------------------------
14:10:21.871 INFO: Ran 7 tests in 417.085s
14:10:21.871 INFO: FAILED
14:10:21.872 INFO:  (failures=3)
14:10:21.873 INFO: RESULTS:
14:10:21.873 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent: PASSED (59.44s)
14:10:21.873 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent: -> CXL.IO_for_RC=(delta: 1, total: 1819), CXL.IO_for_EP=(delta: 76, total: 12167)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere: PASSED (55.59s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere: -> CXL.IO_for_RC=(delta: 1, total: 1821), CXL.IO_for_EP=(delta: 77, total: 12325)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon: PASSED (61.50s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon: -> CXL.IO_for_RC=(delta: 1, total: 1823), CXL.IO_for_EP=(delta: 77, total: 12483)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld: PASSED (62.61s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld: -> CXL.IO_for_RC=(delta: 1, total: 1825), CXL.IO_for_EP=(delta: 77, total: 12641)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy: FAILED (59.77s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy: -> CXL.IO_for_RC=(delta: 1, total: 1820), CXL.IO_for_EP=(delta: 81, total: 12248)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars: FAILED (58.05s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars: -> CXL.IO_for_RC=(delta: 1, total: 1822), CXL.IO_for_EP=(delta: 81, total: 12406)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn: FAILED (60.12s)
14:10:21.874 INFO: RESULTS - transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn: -> CXL.IO_for_RC=(delta: 1, total: 1824), CXL.IO_for_EP=(delta: 81, total: 12564)
14:10:21.877 INFO: SUMMARY:
14:10:21.877 INFO: runtime () - Ran 7 tests in 417.087s
14:10:21.877 INFO: runtime - FAIL - Required tests failed (successes=4, skipped=0, failures=3, errors=0)
```

### Expedite the results in json format

cat `data/runtime-results/testresults.json`
```
{                                                                               
    "runtime_core-image-cxl-sdk_cxlx86-64_20251218191927": {                    
        "configuration": {                                                      
            "BBLAYERS": "/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python",
            "DATETIME": null,                                                   
            "DISTRO": "poky",                                                   
            "IMAGE_BASENAME": "core-image-cxl-sdk",                             
            "MACHINE": "cxlx86-64",                                             
            "TEST_TYPE": "runtime"                                              
        },                                                                      
        "result": {                                                             
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloContinent": {
                "duration": 61.18966341018677,                                  
                "status": "PASSED",                                             
                "trackers": {                                                   
                    "CXL.IO_for_EP": {                                          
                        "available": true,                                      
                        "delta": 76,                                            
                        "total": 12009                                          
                    },                                                          
                    "CXL.IO_for_RC": {                                          
                        "available": true,                                      
                        "delta": 1,                                             
                        "total": 1817                                           
                    }                                                           
                }                                                               
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloWorld": {
                "duration": 60.57825541496277,                                  
                "status": "PASSED",                                             
                "trackers": {                                                   
                    "CXL.IO_for_EP": {                                          
                        "available": true,                                      
                        "delta": 82,                                            
                        "total": 12091                                          
                    },                                                          
                    "CXL.IO_for_RC": {                                          
                        "available": true,                                      
                        "delta": 1,                                             
                        "total": 1818                                           
                    }                                                           
                }                                                               
            }                                                                   
        }                                                                       
    }                                                                           
}           
```

### Test Runs retrived JSON file       

#### Test Run: `runtime_core-image-cxl-sdk_cxlx86-64_20251222140324`            
                                                                                
##### Configuration                                                             
                                                                                
| Key | Value |                                                                 
|-----|-------|                                                                 
| BBLAYERS | `/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python` |
| DATETIME | n/a |                                                              
| DISTRO | poky |                                                               
| IMAGE_BASENAME | core-image-cxl-sdk |                                         
| MACHINE | cxlx86-64 |                                                         
| TEST_TYPE | runtime |                                                         
                                                                                
##### Test Results                                                              
                                                                                
| Test Case | Status | Duration (s) | CXL.IO EP | CXL.IO EP Total | CXL.IO RC | CXL.IO RC Total |
|-----------|--------|--------------|-------------|-----------------|-------------|-----------------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 59.44 | 76 | 12167 | 1 | 1819 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 59.77 | 81 | 12248 | 1 | 1820 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere` | [PASS] | 55.59 | 77 | 12325 | 1 | 1821 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [FAIL] | 58.05 | 81 | 12406 | 1 | 1822 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 61.5 | 77 | 12483 | 1 | 1823 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 60.12 | 81 | 12564 | 1 | 1824 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 62.61 | 77 | 12641 | 1 | 1825 |

#### Test Run: `runtime_core-image-cxl-sdk_cxlx86-64_20251222150557`

##### Configuration

| Key | Value |
|-----|-------|
| BBLAYERS | `/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python` |
| DATETIME | n/a |
| DISTRO | poky |
| IMAGE_BASENAME | core-image-cxl-sdk |
| MACHINE | cxlx86-64 |
| TEST_TYPE | runtime |

##### Test Results

| Test Case | Status | Duration (s) | CXL.IO EP | CXL.IO EP Total | CXL.IO RC | CXL.IO RC Total |
|-----------|--------|--------------|-------------|-----------------|-------------|-----------------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | PASS | 65.21 | 81 | 12722 | 1 | 1826 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | FAIL | 59.24 | 77 | 12799 | 2 | 1828 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere` | PASS | 63.54 | 81 | 12880 | 0 | 1828 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | FAIL | 60.8 | 77 | 12957 | 1 | 1829 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | PASS | 63.2 | 81 | 13038 | 1 | 1830 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | FAIL | 59.19 | 77 | 13115 | 1 | 1831 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | PASS | 65.95 | 81 | 13196 | 1 | 1832 |



#### Test Run: `runtime_core-image-cxl-sdk_cxlx86-64_20251227231123`            
                                                                                
##### Configuration                                                             
                                                                                
| Key | Value |                                                                 
|-----|-------|                                                                 
| BBLAYERS | `/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python` |
| DATETIME | n/a |                                                              
| DISTRO | poky |                                                               
| IMAGE_BASENAME | core-image-cxl-sdk |                                         
| MACHINE | cxlx86-64 |                                                         
| TEST_TYPE | runtime |                                                         
                                                                                
##### Test Results                                                              
                                                                                
| Test Case | Status | Duration (s) | CXL.IO EP | CXL.IO EP Total | CXL.IO RC | CXL.IO RC Total |
|-----------|--------|--------------|-------------|-----------------|-------------|-----------------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | PASS | 909.77 | 79 | 3294 | 0 | 1692 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | FAIL | 40.27 | 82 | 3376 | 1 | 1693 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | PASS | 9550.56 | 77 | 3453 | 2 | 1695 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | PASS | 3467.06 | 81 | 3534 | 0 | 1695 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | FAIL | 1079.84 | 77 | 3611 | 1 | 1696 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | PASS | 17407.1 | 81 | 3692 | 1 | 1697 |
#### Test Run: `runtime_core-image-cxl-sdk_cxlx86-64_20251228123314`            
                                                                                
##### Configuration                                                             
                                                                                
| Key | Value |                                                                 
|-----|-------|                                                                 
| BBLAYERS | `/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python` |
| DATETIME | n/a |                                                              
| DISTRO | poky |                                                               
| IMAGE_BASENAME | core-image-cxl-sdk |                                         
| MACHINE | cxlx86-64 |                                                         
| TEST_TYPE | runtime |                                                         
                                                                                
##### Test Results                                                              
                                                                                
| Test Case | Status | Duration (s) | CXL.IO EP | CXL.IO EP Total | CXL.IO RC | CXL.IO RC Total |
|-----------|--------|--------------|-------------|-----------------|-------------|-----------------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | PASS | 904.25 | 79 | 3294 | 0 | 1697 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | FAIL | 39.89 | 82 | 3376 | 1 | 1698 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | PASS | 9536.41 | 77 | 3453 | 1 | 1699 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | PASS | 3510.33 | 81 | 3534 | 1 | 1700 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | FAIL | 1094.32 | 77 | 3611 | 1 | 1701 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | PASS | 17044.82 | 81 | 3692 | 1 | 1702 |

