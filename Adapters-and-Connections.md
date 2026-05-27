# Adapters and Connections

BerlinDB talks to the database through `BerlinDB\Database\Interfaces\Connection`.

The default WordPress adapter is `BerlinDB\Database\Adapters\Wpdb`, which wraps the global `$wpdb` object.

## Connection Interface

The interface covers the database operations BerlinDB needs:

- `prepare()`
- `query()`
- `get_var()`
- `get_row()`
- `get_results()`
- `get_col()`
- `insert()`
- `update()`
- `delete()`
- `esc_like()`
- `suppress_errors()`
- `get_blog_prefix()`
- `get_insert_id()`
- `get_charset()`
- `get_collation()`
- `get_table_prefix()`
- `set_table_prefix()`
- `register_table()`

## WordPress Adapter

In WordPress, the `Environment` trait resolves `$wpdb` and wraps it automatically:

```php
$connection = $this->db();
```

Most application code does not need to call `db()` directly. Prefer `Table`, `Schema`, and `Query` APIs.

## Null Connection

When the configured database global is not available yet, BerlinDB returns a `NullConnection`.

This usually means code is running too early in the WordPress bootstrap. Move table creation or query code to a later hook.

## Custom Connections

To use another database layer, provide an object that implements `Connection` and assign it to the configured global name.

BerlinDB currently defaults to the `wpdb` global:

```php
protected $db_global = 'wpdb';
```

Custom adapters should behave like `wpdb` where BerlinDB depends on WordPress database semantics, especially around placeholders, table prefixes, charset/collation, and insert IDs.
