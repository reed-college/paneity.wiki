I'll add more instruction if needed.
Here are the psql commands for setting up the server:
```PLpgSQL
CREATE ROLE paneity_usr WITH LOGIN PASSWORD 'password' CREATEDB;
CREATE DATABASE paneity_dev WITH OWNER paneity_usr;
```
That's it!