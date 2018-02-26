# Postgres & Kenx Wiki

## Database Setup

$ npm install pg knex --save

$ npm install knex -g

## Connect to default database

$ psql postgres

## Create Databases

postgres=# create database [database];

## Show Databases

postgres=# \l

## Connect to database

postgres=# \c [database]

## Show Tables

[database]=# \dt

## Show Table Rows

[database]=# select * from [table];