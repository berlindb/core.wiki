# Writing Queries

`Query` is the class application code uses most often. It is similar in spirit to `WP_Query`: pass arguments in, receive shaped results out.

## Basic Reads

```php
$query = new Acme\Database\WidgetQuery();

$widgets = $query->query(
	array(
		'status'  => 'active',
		'orderby' => 'created',
		'order'   => 'DESC',
		'number'  => 20,
	)
);
```

## Get One Item

```php
$widget = $query->get_item( 123 );
```

Use `get_item_by()` for cache-key columns or other supported single-column lookups:

```php
$widget = $query->get_item_by( 'uuid', $uuid );
```

## Create

```php
$id = $query->add_item(
	array(
		'name'   => 'Example Widget',
		'status' => 'active',
	)
);
```

Columns marked `created`, `modified`, or `uuid` receive special handling.

## Update

```php
$updated = $query->update_item(
	$id,
	array(
		'status' => 'archived',
	)
);
```

Only known schema columns are saved. Column validation and formatting come from the `Column` definition.

## Copy

```php
$copy_id = $query->copy_item(
	$id,
	array(
		'name' => 'Copied Widget',
	)
);
```

UUID columns are regenerated rather than copied.

## Delete

```php
$deleted = $query->delete_item( $id );
```

## Common Query Vars

```php
$query->query(
	array(
		'fields'        => 'ids',
		'number'        => 50,
		'offset'        => 0,
		'orderby'       => 'id',
		'order'         => 'ASC',
		'no_found_rows' => false,
	)
);
```

`fields => 'ids'` returns item IDs. An empty `fields` value returns shaped row objects.

`count => true` returns a count rather than rows.

## `__in` and `__not_in`

Columns marked with `in` or `not_in` support list queries:

```php
$query->query(
	array(
		'id__in' => array( 5, 9, 13 ),
	)
);
```

```php
$query->query(
	array(
		'status__not_in' => array( 'deleted', 'spam' ),
	)
);
```

## Search

Columns marked `searchable` can participate in search queries:

```php
$query->query(
	array(
		'search' => 'blue widget',
	)
);
```

Search columns can be filtered by parser hooks in custom query classes.

## Date Queries

Columns marked `date_query` support date-style clauses:

```php
$query->query(
	array(
		'created_query' => array(
			array(
				'after'     => '2026-01-01',
				'before'    => '2026-12-31',
				'inclusive' => true,
			),
		),
	)
);
```

## Meta Queries

BerlinDB includes a meta parser for applications that use a meta-table pattern. Configure the query class and schema so the parser knows the primary table and related meta table.

## Extending Query

Most projects extend `Query` only by setting protected properties. Override methods when you need custom parser registration, custom cache behavior, or application-specific helpers.

Keep application convenience functions outside the query class when possible:

```php
function acme_get_widget( int $id ) {
	$query = new Acme\Database\WidgetQuery();
	return $query->get_item( $id );
}
```
