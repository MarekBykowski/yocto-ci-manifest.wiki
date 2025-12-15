I have amended the `Yocto-Ci` tests so that on top of running the tests it collects the tracker statistics from each of the tests.


How it runs:


<img width="1274" height="600" alt="image" src="https://github.com/user-attachments/assets/c6a59e68-7691-4e7b-8d97-a296ec5e7136" />





## CPDK tests transaction aware

**TODO:** To clear up! I created `2023_1215` directory on the `b2b` container but I probably run `2024.3_1` version...? 

### Copy ssh public key from Guest to Host sp that Guest logs password-less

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

* For `CXL.MEM` grep for `>>>` and filter by `M2S_REQ` in the tracker 
```
~cxl_tl_rc.txt~
```
* For `CXL.IO` for `RC`, grep for `Consumed by local D0_F0` in the tracker 
```
tracker_tl_rc.txt
```
* For `CXL.IO` for `EP`, grep for `==>` in the tracker 
```
tracker_tl_ep0.txt
```




