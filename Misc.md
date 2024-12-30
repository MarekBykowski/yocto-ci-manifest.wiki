### Timeout for the command in test

Commands in tests in Yocto-CI are typically structured like this

```
ssh -l root -o ServerAliveCountMax=2 -o ServerAliveInterval=30 -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o LogLevel=ERROR -p 2222 GNR-JF04-5350.jf.intel.com export PATH=/usr/sbin:/sbin:/usr/bin:/bin; cd /home/root/cxl-validation-suite && ./cpdk_HelloWorld
```

with `cd /home/root/cxl-validation-suite && ./cpdk_HelloWorld` is what to be run on the target. Such a command in Yocto-CI has a `timeout` defined along, which can be set by the user, can be left with default value (300 sec) or can be set to 0 meaning there is not timeout, so that the command will run until return.

See excerpt from Yocto-Ci:

```
def run(self, command, timeout=None, ignore_status=True):           
    """                                                             
        Runs command in target.                                     
                                                                    
        command:    Command to run on target.                       
        timeout:    <value>:    Kill command after <val> seconds.   
                    None:       Kill command default value seconds. 
                    0:          No timeout, runs until return.      
    """                                                             
```

For slow targets, eg. `QEMU` running against `Cosim` the timeout may be an issue in which a command may get killed before it returns. So we should either set it to no timeout or set it to the value we are assured it goes over the time the command is running.

My recommendation for the time being is putting the timeout to 0 (`timeout=0`) in a test you write, eg. see in `cpdk.py`

```
[mbykowsx@GNR-JF04-5350 meta-cxl]$ git diff
diff --git a/lib/oeqa/runtime/cases/cpdk.py b/lib/oeqa/runtime/cases/cpdk.py
index 841bf46..4bad642 100644
--- a/lib/oeqa/runtime/cases/cpdk.py
+++ b/lib/oeqa/runtime/cases/cpdk.py
@@ -36,9 +36,13 @@ class CPDKTest(OERuntimeTestCase):
     def test_cpdk(self):
         cmds = [
             'cd /home/root/cxl-validation-suite && ./cpdk_HelloWorld'
             ]
         for cmd in cmds:
-            status, output = self.target.run(cmd)
+            # change the timeout as needed
+            status, output = self.target.run(cmd, timeout=0)
             #self.tc.logger.info("####### command #######\n%s" % cmd)
             #self.tc.logger.info("####### output: #######\n%s" % output)
             #self.tc.logger.info("####### status: #######\n%s" % status)
```

The only worry with `timeout=0` is that if the command doesn't return at all Yocto-CI `testimage` won't return neither. It will so called hang infinitely. So it is to be better thought later on...
