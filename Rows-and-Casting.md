# Rows and Casting

`Row` is the object shape returned by `Query`.

It exists to keep application-facing behavior separate from storage details. Database columns may change over time, but callers should receive predictable objects.

## Basic Row Class

```php
namespace Acme\Database;

use BerlinDB\Database\Kern\Row;

class Widget extends Row {
	protected $primary_column = 'id';
}
```

`exists()` checks whether the primary column has a value:

```php
if ( $widget->exists() ) {
	// The row represents a stored record.
}
```

## Casts

Rows use the `Cast` trait. Define a `$casts` map in subclasses when raw database values should become PHP values:

```php
class Widget extends Row {
	protected $casts = array(
		'id'       => 'intval',
		'enabled'  => 'boolval',
		'metadata' => 'maybe_unserialize',
	);
}
```

Column-level casts can also be declared in the schema with the column's `cast` field.

## Compatibility Helpers

Rows can provide methods or properties that preserve compatibility when storage changes.

Example:

```php
class Widget extends Row {
	public function get_label() {
		return $this->name ?? '';
	}
}
```

Use this layer for application presentation and compatibility, not for table installation or SQL generation.
