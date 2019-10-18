# Class 05
## Mongo (PostgreSQL) and NoSQL (MONGO)

SQL vs NoSQL
- SQL is relational: connects table with other tables.
- one universal language that all tables/dbs share.
- Con: can be restrictive when we need things to change.
  - Requires pre-determined tables and fields.
  - This lets us do powerful things like JOINs.
- NoSQL does NOT have a universal language, but is more dynamic. 
- We can alter values and add properties more easily.
- AHH BE CAREFUL OF CORRUPTING previous values.


#### Mongo
- NoSQL
- Mongoose: ORM (object relational mapping), like pg for SQL
- Called collections instead of tables

- `mongod --path-db`
- `mongo`
- `show dbs`
- `use <new name of db>` //it will create db
- `db.collections.find({text: "my awesome message}).pretty`










