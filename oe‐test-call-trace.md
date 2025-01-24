```
Traceback (most recent call last):
  File "/yocto/yocto/poky/scripts/oe-test", line 78, in <module>
    ret = main()
  File "/yocto/yocto/poky/scripts/oe-test", line 63, in main
    results = args.func(logger, args)
  File "/yocto/yocto/poky/meta/lib/oeqa/core/context.py", line 216, in run
    self._process_args(logger, args)
  File "/yocto/yocto/poky/meta/lib/oeqa/runtime/context.py", line 204, in _process_args
    super(OERuntimeTestContextExecutor, self)._process_args(logger, args)
  File "/yocto/yocto/poky/meta/lib/oeqa/core/context.py", line 181, in _process_args
    open(args.test_data_file, "r"))
FileNotFoundError: [Errno 2] No such file or directory: 'data/testdata.json'
```
```
File "/yocto/yocto/poky/scripts/oe-test", line 78, in <module>
  ret = main()
File "/yocto/yocto/poky/scripts/oe-test", line 63, in main
  results = args.func(logger, args)
File "/yocto/yocto/poky/meta/lib/oeqa/core/context.py", line 218, in run
  self._process_args(logger, args)
File "/yocto/yocto/poky/meta/lib/oeqa/runtime/context.py", line 213, in _process_args
  OERuntimeTestContextExecutor.getTarget(args.target_type,
File "/yocto/yocto/poky/meta/lib/oeqa/runtime/context.py", line 108, in getTarget
  target = OESSHTarget(logger, target_ip, server_ip, **kwargs)
File "/yocto/yocto/poky/meta/lib/oeqa/core/target/ssh.py", line 20, in __init__
  ddd
```