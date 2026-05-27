# Parsers and Operators

Parsers and operators are the query-building layer beneath `Query`.

`Query` collects query vars. Parsers decide which vars they understand and convert them into SQL fragments. Operators build the comparison portion of individual clauses.

## Built-In Parsers

- `By`: direct column lookups.
- `Compare`: comparison clauses.
- `Date`: date and time clauses.
- `In`: `column__in` clauses.
- `NotIn`: `column__not_in` clauses.
- `Meta`: meta-query style clauses.
- `Search`: text search across searchable columns.

## Built-In Operators

- `Equal`
- `NotEqual`
- `GreaterThan`
- `GreaterThanOrEqual`
- `LessThan`
- `LessThanOrEqual`
- `In`
- `NotIn`
- `Between`
- `NotBetween`
- `Like`
- `NotLike`
- `Regexp`
- `NotRegexp`
- `Rlike`
- `Exists`
- `NotExists`

## Column Flags and Parser Support

Parser behavior often depends on `Column` flags:

- `searchable` enables search participation.
- `sortable` enables `orderby` support.
- `date_query` enables date-query clauses.
- `in` enables `column__in`.
- `not_in` enables `column__not_in`.
- `cache_key` supports fast single-column lookups.

## Date Query Example

```php
$query->query(
	array(
		'created_query' => array(
			array(
				'after'     => '2026-01-01',
				'inclusive' => true,
			),
		),
	)
);
```

## IN Query Example

```php
$query->query(
	array(
		'id__in' => array( 10, 11, 12 ),
	)
);
```

## Search Example

```php
$query->query(
	array(
		'search' => 'customer email',
	)
);
```

## Custom Parsers

Query classes can customize parser classes by overriding parser configuration before query defaults are registered.

A custom parser should extend a built-in parser or use `Traits\Parser`, define its query-var metadata, and implement clause generation only where needed.

Prefer a custom parser when the query var has reusable SQL semantics. Prefer a small helper method on your query class when the behavior is application-specific sugar around existing query vars.
