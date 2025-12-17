I have amended the `Yocto-Ci` tests so that along running the tests it collects the tracker statistics.


How it runs:

<img width="1300" height="600" alt="image" src="https://github.com/user-attachments/assets/6f5a3d35-ea05-4194-abb1-3f1169cd1570" />

## CPDK tests transaction aware

**TODO:** Check what version I'm running. I created `2023_1215` directory on the `b2b` container but I probably run `2024.3_1` version...? 

### Copy ssh public key from Guest to Host so that Guest can pull the trackers

```
cat ~/.ssh/id_ed25519.pub | ssh user@10.0.2.2 \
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

Looks like just 5x of them are of interest:
- **cpdk_HelloWorld**
- **cpdk_HelloContinent**
- **cpdk_HelloHemisphere**
- **cpdk_HelloMoon**
- **cpdk_HelloMars**
- **cpdk_HelloSaturn**
- **cpdk_HelloGalaxy**


[Summary description of the tests](files/Summary_For_Tests.xlsx)  
[Tests Overview](files/CPDKUserOverviewRev1.1.pdf)

### What to look for to count the transactions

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
⚠️ I don't seem to have `cxl_tl_rc.txt` produced.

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

### How is it going to look like?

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

### Expedite the results in json format

cat `data/runtime-results/testresults.json`
```
{
   "runtime_core-image-cxl-sdk_cxlx86-64_20251217164949": {                    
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
                "duration": 49.68581438064575,                                  
                "status": "PASSED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy": {
                "duration": 49.02752184867859,                                  
                "log": "Traceback (most recent call last):\n  File \"/home/mbykowsx/yocto/meta-cxl/lib/oeqa/runtime/cases/transaction_aware_cpdk.py\", line 54, in test_cpdk_HelloGalaxy\n    self.assertEqual(status, 0, \"Test failed. Retry\")\nAssertionError: 246 != 0 : Test failed. Retry\n",
                "status": "FAILED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloHemisphere": {
                "duration": 56.39386606216431,                                  
                "status": "PASSED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMars": {
                "duration": 50.33811640739441,                                  
                "log": "Traceback (most recent call last):\n  File \"/home/mbykowsx/yocto/meta-cxl/lib/oeqa/runtime/cases/transaction_aware_cpdk.py\", line 46, in test_cpdk_HelloMars\n    self.assertEqual(status, 0, \"Test failed. Retry\")\nAssertionError: 136 != 0 : Test failed. Retry\n",
                "status": "FAILED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloMoon": {
                "duration": 51.674163579940796,                                 
                "status": "PASSED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloSaturn": {
                "duration": 51.556082010269165,                                 
                "log": "Traceback (most recent call last):\n  File \"/home/mbykowsx/yocto/meta-cxl/lib/oeqa/runtime/cases/transaction_aware_cpdk.py\", line 50, in test_cpdk_HelloSaturn\n    self.assertEqual(status, 0, \"Test failed. Retry\")\nAssertionError: 136 != 0 : Test failed. Retry\n",
                "status": "FAILED"                                              
            },                                                                  
            "transaction_aware_cpdk.CPDKTestsTransactionAware.test_cpdk_HelloWorld": {
                "duration": 53.16220450401306,                                  
                "status": "PASSED"                                              
            }                                                                   
        }                                                                       
    }                                                                           
}                       
```



| Run ID | Test name | Status | Duration (s) | Error |
|-------|----------|--------|--------------|-------|
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloContinent | PASSED | 40.98 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloGalaxy | FAILED | 42.51 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloHemisphere | PASSED | 39.55 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloMars | FAILED | 43.11 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloMoon | PASSED | 42.92 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloSaturn | FAILED | 46.54 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_HelloWorld | PASSED | 45.97 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_basic_test | PASSED | 34.62 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_cpdkMalloc_test_api | PASSED | 44.33 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_cpdkMalloc_test_api_fill | PASSED | 46.03 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_cpdkMalloc_test_stress | PASSED | 52.51 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_create_basic | PASSED | 44.89 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_skipList_container_test | PASSED | 30.87 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_skipList_map_compare_test | PASSED | 42.89 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_skipList_mt_test | PASSED | 35.66 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251215165630 | test_cpdk_skipList_test | PASSED | 34.86 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloContinent | PASSED | 44.13 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloGalaxy | FAILED | 43.16 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloHemisphere | PASSED | 47.16 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloMars | FAILED | 50.87 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloMoon | PASSED | 47.30 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloSaturn | FAILED | 45.80 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217151504 | test_cpdk_HelloWorld | PASSED | 45.60 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloContinent | PASSED | 51.93 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloGalaxy | FAILED | 48.04 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloHemisphere | PASSED | 47.26 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloMars | FAILED | 46.50 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloMoon | PASSED | 45.00 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloSaturn | FAILED | 51.17 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloWorld | PASSED | 49.91 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloContinent | PASSED | 51.88 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloGalaxy | FAILED | 51.76 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloHemisphere | PASSED | 51.26 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloMars | FAILED | 49.22 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloMoon | PASSED | 52.89 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloSaturn | FAILED | 49.97 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloWorld | PASSED | 50.70 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217161414 | test_cpdk_HelloWorld | PASSED | 49.91 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloContinent | PASSED | 51.88 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloGalaxy | FAILED | 51.76 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloHemisphere | PASSED | 51.26 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloMars | FAILED | 49.22 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloMoon | PASSED | 52.89 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloSaturn | FAILED | 49.97 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217163910 | test_cpdk_HelloWorld | PASSED | 50.70 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloContinent | PASSED | 49.69 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloGalaxy | FAILED | 49.03 | AssertionError: 246 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloHemisphere | PASSED | 56.39 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloMars | FAILED | 50.34 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloMoon | PASSED | 51.67 |  |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloSaturn | FAILED | 51.56 | AssertionError: 136 != 0 : Test failed. Retry |
| runtime_core-image-cxl-sdk_cxlx86-64_20251217164949 | test_cpdk_HelloWorld | PASSED | 53.16 |  |


