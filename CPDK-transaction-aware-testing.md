I have amended the `Yocto-Ci` tests so that on top of running the tests it can collect the tracer statistics from each of the tests.

```
cat ~/.ssh/id_ed25519.pub | ssh user@10.0.2.2 \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```


