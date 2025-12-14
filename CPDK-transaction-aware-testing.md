I have amended the `Yocto-Ci` tests so that on top of running the tests it collects the tracker statistics from each of the tests.

```
cat ~/.ssh/id_ed25519.pub | ssh user@10.0.2.2 \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

* For `CXL.MEM` look for tracker `cxl_tl_rc.txt` for `>>>` and filter by `M2S_REQ`
* For `CXL.IO` for `RC`, look for tracker `tracker_tl_rc.txt` for `Consumed by local D0_F0`
* For `CXL.IO` for `EP`, look for tracker `tracker_tl_ep.txt` for `==>`


