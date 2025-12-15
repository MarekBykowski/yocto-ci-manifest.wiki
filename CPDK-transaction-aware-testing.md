I have amended the `Yocto-Ci` tests so that on top of running the tests it collects the tracker statistics from each of the tests.


How it runs:


<img width="1287" height="600" alt="image" src="https://github.com/user-attachments/assets/f2016c5d-27af-47ff-a045-6823942ec081" />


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
# failed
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

### What to look for to count the transactions

* for `CXL.MEM` grep for `>>>` and filter by `M2S_REQ` in the tracker 
```
cxl_tl_rc.txt
```
* for `CXL.IO` for `RC`, grep for `Consumed by local D0_F0` in the tracker 
```
tracker_tl_rc.txt
```
* for `CXL.IO` for `EP`, grep for `==>` in the tracker 
```
tracker_tl_ep0.txt
```
⚠️ I doesn't seem to have produced `cxl_tl_rc.txt`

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
16:50:49.541 INFO: OK
16:50:49.542 INFO: RESULTS:
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_HelloWorld: PASSED (41.32s)
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_HelloWorld: -> CXL.IO_for_RC=(delta: 2, total: 1750), CXL.IO_for_EP=(delta: 81, total: 7113)
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api: PASSED (41.80s)
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api: -> CXL.IO_for_RC=(delta: 1, total: 1751), CXL.IO_for_EP=(delta: 78, total: 7191)
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api_fill: PASSED (41.01s)
16:50:49.543 INFO: RESULTS - transaction_aware_cpdk1.CPDKTestsTransactionAware.test_cpdk_cpdkMalloc_test_api_fill: -> CXL.IO_for_RC=(delta: 2, total: 1753), CXL.IO_for_EP=(delta: 81, total: 7272)
16:50:49.552 INFO: SUMMARY:
16:50:49.552 INFO: runtime () - Ran 3 tests in 124.136s
16:50:49.552 INFO: runtime - OK - All required tests passed (successes=3, skipped=0, failures=0, errors=0)
```





