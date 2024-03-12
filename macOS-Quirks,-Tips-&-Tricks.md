# Enabling coredumps

Besides setting `ulimit -c unlimited`, you may need to give binaries (like `postgres`) necessary entitlements:

```shell
/usr/libexec/PlistBuddy  -c "Add :com.apple.security.get-task-allow bool true" tmp.entitlements
codesign -s - -f --entitlements tmp.entitlements ../.pg/Darwin/15.2/build/bin/*
```

A [quick summary](https://nasa.github.io/trick/howto_guides/How-to-dump-core-file-on-MacOS.html) on how to enable it on MacOS 

# Runinng out of shared memory

Symptom: `initdb` error:

```
2023-03-11 21:44:57.458 PST [52265] FATAL:  could not create shared memory segment: No space left on device
2023-03-11 21:44:57.458 PST [52265] DETAIL:  Failed system call was shmget(key=168087496, size=56, 03600).
2023-03-11 21:44:57.458 PST [52265] HINT:  This error does *not* mean that you have run out of disk space.  It occurs either if all available shared memory IDs have been taken, in which case you need to raise the SHMMNI parameter in your kernel, or because the system's overall limit for shared memory has been reached.
```

```shell
for n in `ipcs -b -m | egrep ^m | awk '{ print $2; }'`; do ipcrm -m $n; done # bash
for n in (ipcs -b -m | egrep ^m | awk '{ print $2; }'); ipcrm -m $n; end # fish
```

# Connnecting to Omnigres launched Postgres instance

```shell
psql -h $SOCKETFILE_DIR -p $PORT_LISTEN_PORT -d $database
eg:
[16:00:50] username:~ $ psql -h /var/folders/rv/hqtkmm7d2015j6w1_s06f0500000gn/T/tmp.UWXgKsX9 -p 13911 -d omni_cache
```

