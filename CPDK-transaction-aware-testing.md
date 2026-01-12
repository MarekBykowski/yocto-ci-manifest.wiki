I have amended the `Yocto-Ci` tests so that along running the tests it collects the tracker statistics.

How it runs:

<img width="1300" height="600" alt="image" src="https://github.com/user-attachments/assets/6f5a3d35-ea05-4194-abb1-3f1169cd1570" />

## CPDK tests transaction aware

**TODO:** Check what version I'm running. I created `2023_1215` directory on the `b2b` container but I probably run `2024.3_1` version...? 

## Copy ssh public key from Guest to Host so that Guest can pull the trackers

```
# Put your <user> below
cat ~/.ssh/id_ed25519.pub | ssh >user>@10.0.2.2 \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

## CPDK tests to run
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

## What to look for to count the transactions?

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

## Run all the CPDK tests

## Expedite the results in json format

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

## Test Runs retrived JSON file     

### Test Run: `runtime_core-image-cxl-sdk_cxlx86-64_20251227231123`               
                                                                                
#### Configuration                                                                
                                                                                
| Key | Value |                                                                 
|-----|-------|                                                                 
| BBLAYERS | `/yocto/yocto/poky/meta   /yocto/yocto/poky/meta-poky   /yocto/yocto/poky/meta-yocto-bsp   /yocto/yocto/poky/../meta-cxl   /yocto/yocto/poky/../meta-openembedded/meta-oe   /yocto/yocto/poky/../meta-openembedded/meta-python` |
| DATETIME | n/a |                                                              
| DISTRO | poky |                                                               
| IMAGE_BASENAME | core-image-cxl-sdk |                                         
| MACHINE | cxlx86-64 |                                                         
| TEST_TYPE | runtime |                                                         
                                                                                
#### Test Results                                                                 
                                                                                
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 40.27 | 82 | 3376 | 1 | 1693 | 87 | 5014 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 1079.84 | 77 | 3611 | 1 | 1696 | 2872 | 78837 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 909.77 | 79 | 3294 | 0 | 1692 | 4927 | 4927 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] | 9550.56 | 77 | 3453 | 2 | 1695 | 50653 | 55667 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 3467.06 | 81 | 3534 | 0 | 1695 | 4923 | 63240 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 17407.1 | 81 | 3692 | 1 | 1697 | 2066 | 84513 |
                                                                                
#### Test Results                                                                 
                                                                                
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 39.89 | 82 | 3376 | 1 | 1698 | 87 | 5014 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 1094.32 | 77 | 3611 | 1 | 1701 | 2891 | 79587 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 904.25 | 79 | 3294 | 0 | 1697 | 4927 | 4927 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] | 9536.41 | 77 | 3453 | 1 | 1699 | 51820 | 56834 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 3510.33 | 81 | 3534 | 1 | 1700 | 3637 | 60767 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 17044.82 | 81 | 3692 | 1 | 1702 | 2075 | 85127 |

#### Test Results                                                                 
                   
These tests were run on a pristine system (right after the system bring-up)
                                                             
| Test Case | Status | Duration (s) | EP delta | EP total | RC delta | RC total | MEM delta | MEM total |
|-----------|--------|--------------|----------|----------|----------|----------|-----------|-----------|
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloGalaxy` | [FAIL] | 39,4 | 79 | 3294 | 0 | 1698 | 83 | 83 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloSaturn` | [FAIL] | 39,54 | 79 | 3294 | 0 | 1698 | 83 | 83 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloContinent` | [PASS] | 488,04 | 74 | 3294 | 0 | 1699 | 2460 | 2460 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMars` | [PASS] | 465,43 | 85 | 3391 | 0 | 1700 | 1717 | 3064 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloMoon` | [PASS] | 453,12 | 79 | 3294 | 0 | 1699 | 1347 | 1347 |
| `transaction_aware_cpdk_hello.CPDKTestsTransactionAware.test_cpdk_HelloWorld` | [PASS] | 8205,57 | 79 | 3294 | 0 | 1695 | 44864 | 44864 |


Kernel oops from cpdk_HelloHemisphere
```
[ 1200.261456] nd_region region0: nmem0: is disabled, failing probe             
[ 1238.449297] msr: Write to unrecognized MSR 0x1a4 by cpdk_HelloHemis (pid: 632).
[ 1238.452729] msr: See https://git.kernel.org/pub/scm/linux/kernel/git/tip/tip.git/about for details.
[ 1325.418670] nd_region region0: nmem0: is disabled, failing probe             
[ 1344.076794] msr: Write to unrecognized MSR 0x1a4 by cpdk_HelloHemis (pid: 682).
[ 1344.080752] msr: See https://git.kernel.org/pub/scm/linux/kernel/git/tip/tip.git/about for details.
[ 1380.061947] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:            
[ 1380.063840] rcu:     0-...0: (2894 ticks this GP) idle=145c/1/0x4000000000000000 softirq=938/940 fqs=5221
[ 1380.066584] rcu:     (detected by 5, t=21004 jiffies, g=2425, q=4 ncpus=8)   
[ 1380.068559] Sending NMI from CPU 5 to CPUs 0:                                
[ 1390.070908] rcu: rcu_preempt kthread timer wakeup didn't happen for 10010 jiffies! g2425 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402
[ 1390.071600] rcu:     Possible timer handling issue on cpu=5 timer-softirq=4077
[ 1390.072038] rcu: rcu_preempt kthread starved for 10013 jiffies! g2425 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402 ->cpu=5
[ 1390.072667] rcu:     Unless rcu_preempt kthread gets sufficient CPU time, OOM is now expected behavior.
[ 1390.073212] rcu: RCU grace-period kthread stack dump:                        
[ 1390.073527] task:rcu_preempt     state:I stack:14856 pid:16    ppid:2      flags:0x00004000
[ 1390.074050] Call Trace:                                                      
[ 1390.074213]  <TASK>                                                          
[ 1390.074355]  __schedule+0x2e8/0x810                                          
[ 1390.074608]  ? _raw_spin_unlock_irqrestore+0x1b/0x40                         
[ 1390.074938]  ? __pfx_rcu_gp_kthread+0x10/0x10                                
[ 1390.075235]  schedule+0x5a/0xb0                                              
[ 1390.075437]  schedule_timeout+0x87/0x150                                     
[ 1390.075693]  ? __pfx_process_timeout+0x10/0x10                               
[ 1390.075978]  rcu_gp_fqs_loop+0x114/0x590                                     
[ 1390.076224]  rcu_gp_kthread+0x178/0x200                                      
[ 1390.076466]  kthread+0xf3/0x120                                              
[ 1390.076686]  ? __pfx_kthread+0x10/0x10                                       
[ 1390.076923]  ret_from_fork+0x30/0x50                                         
[ 1390.077156]  ? __pfx_kthread+0x10/0x10                                       
[ 1390.077396]  ret_from_fork_asm+0x1b/0x30                                     
[ 1390.077659]  </TASK>                                                         
[ 1390.077806] rcu: Stack dump where RCU GP kthread last ran:                   
[ 1390.078148] CPU: 5 PID: 0 Comm: swapper/5 Tainted: G S                 6.6.0-yocto-standard-yocto-standard #1
[ 1390.078749] Hardware name: QEMU Standard PC (Q35 + ICH9, 2009), BIOS 0.0.0 02/06/2015
[ 1390.079230] RIP: 0010:default_idle+0xb/0x20                                  
[ 1390.079495] Code: 00 4d 29 c8 4c 01 c7 4c 29 c2 e9 6e ff ff ff 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 eb 07 0f 00 2d 37 db 32 00 fb f4 <fa> c3 cc cc cc cc 66 66 2e 0f 1f 84 00 00 00 00 00 0f 1f 40 00 90
[ 1390.080638] RSP: 0018:ffffc900000cbee8 EFLAGS: 00000212                      
[ 1390.080968] RAX: 0000000000000005 RBX: 0000000000000005 RCX: 0000000000000001
[ 1390.081404] RDX: 0000000000000001 RSI: ffffffff9fece6ed RDI: 00000000000eeeec
[ 1390.081846] RBP: ffff888100934ec0 R08: ffff88817bd5e220 R09: 0000000000000000
[ 1390.082282] R10: 0000000000000000 R11: 0000000000000001 R12: 0000000000000000
[ 1390.082730] R13: 0000000000000000 R14: ffff888100934ec0 R15: 0000000000000000
[ 1390.083169] FS:  0000000000000000(0000) GS:ffff88817bd40000(0000) knlGS:0000000000000000
[ 1390.083667] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033                
```

## What CPDK tests address

### Executive Overview

As systems adopt CXL-based memory devices, validating that these devices work correctly and perform as expected has become increasingly difficult. While modern simulation and emulation tools allow engineers to run large amounts of software before silicon is available, standard operating systems unintentionally hide CXL behavior, making tests misleading.

In practice, most software activity never reaches the CXL device at all. This creates a serious risk: **systems may appear correct in testing but fail to perform or behave correctly in real deployments**.

### The CPDK Solution

CPDK provides a **practical and scalable way to test CXL devices under realistic system conditions**, both before and after hardware is available.
It enables software to:
- Consistently and predictably exercise CXL memory
- Generate realistic system traffic
- Produce repeatable and measurable results

Importantly, CPDK works without changing the operating system or application software, allowing existing workloads to be reused for validation.

**Each CPDK “Hello” test stresses a different system dimension; together they progress from basic correctness to full-system, worst-case CXL stress across memory, cache, fabric, and synchronization**

## CPDK Test Suite — Executive Summary

### Purpose of the CPDK “Hello*” Tests

The `cpdk_Hello*` tests form a **validation suite** designed to incrementally **stress CXL memory correctness, concurrency, and performance**.

Together, they validate:
- Basic memory correctness
- Cache-line and partial-word behavior
- Multi-threaded access patterns
- Atomic operations
- Scalability across large CXL memory capacities

Through:
- Memory Footprint Stress (How much CXL memory space is exercised simultaneously)
- Cache Pressure Stress (How aggressively caches are defeated to force memory traffic to CXL)
- Atomic & Synchronization Stress (Pressure on atomic operations, coherency, and ordering)
- Address Space Coverage Stress (How broadly the physical address space is exercised)
- CXL Fabric / Interconnect Stress (Load on CXL links, routing, ordering, and arbitration)
- Failure Exposure Potential (Likelihood of showing up the bugs)

All tests:
- Automatically use **CXL memory if present**
- Run consistently across **simulation, emulation, and real hardware**
- Separate **data objects** (memory under test) from synchronization objects

### Summary of Individual Tests

#### cpdk_HelloWorld

Purpose: Baseline system-level validation

- Uses all available hardware cores
- Runs multiple data algorithms in parallel
- Validates:
  - Independent memory access
  - Shared static access
  - Shared dynamic (atomic) access
- Serves as the primary smoke test for CXL platforms

ℹ️ Confirms that the platform, runtime, and **CXL memory function correctly under mixed workloads**.

#### cpdk_HelloContinent

Purpose: Minimal correctness sanity check

- Single thread, single object
- Small memory footprint
- Uses simple independent access patterns

ℹ️ Fast validation test for early bring-up and debugging.

#### cpdk_HelloHemisphere

Purpose: Partial sharing and interaction validation

- Single thread operating on multiple objects
- Mixes independent and hash-based patterns

ℹ️ Validates correct addressing and data integrity across multiple objects.

#### cpdk_HelloMoon

Purpose: Moderate concurrency stress

- Uses all hardware cores
- Medium object size
- Multiple independent and shared algorithms

ℹ️ Balances correctness and performance validation under realistic load.

#### cpdk_HelloMars

Purpose: High object-count scalability test

- Uses all hardware cores
- Hundreds of objects
- Focused on independent access patterns

ℹ️ Validates CXL behavior when managing large numbers of memory regions.

#### cpdk_HelloSaturn

Purpose: Large-scale memory and cache stress

- Uses all hardware cores
- Very large object count
- Emphasizes dynamic shared access

ℹ️ Stresses atomic operations, synchronization, and cache behavior at scale.

#### cpdk_HelloGalaxy

Purpose: Full CXL memory coverage test

- Automatically scales to all detected CXL memory
- Uses all hardware cores
- Runs multiple algorithms concurrently

ℹ️ Final validation test ensuring the entire CXL memory space behaves correctly under heavy, realistic workloads.

#### Stress level of CPDK parameters

##### Memory footprint/Cache pressure stress

|Test|Threads|Stress Level|What Is Being Stressed|
|--|--|--|--|
|HelloContinent|1|Very Low|Basic correctness|
|HelloHemisphere|1|Low|Addressing & integrity|
|HelloWorld|All cores|High|Mixed real-world workload|
|HelloMoon|All cores|High|Sustained concurrency|
|HelloMars|All cores|Very High|Object scalability|
|HelloSaturn|All cores|Extreme|Atomic & sync contention|
|HelloGalaxy|All cores|Maximum|Entire CXL system|

#### Test Algorithms — What They Validate

|Algorithm|What It Validates|
|--|--|
|Base Independent|Correct handling of partial-word (8–64 bit) memory operations|
|Base Independent 64|Full cache-line access correctness|
|Simple Hash Independent|Data integrity across addresses, threads, and iterations|
|Simple Hash Static|Correct shared cache-line access using atomic operations|
|Simple Dynamic|Fully synchronized, atomic, multi-thread memory updates|


