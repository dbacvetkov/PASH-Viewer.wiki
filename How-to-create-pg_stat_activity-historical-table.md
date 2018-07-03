If you need a historical data of your database active sessions for viewing it later in PASH-viewer, then:

1. 
`create table pg_stat_activity_history as `
`SELECT clock_timestamp() as sample_time, datname, pid, usesysid, usename, backend_type, application_name, client_hostname, client_addr, wait_event_type, wait_event, query, query_start, 1000 * EXTRACT(EPOCH FROM (clock_timestamp()-query_start)) as duration`
`from pg_stat_activity where 1=2;`

2. 
create index pg_stat_activity_history_idx on pg_stat_activity_history(sample_time);