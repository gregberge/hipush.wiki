### Edit hosts

- Add the following entries in /etc/hosts:

```
127.0.0.1 database.hipush.net
```

### Install PostgreSQL

```
sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
sudo apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
apt-get update
apt-get upgrade
apt-get install postgresql-9.4 pgadmin3
```

### Configure PostgreSQL

- Change `listen_addresses` to "*" in /etc/postgresql/9.4/main/postgresql.conf
- Add the following lines in /etc/postgresql/9.4/main/pg_hba.conf:

```
# Work
host    hipush          hipush          78.193.21.40/24         trust
# Bagnolet
host    hipush          hipush          82.224.186.79/24        trust
# hipush-http
host    hipush          hipush          10.133.203.201/24       trust
# hipush-workers
host    hipush          hipush          10.133.200.161/24       trust
```

- Create user and role hipush, log in as postgres user, run psql and type:

```
CREATE USER hipush WITH PASSWORD 'xxx';
CREATE DATABASE hipush;
GRANT ALL PRIVILEGES ON DATABASE hipush to hipush;
\q
```

- Restart postgres: `service postgresql restart`