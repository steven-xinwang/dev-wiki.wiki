## Install Postgres and start Postgres server (Debian/Ubuntu)

Update and install Postgres
```
$ sudo apt-get update
$ sudo apt-get install postgresql
```

Start Postgres server
```
$ sudo service postgresql start
```

## Create Database User


Creating database user
```
$ sudo -u postgres createuser <username>
```

Creating Database
```
$ sudo -u postgres createdb <dbname>
```
```
postgres=# create database <dbname>
```

Deleting Database
```
$ sudo -u postgres drop <dbname>
```
```
postgres=# drop database <dbname>
```

```
ERROR:  database "omg_data" is being accessed by other users
DETAIL:  There is 1 other session using the database.
```
```
sudo service postgresql restart
```

Giving the user a password
```
$ sudo -u postgres psql
psql=# alter user <username> with encrypted password '<password>';
```

Granting privileges on database
```
psql=# grant all privileges on database <dbname> to <username> ;
```

## Install Postgres and start Postgres server (Mac)

Update and install Postgres
```
$ brew install postgresql
```

Start Postgres and make sure Postgres starts every time your computer starts up
```
pg_ctl -D /usr/local/var/postgres start && brew services start postgresql
```

Restart Postgres server
```
brew services restart postgresql
```

## Configure Postgres

Connect to default database Mac
```
$ psql postgres
```
Connect to default database Ubuntu
```
$ sudo -u postgres psql
```

List all users
```
postgres=# \du
```

Creating users
```
postgres=# CREATE ROLE username WITH LOGIN PASSWORD 'quoted password'
```

Change password for existing users
```
postgres=# \password postgres
```

Add the CREATEDB permission to our new user to allow them to create databases
```
postgres=# ALTER ROLE patrick CREATEDB;
```

## Postgres Operations

Connect to default database
```
$ psql postgres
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
[database]=# \q
```

## Clean Table Data
```
[database]=# truncate [table name];
```

## export data to sql file
```
pg_dump -U username databasename >>sqlfile.sql
```

## import data from sql file
```
psql -U username databasename < sqlfile.sql
```


## Import CSV file data to database
```
\copy [table name] from './xxx.csv' delimiter ',' csv header
```

## Postgres & Knex Node Package Install
```
$ npm install pg knex --save
$ npm install knex -g
```

## Knex Setup
Run the following command to create knexfile.js, the Knex configuration file
```
$ knex init
Created ./knexfile.js
```

Update the default info to
```javascript
module.exports = {
  test: {
    client: 'pg',
    connection: 'postgres://localhost/[test database]',
    migrations: {
      directory: __dirname + '/db/migrations'
    },
    seeds: {
      directory: __dirname + '/db/seeds/test'
    }
  },
  development: {
    client: 'pg',
    connection: 'postgres://localhost/[database]',
    migrations: {
      directory: __dirname + '/db/migrations'
    },
    seeds: {
      directory: __dirname + '/db/seeds/development'
    }
  },
  production: {
    client: 'pg',
    connection: process.env.DATABASE_URL,
    migrations: {
      directory: __dirname + '/db/migrations'
    },
    seeds: {
      directory: __dirname + '/db/seeds/production'
    }
  }
};
```

This sets up three different settings for our databases:
1.test - for testing on the local environment
2.development - for developing, again on the local environment
3.production - for the production environment

```
  development: {
    client: 'pg',
    connection: {
      host: 'localhost',
      user: '[your username]',
      password: '[your password]',
      database: '[your database]'
    },
    migrations: {
      directory: __dirname + '/db/migrations'
    },
    seeds: {
      directory: __dirname + '/db/seeds/development'
    }
  }
```

## Knex Migration

Now, we can add schema migrations. Migrations allow us to define and update the database schema. We can create migrations in the terminal like so:
```
$ knex migrate:make [migration file name]
```

Now, knex has automatically added in a “db/migrations” folder, with a timestamped file inside of it. Here is where we define our schema. It should just contain two empty functions at the moment.

Let’s add in our code to create and drop tables.
```javascript
exports.up = function(knex, Promise) {
  return knex.schema.createTable('[table name]', function(table){
    table.increments();
    table.string('name').notNullable().unique();
    table.string('channel').notNullable();
    table.string('genre').notNullable();
    table.integer('rating').notNullable();
    table.boolean('explicit').notNullable();
  });
};

exports.down = function(knex, Promise) {
  return knex.schema.dropTable('[table name]');
};
```

Here, the up function creates the shows table while the down function drops the table. So we now have a schema defined, and a migration file ready to create that schema.

Create a new file called knex.js inside the “db” folder. In this file we specify the environment (test, development, or production), require the knexfile.js, and export the configuration (based on the environment) for our database:
```javascript
var environment = process.env.NODE_ENV || 'development';
var config = require('../knexfile.js')[environment];

module.exports = require('knex')(config);
```

Apply the migrations to both databases:
```
$ knex migrate:latest --env development
$ knex migrate:latest --env test
```

Add and remove columns
http://perkframework.com/v1/guides/database-migrations-knex.html

Rollback
```
$ knex migrate:rollback --env development
```

Need to redo the migration after rollback

## Knex Seeding

Seeding is simply the process of populating the database with initial data. Knex utilizes seed files for this.
Run the following in your terminal to create a seed for development
```
$ knex seed:make [seed file name] --env development
```

This will generate a folder called “seeds/development” in the “db” directory of your project, and in that file there will be a boilerplate setup for inserting data into the database
```javascript
exports.seed = function(knex, Promise) {
  return Promise.join(
    // Deletes ALL existing entries
    knex('[table name]').del(),

    // Inserts seed entries
    knex('[table name]').insert({id: 1, colName: 'rowValue'}),
    knex('[table name]').insert({id: 2, colName: 'rowValue2'}),
    knex('[table name]').insert({id: 3, colName: 'rowValue3'})
  );
};
```

Let’s change the file so we’re inserting relevant data. Notice how there’s also built-in promises so that the data will be seeded in the order that we specify
```javascript
exports.seed = function(knex, Promise) {
  return knex('data').del() // Deletes ALL existing entries
    .then(function() { // Inserts seed entries one by one in series
      return knex('[table name]').insert({
        name: 'Suits',
        channel: 'USA Network',
        genre: 'Drama',
        rating: 3,
        explicit: false
      });
    }).then(function () {
      return knex('[table name]').insert({
        name: 'Game of Thrones',
        channel: 'HBO',
        genre: 'Fantasy',
        rating: 5,
        explicit: true
      });
    }).then(function () {
      return knex('[table name]').insert({
        name: 'South Park',
        channel: 'Comedy Central',
        genre: 'Comedy',
        rating: 4,
        explicit: true
      });
    }).then(function () {
      return knex('[table name]').insert({
        name: 'Mad Men',
        channel: 'AMC',
        genre: 'Drama',
        rating: 3,
        explicit: false
      });
    });
};
```

Since JavaScript is asynchronous, the order that data is inserted can sometimes change. We want to make sure that the data is in the same order each time we run our seed file(s).

Run the seed file
```
$ knex seed:run --env development
```

Before moving on, follow the same process for the test seed. Just use the same data as the development seed.

## Reference

http://mherman.org/blog/2016/04/28/test-driven-development-with-node/#.WpR_bxNubOT

http://knexjs.org/

https://www.postgresql.org/docs/9.6/static/manage-ag-tablespaces.html