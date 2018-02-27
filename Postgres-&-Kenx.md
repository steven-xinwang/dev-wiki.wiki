## Debian/Ubuntu install Postgres and start Postgres server

Update and install Postgres
```
sudo apt-get update
sudo apt-get install postgresql
```

By default, the Postgres user has no password and can hence only connect if ran by the Postgres system user
```
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"
sudo -u postgres psql -c "CREATE DATABASE testdb;"
sudo -u postgres psql -c "ALTER DATABASE testdb SET TIMEZONE TO 'UTC';"
```

Start Postgres server
```
sudo service postgresql start
```

## Mac install Postgres and start Postgres server

Update and install Postgres
```
brew install postgresql
```

Start Postgres and make sure Postgres starts every time your computer starts up
```
pg_ctl -D /usr/local/var/postgres start && brew services start postgresql
```

## Configuring Postgres

Connect to default database
```
psql postgres
```

List all users
```
postgres=# \du
```

Creating users
```
CREATE ROLE username WITH LOGIN PASSWORD 'quoted password'
```

Change password for existing users
```
postgres=# \password postgres
```

Add the CREATEDB permission to our new user to allow them to create databases
```
postgres=# ALTER ROLE patrick CREATEDB;
```

## Node Package Install
```
npm install pg knex --save
npm install knex -g
```

## Database Operations

Connect to default database
```
psql postgres
```

Create databases
```
postgres=# create database [database]
```

Show databases
```
postgres=# \l
```

Connect to database
```
postgres=# \c [database]
```

Show tables
```
[database]=# \dt
```

Show table rows
```
[database]=# select * from [table];
```

Exit
```
\q
```
