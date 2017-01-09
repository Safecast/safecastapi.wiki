If you have problems on PostgresSQL, you might want to run it on Docker.

## `Dockerfile`

```
FROM ubuntu:16.04

ENV DEBIAN_FRONTEND noninteractive

RUN apt-get update && apt-get install -y postgresql-9.5-postgis-scripts sudo

RUN service postgresql start && \
sudo -u postgres psql -c "CREATE EXTENSION postgis" && \
sudo -u postgres psql -c "UPDATE pg_database SET datistemplate = FALSE WHERE datname = 'template1'" && \
sudo -u postgres psql -c "DROP DATABASE template1" && \
sudo -u postgres psql -c "CREATE DATABASE template1 WITH TEMPLATE = template0 ENCODING = 'UNICODE'" && \
sudo -u postgres psql -c "UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template1'" && \
sudo -u postgres psql -c "VACUUM FREEZE" template1 && \
sudo -u postgres psql -c "CREATE USER safecast WITH SUPERUSER PASSWORD 'safecast'"

RUN echo "listen_addresses = '*'" >> /etc/postgresql/9.5/main/postgresql.conf
RUN echo "host all safecast 0.0.0.0/0 trust" >> /etc/postgresql/9.5/main/pg_hba.conf

EXPOSE 5432
```

## Running

```
$ docker run -it xxxxxxxx -p 15432:5432 /bin/bash
# service postgresql start # in docker container
```

## `config/database.yml`

```
development:
  adapter: postgis
  schema_search_path: "public,postgis"
  encoding: unicode
  database: safecast_development
  pool: 5
  username: safecast
  password: safecast
  port: 15432
```