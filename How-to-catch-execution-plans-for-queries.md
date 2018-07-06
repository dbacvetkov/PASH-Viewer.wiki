With PASH-Viewer you can catch execution plans for your queries.
(but maybe not all of them)

Requirements:

1. In connection settings write the name of the database, you application work with. In my case this is the default "postgres", but probably you use different database name.

![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/pv_explain_01.png)

2. If tables, your queries work with, locate in "public" schema, you can left the field Schema blank. Otherwise, put here the name of schema, in which your tables locate. Entered value will be added to search_path of the PASH-Viewer session, to be able to find objects from EXPLAIN command.

3. After the connection established, choose explain command frequency.

![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/pv_explain_02.png)

![](https://github.com/dbacvetkov/PASH-Viewer/blob/master/screenshots/pv_explain_03.png)