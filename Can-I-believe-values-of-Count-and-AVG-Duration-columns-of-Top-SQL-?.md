Short answer is no - you can't :)

Because PASH-Viewer has only one snapshot per second, and your query can be much shorter. So a lot of query calls can be missed - PASH-Viewer can't count it. Only extension pg_stat_statements can, but PASH-Viewer don't use it.

If your query is longer then 1s - values of Count and AVG Duration will be appropriate.

The main question this values can answer is: 
> **Is this SQL_ID has one long call or this is several shorter calls?**
