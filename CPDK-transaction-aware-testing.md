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

Population of the region is part of the tests, that is before a tests run a region gets populated, upon the tests complete it gets torn down.

All the trackers I have produced so far are these:
```
mbykowsx@b2b:~/test1$ ll -rt *.txt
-rw-rw-r-- 1 mbykowsx mbykowsx     102400 Dec 28 10:49 tracker_cfg_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx     622592 Dec 28 10:49 tracker_cfg_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx    3813376 Dec 28 21:29 tracker_tl_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx    3387392 Dec 28 21:29 tracker_tl_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx    2338816 Dec 28 22:18 tracker_dll_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx    2265088 Dec 28 22:21 tracker_dll_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  134447104 Dec 28 22:25 cxl_tl_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  128180224 Dec 28 22:25 cxl_tl_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  100593664 Dec 28 22:25 cxl_arb_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  329232384 Dec 28 22:25 cxl_dll_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  331792384 Dec 28 22:25 cxl_dll_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx  100597760 Dec 28 22:25 cxl_arb_ep0.txt
-rw-rw-r-- 1 mbykowsx mbykowsx 4063358976 Dec 28 22:25 tracker_phy_rc.txt
-rw-rw-r-- 1 mbykowsx mbykowsx 3931680768 Dec 28 22:25 tracker_phy_ep0.txt
```

### Run all the CPDK tests

### Expedite the results in json format

Just a **sample** (do not look values) below:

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
                                                                                
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 40.27 | 82 | 3376 | 1 | 1693 | 87 | 5014 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 1079.84 | 77 | 3611 | 1 | 1696 | 2872 | 78837 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 909.77 | 79 | 3294 | 0 | 1692 | 4927 | 4927 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] | 9550.56 | 77 | 3453 | 2 | 1695 | 50653 | 55667 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 3467.06 | 81 | 3534 | 0 | 1695 | 4923 | 63240 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 17407.1 | 81 | 3692 | 1 | 1697 | 2066 | 84513 |
                                                                                
##### Test Results                                                                 
                                                                                
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 39.89 | 82 | 3376 | 1 | 1698 | 87 | 5014 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 1094.32 | 77 | 3611 | 1 | 1701 | 2891 | 79587 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 904.25 | 79 | 3294 | 0 | 1697 | 4927 | 4927 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] | 9536.41 | 77 | 3453 | 1 | 1699 | 51820 | 56834 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 3510.33 | 81 | 3534 | 1 | 1700 | 3637 | 60767 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 17044.82 | 81 | 3692 | 1 | 1702 | 2075 | 85127 |

##### Test Results                                                                 
                   
Each test ran after bringing up B2B. Before each test the system was torn down.
                                                             
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 39,4 | 79 | 3294 | 0 | 1698 | 83 | 83 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] |  |  |  |  |  |  |  |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] |  |  |  |  |  |  |  |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] |  |  |  |  |  |  |  |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] |  |  |  |  |  |  |  |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] |  |  |  |  |  |  |  |
