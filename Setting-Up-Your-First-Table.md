To set up a query-able database table with BerlinDB, you must create 4 PHP classes:

1. A Table. This class defines the actual _database table_, including things like the version, the table name, and the build schema.
1. A Row. This will be used when shaping your records.
1. A Query. This is the class that you will instantiate when you wish to query your table, much like `WP_Query`.
1. A Schema. This dictates your database schema, and is used by the Query class to determine _how_ this table can be queried.