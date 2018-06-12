# Database setup

1. First create a database and user account in your PostgreSQL instance. The user you use must be able to create schemas, tables & functions on that database.
1. Next checkout the project
1. Connect to the database: `psql -h databasehost -U databaseuser databasename`
1. Import the database schema with: `\i sql/createdb.sql`

