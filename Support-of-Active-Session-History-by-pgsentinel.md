Starting with version 0.4.0 PASH-Viewer supports [Active Session History by pgsentinel](https://github.com/pgsentinel/pgsentinel).

At the start, it checks the availability of pg_active_session_history view and load data from it to the graphic. 
Then every 15 seconds graphic refreshes with new data from pg_active_session_history.