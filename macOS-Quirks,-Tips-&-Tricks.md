# Enabling coredumps

Besides setting `ulimit -c unlimited`, you may need to give binaries (like `postgres`) necessary entitlements:

```shell
/usr/libexec/PlistBuddy  -c "Add :com.apple.security.get-task-allow bool true" tmp.entitlements
codesign -s - -f --entitlements tmp.entitlements ../.pg/Darwin/15.1/build/bin/*
```
