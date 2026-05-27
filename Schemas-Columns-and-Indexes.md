# Schemas, Columns, and Indexes

`Schema` is the source of truth for table structure. It contains `Column` and `Index` objects and can generate the body of a `CREATE TABLE` statement.

## Defining Columns

Columns may be declared as arrays on a schema subclass:

```php
class WidgetSchema extends Schema {
	protected $columns = array(
		array(
			'name'      => 'id',
			'type'      => 'bigint',
			'length'    => 20,
			'unsigned'  => true,
			'primary'   => true,
			'extra'     => 'auto_increment',
			'cache_key' => true,
			'in'        => true,
			'not_in'    => true,
			'sortable'  => true,
		),
	);
}
```

They may also be added programmatically:

```php
$schema = new Schema();

$schema->add_column(
	array(
		'name' => 'name',
		'type' => 'varchar',
	)
);
```

## Important Column Fields

- `name`: database column name.
- `type`: MySQL type such as `bigint`, `varchar`, `datetime`, `json`, or `text`.
- `length`: optional length, such as `20` for IDs or `191` for indexed text.
- `unsigned`: numeric columns cannot be negative.
- `allow_null`: allow a literal `NULL`.
- `default`: value used when a row does not provide this column.
- `extra`: extra SQL such as `auto_increment`.
- `primary`: marks the primary column.
- `created`: auto-fill on insert.
- `modified`: auto-fill on insert and update.
- `uuid`: generate or preserve UUID values.
- `searchable`: include the column in search behavior.
- `sortable`: allow `orderby` for this column.
- `date_query`: enable date parser support.
- `in`: enable `column__in`.
- `not_in`: enable `column__not_in`.
- `cache_key`: allow independent cache-key lookup.
- `transition`: track changes between old and new values.
- `cast`: callable used after reading from the database.
- `validate`: callable used before saving.
- `aliases`: alternate names for the column.
- `relationships`: structured relationships to other tables.

## Validation and Casting

`Column` infers many validators and casts from the MySQL type. You can override with explicit callables:

```php
array(
	'name'     => 'quantity',
	'type'     => 'bigint',
	'validate' => 'absint',
	'cast'     => 'intval',
)
```

## Defining Indexes

Indexes live alongside columns:

```php
protected $indexes = array(
	array(
		'name'    => 'status',
		'type'    => 'key',
		'columns' => array( 'status' ),
	),
	array(
		'name'    => 'uuid',
		'type'    => 'unique',
		'columns' => array( 'uuid' ),
	),
);
```

Index fields:

- `name`: index name.
- `type`: `primary`, `unique`, `key`, or `fulltext`.
- `columns`: ordered list of column names.
- `unique`: boolean shortcut for a unique key.
- `method`: index method, usually `BTREE`.
- `using`: optional SQL `USING` clause.
- `comment`: optional index comment.

## Runtime Schemas

BerlinDB can introspect an existing table:

```php
$schema = Schema::from_table( $wpdb->prefix . 'acme_widgets' );
```

The resulting schema can be passed to a `Query` or `Table` through constructor args. Introspection can only recover database-level structure; application flags such as `searchable`, `sortable`, and `cache_key` still need explicit configuration if you rely on them.

## Schema Helpers

Common methods:

- `add_column()`, `get_column()`, `has_column()`, `remove_column()`
- `add_index()`, `get_index()`, `has_index()`, `remove_index()`
- `get_columns()`, `get_indexes()`
- `get_create_table_string()`
- `is_valid()`
- `get_validation_errors()`
