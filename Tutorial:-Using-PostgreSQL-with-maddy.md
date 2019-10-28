If you want to use PostgreSQL instead of SQLite 3 (e.g. you want better access
concurrency), here is what you need to do:

1. Install, configure and start PostgreSQL server

There is plenty of tutorials on the web. Note that you need PostgreSQL 9.6 or newer.

2. Create the database and user role for maddy

```
psql -U postgres -c 'CREATE USER maddy'
psql -U postgres -c 'CREATE DATABASE maddy'
```

3. Update maddy.conf to use PostgreSQL and that database

```
sql {
    driver postgres
    dsn user=maddy dbname=maddy sslmode=disable
}
```

Add `host=` option is server is running on the different machine 
(configure TLS and remove `sslmode=disable` then!).

See https://godoc.org/github.com/lib/pq for driver options documentation.