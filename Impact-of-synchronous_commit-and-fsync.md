Let's look for example at the charts with database load when different values of synchronous_commit/fsync a set.

I used a pgbench with the following parameters:
```bash
pgbench -b simple-update -c 30 -T600 -R 3000 postgres
```

"-R 3000" means target rate 3000 transactions per second, to make identical load in every case.

I ran the load three times:
1. synchronous_commit = on, fsync = on.
2. synchronous_commit = off, fsync = on.
3. synchronous_commit = off, fsync = off.

[![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/synchronous_commit_01.png)](https://raw.githubusercontent.com/dbacvetkov/PASH-Viewer/master/screenshots/synchronous_commit_01.png)

You may notice that in second run we got rid of LWLock wait type (deep red).
Now look at Details -> LWLock and see that it was WALWriteLock (because i have slow disks).

[![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/synchronous_commit_02.png)](https://raw.githubusercontent.com/dbacvetkov/PASH-Viewer/master/screenshots/synchronous_commit_02.png)

[![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/synchronous_commit_03.png)](https://raw.githubusercontent.com/dbacvetkov/PASH-Viewer/master/screenshots/synchronous_commit_03.png)
