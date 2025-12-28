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
                                                                               